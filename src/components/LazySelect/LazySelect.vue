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
  keyword.value = query ?? '' // 触发计算属性 filteredOptions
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
  <el-select v-bind="$attrs" :model-value="modelValue" :placeholder="placeholder" :disabled="disabled"
    :clearable="clearable" :multiple="multiple" :no-data-text="noDataText" :no-match-text="noMatchText"
    :popper-class="popperClass" filterable :filter-method="handleSearch" @update:model-value="handleUpdate"
    @change="handleChange" @visible-change="handleVisibleChange">
    <el-option v-for="option in visibleOptions" :key="getOptionKey(option)" :label="getOptionLabel(option)"
      :value="getOptionValue(option)" />
    <el-option v-if="shouldShowEmptyTip" disabled :label="keyword ? noMatchText : noDataText"
      value="__lazy_select_empty__" />
    <el-option v-if="shouldShowFinishedTip" disabled :label="finishedText" value="__lazy_select_finished__" />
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
