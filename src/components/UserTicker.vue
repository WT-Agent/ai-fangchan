<template>
  <div class="glass-card ticker-card">
    <div class="ticker-wrapper">
      <div v-for="(item, index) in tickerItems" :key="index" class="ticker-item">
        <span>{{ item.text }}</span>
        <span style="color: var(--success-color); font-weight: bold;">[生成成功]</span>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue';

const tickerItems = ref([
  { text: '用户 138****8892 成功生成了 [杭州未科精装三房] 地段价值与采光评估' },
  { text: '用户 159****3104 成功合成了 [二手房业主谈判砍价 10 万] 实战话术' },
  { text: '用户 186****6617 成功解析了 [三代同堂换房] 贷款杠杆与月供测算' },
  { text: '用户 135****9023 成功规划了 [上海大虹桥次新盘] 学区与保值潜力诊断' },
  { text: '用户 173****5180 成功审查了 [租房独栋公寓] 合同避坑与押金退还条款' }
]);
</script>

<style scoped>
.ticker-card {
  padding: 0.6rem 1rem;
  margin-bottom: 1.25rem;
  overflow: hidden;
}

.ticker-wrapper {
  display: flex;
  gap: 2rem;
  white-space: nowrap;
  animation: ticker 25s linear infinite;
}

.ticker-wrapper:hover {
  animation-play-state: paused;
}

.ticker-item {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  font-size: 0.8rem;
  color: var(--text-secondary);
}

@keyframes ticker {
  0% {
    transform: translateX(100%);
  }
  100% {
    transform: translateX(-100%);
  }
}
</style>
