# template-demo

这是一个用于开发前端功能组件的 Vue 3 项目模板。当前项目内置了一个基于 Element Plus 的公共组件：`LazySelect` 懒加载下拉框。

## 技术栈

- Vue 3
- Vite
- Element Plus
- Pinia
- Vue Router

## 快速开始

```sh
npm install
npm run dev
```

## 目录说明

```text
src/
  components/
    LazySelect.vue    # 公共懒加载下拉框组件
  App.vue             # 组件使用示例
  main.js             # 应用入口，注册 Element Plus
```

## LazySelect 组件

`LazySelect` 是对 Element Plus `el-select` 的业务无关封装，适合用于选项数量较多、需要分批展示的下拉选择场景。

### 已支持能力

- 打开下拉框时再加载第一页数据
- 滚动到底部后自动加载下一页
- 输入关键字后在数据源内搜索
- 加载、空数据和正常列表状态下保持固定下拉高度
- 支持单选和多选
- 支持自定义分页数量、label/key/value 字段
- 支持透传 Element Plus `el-select` 的常用属性

### 基础用法

```vue
<script setup>
import { ref } from 'vue'
import LazySelect from './components/LazySelect.vue'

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

### dataSource 约定

`dataSource` 只接收数组。组件内部会根据 `pageSize` 做分页展示，并根据 `labelKey` 做本地搜索。

```js
const users = [
  { userName: '用户 001', id: 1 },
  { userName: '用户 002', id: 2 },
]
```

### 组件文档

LazySelect 的完整用法、Props、Events 和核心原理见 `src/components/LazySelect/README.md`。

### Props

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

### Events

| 事件                | 说明             |
| ------------------- | ---------------- |
| `update:modelValue` | 绑定值变化时触发 |
| `change`            | 选中值变化时触发 |

## 开发命令

```sh
# 启动本地开发服务
npm run dev

# 生产构建
npm run build

# 格式化 src 目录
npm run format
```
