# LazySelect 懒加载下拉框

`LazySelect` 是基于 Element Plus `el-select` 封装的公共组件。它只接收数组数据源和基础分页配置，组件内部负责分批展示、滚动加载、本地搜索和字段映射。

## 基础用法

```vue
<script setup>
import { ref } from 'vue'
import LazySelect from '../LazySelect.vue'

const selectedUserId = ref('')

const users = [
  { id: 1, userName: '用户 001' },
  { id: 2, userName: '用户 002' },
]
</script>

<template>
  <LazySelect
    v-model="selectedUserId"
    :data-source="users"
    :page-size="20"
    label-key="userName"
    value-key="id"
    option-key="id"
    placeholder="请选择用户"
  />
</template>
```

## Props

| 属性           | 说明                   | 类型                                         | 默认值          |
| -------------- | ---------------------- | -------------------------------------------- | --------------- |
| `modelValue`   | 绑定值，支持 `v-model` | `string / number / boolean / object / array` | `undefined`     |
| `dataSource`   | 下拉框数据源           | `Array`                                      | 必填            |
| `pageSize`     | 每页加载数量           | `number`                                     | `20`            |
| `labelKey`     | 选项展示文本字段名     | `string`                                     | `label`         |
| `valueKey`     | 选项绑定值字段名       | `string`                                     | `value`         |
| `optionKey`    | 选项渲染 key 字段名    | `string`                                     | 复用 `valueKey` |
| `placeholder`  | 占位提示               | `string`                                     | `请选择`        |
| `disabled`     | 是否禁用               | `boolean`                                    | `false`         |
| `clearable`    | 是否可清空             | `boolean`                                    | `true`          |
| `multiple`     | 是否多选               | `boolean`                                    | `false`         |
| `noDataText`   | 无数据提示文案         | `string`                                     | `暂无数据`      |
| `noMatchText`  | 无匹配数据提示文案     | `string`                                     | `无匹配数据`    |
| `finishedText` | 没有更多数据提示文案   | `string`                                     | `没有更多数据`  |

## Events

| 事件                | 说明             |
| ------------------- | ---------------- |
| `update:modelValue` | 绑定值变化时触发 |
| `change`            | 选中值变化时触发 |

## 核心原理

`LazySelect` 的核心是延迟渲染选项，而不是一次性渲染完整数据源。

普通下拉框如果直接渲染完整 `dataSource`，数据量较大时会一次性创建很多 `el-option`，页面打开和搜索都会变慢。`LazySelect` 的做法是：数据源可以完整传入，但页面只渲染当前需要展示的一小段数据。

### 1. 关键状态

组件内部主要维护 3 个状态：

| 状态             | 作用                       |
| ---------------- | -------------------------- |
| `keyword`        | 当前搜索关键字             |
| `currentPage`    | 当前已经加载到第几页       |
| `visibleOptions` | 当前真正渲染到页面上的选项 |

也就是说：

```js
dataSource // 完整数据源
visibleOptions // 当前页面实际渲染的数据
```

用户看到的下拉选项来自 `visibleOptions`，不是直接来自完整 `dataSource`。

### 2. 打开下拉框

第一次打开下拉框时，组件不会渲染全部数据，而是调用 `resetOptions()`：

1. 把 `currentPage` 重置为 `0`
2. 清空 `visibleOptions`
3. 调用 `loadNextPage()` 加载第一页

如果 `pageSize` 是 `20`，那么第一次只会渲染前 20 条数据。

### 3. 滚动加载下一页

组件会监听 Element Plus 下拉面板的滚动容器。当滚动条接近底部时，执行 `loadNextPage()`。

分页截取逻辑可以简化理解为：

```js
const start = currentPage * pageSize
const end = (currentPage + 1) * pageSize
const nextOptions = dataSource.slice(start, end)
```

例如 `pageSize = 20`：

| 加载次数 | start | end  | 渲染范围      |
| -------- | ----- | ---- | ------------- |
| 第一次   | `0`   | `20` | 第 1 - 20 条  |
| 第二次   | `20`  | `40` | 第 21 - 40 条 |
| 第三次   | `40`  | `60` | 第 41 - 60 条 |

每次拿到下一页数据后，组件会追加到 `visibleOptions`：

```js
visibleOptions = visibleOptions.concat(nextOptions)
```

这样用户继续向下滚动时，列表会逐步变长，但不会在一开始就渲染全部选项。

### 4. 搜索时重新分页

输入关键字时，组件会先根据 `labelKey` 从完整 `dataSource` 中筛选匹配项：

```js
dataSource.filter((option) => String(option[labelKey]).includes(keyword))
```

筛选完成后，组件会重新执行 `resetOptions()`，从搜索结果的第一页开始展示。

这个流程很重要：搜索不是在已经加载的 `visibleOptions` 里搜索，而是在完整 `dataSource` 里搜索。否则如果用户要找的数据还没滚动加载出来，就会搜不到。

### 5. 字段映射

组件不固定要求数据字段必须叫 `label` 或 `value`，而是通过参数告诉组件应该读哪个字段：

```vue
<LazySelect :data-source="users" label-key="userName" value-key="id" option-key="id" />
```

对应关系是：

| 参数        | 作用             | 示例       |
| ----------- | ---------------- | ---------- |
| `labelKey`  | 下拉框展示文本   | `userName` |
| `valueKey`  | `v-model` 绑定值 | `id`       |
| `optionKey` | Vue 列表渲染 key | `id`       |

所以一条数据：

```js
{ id: 1, userName: '用户 001' }
```

最终会被渲染成：

```vue
<el-option :key="1" label="用户 001" :value="1" />
```

### 6. 总结

`LazySelect` 的执行链路可以概括为：

```text
完整 dataSource
  -> 根据 keyword 和 labelKey 得到 filteredOptions
  -> 根据 pageSize 和 currentPage 截取下一页
  -> 追加到 visibleOptions
  -> 渲染 visibleOptions
```

这样做的收益是：组件使用方式简单，同时避免大量选项一次性渲染带来的性能压力。



## 源码

```vue
<script setup>
import { computed, nextTick, onBeforeUnmount, ref, useId, watch } from 'vue'

defineOptions({
  inheritAttrs: false,
})

const props = defineProps({
  modelValue: {
    type: [String, Number, Boolean, Object, Array],
    default: undefined,
  },
  /**
   * 下拉框数据源，组件只负责按 pageSize 分批展示。
   */
  dataSource: {
    type: Array,
    required: true,
  },
  /**
   * 每页加载数量，打开下拉框和滚动到底部时都会按这个数量追加数据。
   */
  pageSize: {
    type: Number,
    default: 20,
  },
  /**
   * 选项展示文本字段名。
   */
  labelKey: {
    type: String,
    default: 'label',
  },
  /**
   * 选项绑定值字段名。
   */
  valueKey: {
    type: String,
    default: 'value',
  },
  /**
   * 选项渲染 key 字段名，不传时默认复用 valueKey。
   */
  optionKey: {
    type: String,
    default: '',
  },
  placeholder: {
    type: String,
    default: '请选择',
  },
  disabled: {
    type: Boolean,
    default: false,
  },
  clearable: {
    type: Boolean,
    default: true,
  },
  multiple: {
    type: Boolean,
    default: false,
  },
  noDataText: {
    type: String,
    default: '暂无数据',
  },
  noMatchText: {
    type: String,
    default: '无匹配数据',
  },
  finishedText: {
    type: String,
    default: '没有更多数据',
  },
})

const emit = defineEmits(['update:modelValue', 'change'])

const keyword = ref('')
const currentPage = ref(0)
const visibleOptions = ref([])
const hasOpened = ref(false)
const scrollWrap = ref(null)
const rawSelectId = useId()
const popperClass = `lazy-select-popper-${rawSelectId.replace(/[^a-zA-Z0-9_-]/g, '-')}`

/**
 * 流程 1：先得到当前可用的数据源。
 * 未搜索时直接使用完整 dataSource；输入关键字后按 labelKey 做本地筛选。
 */
const filteredOptions = computed(() => {
  const searchText = keyword.value.trim().toLowerCase()

  if (!searchText) {
    return props.dataSource
  }

  return props.dataSource.filter((option) =>
    String(getOptionLabel(option)).toLowerCase().includes(searchText),
  )
})

const isFinished = computed(() => visibleOptions.value.length >= filteredOptions.value.length)
const shouldShowEmptyTip = computed(() => visibleOptions.value.length === 0)
const shouldShowFinishedTip = computed(() => isFinished.value && visibleOptions.value.length > 0)

// 流程 5：根据 labelKey 获取选项展示文本。
function getOptionLabel(option) {
  return option?.[props.labelKey]
}

// 流程 5：根据 valueKey 获取选项绑定值。
function getOptionValue(option) {
  return option?.[props.valueKey]
}

// 流程 5：根据 optionKey 获取渲染 key，不传时默认使用 valueKey。
function getOptionKey(option) {
  return option?.[props.optionKey || props.valueKey]
}

/**
 * 流程 2：重置分页状态，并加载第一页数据。
 * 首次打开下拉框、搜索关键字变化、数据源变化时都会从第一页重新开始。
 */
function resetOptions() {
  currentPage.value = 0
  visibleOptions.value = []
  loadNextPage()
}

/**
 * 流程 3：从筛选后的数据源中截取下一页数据。
 * 组件只追加当前页需要展示的数据，避免一次性渲染全部 el-option。
 */
function loadNextPage() {
  if (isFinished.value) {
    return
  }

  const nextPage = currentPage.value + 1
  const start = currentPage.value * props.pageSize
  const end = nextPage * props.pageSize

  visibleOptions.value = visibleOptions.value.concat(filteredOptions.value.slice(start, end))
  currentPage.value = nextPage
}

// 流程 2：处理下拉框展开状态，首次展开时才加载第一页数据。
function handleVisibleChange(visible) {
  if (!visible) {
    removeScrollListener()
    return
  }

  nextTick(() => {
    addScrollListener()
  })

  if (!hasOpened.value) {
    hasOpened.value = true
    resetOptions()
  }
}

// 流程 4：处理搜索输入，关键字变化后重新筛选并从第一页展示。
function handleSearch(query) {
  keyword.value = query ?? ''
  resetOptions()
}

// 流程 3：处理下拉滚动，接近底部时加载下一页数据。
function handleScroll(event) {
  const target = event.target
  const distanceToBottom = target.scrollHeight - target.scrollTop - target.clientHeight

  if (distanceToBottom <= 24) {
    loadNextPage()
  }
}

// 绑定当前下拉弹层的滚动事件。
function addScrollListener() {
  removeScrollListener()

  // Element Plus 的下拉层挂在 body 下，需要通过 popper-class 找到当前组件的滚动容器。
  const wrap = document.querySelector(
    `.${popperClass} .el-select-dropdown__wrap, .${popperClass} .el-scrollbar__wrap`,
  )

  if (!wrap) {
    return
  }

  scrollWrap.value = wrap
  wrap.addEventListener('scroll', handleScroll)
}

// 移除滚动事件，避免下拉关闭或组件销毁后保留无效监听。
function removeScrollListener() {
  if (!scrollWrap.value) {
    return
  }

  scrollWrap.value.removeEventListener('scroll', handleScroll)
  scrollWrap.value = null
}

// 同步 Element Plus 的 modelValue 更新到父组件 v-model。
function handleUpdate(value) {
  emit('update:modelValue', value)
}

// 透传选中值变化事件，方便业务方监听选择结果。
function handleChange(value) {
  emit('change', value)
}

// 数据源或分页数量变化后，已打开过的下拉框重新计算可见数据。
watch(
  () => [props.dataSource, props.pageSize],
  () => {
    if (hasOpened.value) {
      resetOptions()
    }
  },
)

// 组件销毁前清理滚动监听，避免内存泄漏。
onBeforeUnmount(() => {
  removeScrollListener()
})
</script>

<template>
  <el-select
    v-bind="$attrs"
    :model-value="modelValue"
    :placeholder="placeholder"
    :disabled="disabled"
    :clearable="clearable"
    :multiple="multiple"
    :no-data-text="noDataText"
    :no-match-text="noMatchText"
    :popper-class="popperClass"
    filterable
    :filter-method="handleSearch"
    @update:model-value="handleUpdate"
    @change="handleChange"
    @visible-change="handleVisibleChange"
  >
    <el-option
      v-for="option in visibleOptions"
      :key="getOptionKey(option)"
      :label="getOptionLabel(option)"
      :value="getOptionValue(option)"
    />
    <el-option
      v-if="shouldShowEmptyTip"
      disabled
      :label="keyword ? noMatchText : noDataText"
      value="__lazy_select_empty__"
    />
    <el-option
      v-if="shouldShowFinishedTip"
      disabled
      :label="finishedText"
      value="__lazy_select_finished__"
    />
  </el-select>
</template>

<style>
/* 下拉层挂载在 body 下，不能使用 scoped；通过组件专属 class 前缀限制影响范围。 */
[class*='lazy-select-popper-'] .el-select-dropdown__wrap,
[class*='lazy-select-popper-'] .el-scrollbar__wrap {
  height: 240px;
  max-height: 240px;
}
</style>
```

