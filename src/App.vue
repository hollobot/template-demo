<script setup>
import { ref } from 'vue'
import LazySelect from './components/LazySelect/LazySelect.vue'

const selectedUserId = ref('')

const mockUsers = Array.from({ length: 120 }, (_, index) => {
  const id = index + 1

  return {
    id,
    userName: `用户 ${id.toString().padStart(3, '0')}`,
  }
})
</script>

<template>
  <main class="demo-page">
    <section class="demo-panel">
      <div class="demo-copy">
        <p class="eyebrow">Vue 3 + Element Plus</p>
        <h1>前端功能组件开发模板</h1>
        <p>
          当前示例展示公共懒加载下拉框：打开时加载首屏数据，滚动到底部继续分页加载，
          输入关键字时在数据源内搜索。
        </p>
      </div>

      <div class="demo-form">
        <label class="field-label" for="user-select">用户</label>
        <LazySelect
          id="user-select"
          v-model="selectedUserId"
          class="user-select"
          :data-source="mockUsers"
          :page-size="15"
          label-key="userName"
          value-key="id"
          option-key="id"
          placeholder="请选择或搜索用户"
        />
        <p class="selected-value">当前选中值：{{ selectedUserId || '未选择' }}</p>
      </div>
    </section>
  </main>
</template>

<style scoped>
.demo-page {
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 40px 20px;
  background: #f4f7fb;
  color: #172033;
}

.demo-panel {
  width: min(920px, 100%);
  display: grid;
  grid-template-columns: 1fr 360px;
  gap: 32px;
  align-items: center;
  padding: 32px;
  border: 1px solid #d9e2ef;
  border-radius: 8px;
  background: #ffffff;
  box-shadow: 0 20px 45px rgba(23, 32, 51, 0.08);
}

.demo-copy {
  display: grid;
  gap: 14px;
}

.eyebrow {
  margin: 0;
  color: #2f6bff;
  font-size: 14px;
  font-weight: 700;
}

h1 {
  margin: 0;
  font-size: 32px;
  line-height: 1.2;
}

p {
  margin: 0;
  line-height: 1.7;
  color: #536173;
}

.demo-form {
  display: grid;
  gap: 10px;
}

.field-label {
  font-size: 14px;
  font-weight: 700;
  color: #172033;
}

.user-select {
  width: 100%;
}

.selected-value {
  font-size: 14px;
}

@media (max-width: 760px) {
  .demo-panel {
    grid-template-columns: 1fr;
    padding: 24px;
  }

  h1 {
    font-size: 26px;
  }
}
</style>
