<template>
  <section class="nomads-showcase-section">
    <div class="showcase-header">
      <div class="header-left">
        <h2 class="showcase-title">实战案例与置业规划模板库 (Nomads Showcase)</h2>
        <p class="showcase-subtitle">精选高频购房买卖与租房风控场景，点击“一键套用”快速生成专业诊断</p>
      </div>
      <span class="showcase-badge">已收录 {{ showcaseItems.length }} 个房产实战模板</span>
    </div>

    <div class="showcase-grid">
      <div 
        v-for="item in showcaseItems" 
        :key="item.id" 
        class="glass-card showcase-card"
      >
        <div class="card-header">
          <span class="scenario-tag">{{ item.tag }}</span>
          <span class="usage-count">{{ item.usageCount }} 次应用</span>
        </div>

        <div class="card-content">
          <h3 class="item-title">{{ item.title }}</h3>
          <p class="item-prompt">“{{ item.prompt }}”</p>
        </div>

        <div class="card-action">
          <button class="apply-btn" @click="applyTemplate(item)">
            <span>一键套用</span>
            <svg class="arrow-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <line x1="5" y1="12" x2="19" y2="12"></line>
              <polyline points="12 5 19 12 12 19"></polyline>
            </svg>
          </button>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
import { computed } from 'vue';

export interface ShowcaseItem {
  id: string;
  tag: string;
  title: string;
  prompt: string;
  realEstateType?: string;
  cityTier?: string;
  budget?: string;
  usageCount: string;
}

const emit = defineEmits<{
  (e: 'apply-template', payload: {
    prompt: string;
    realEstateType?: string;
    cityTier?: string;
    budget?: string;
  }): void;
}>();

const showcaseItems = computed<ShowcaseItem[]>(() => [
  {
    id: 'fangchan-1',
    tag: '首套刚需',
    title: '一线城市首套刚需盘地段与采光评估',
    prompt: '预算450万在上海嘉定新城看中一套89平小三房，距地铁1公里，主要担心通勤时间与二手房流动性，评估地段与贷款安全。',
    realEstateType: '首套刚需购房与地段评估',
    cityTier: '一线核心城市',
    budget: '300-600万',
    usageCount: '35.8k'
  },
  {
    id: 'fangchan-2',
    tag: '二手议价',
    title: '二手房业主砍价 10 万话术与策略',
    prompt: '在杭州看上一套挂牌价280万的二手房，房屋装修陈旧且满二不唯一，业主急需资金回笼，设计3轮攻心砍价谈判话术。',
    realEstateType: '二手房买卖议价与砍价策略',
    cityTier: '强二线省会',
    budget: '100-300万',
    usageCount: '41.2k'
  },
  {
    id: 'fangchan-3',
    tag: '学区保值',
    title: '双学区老破小升值潜力与风险剖析',
    prompt: '拟花费700万购买北京核心区45平老破小学区房，纯粹为孩子上学挂户口，分析未来5年学区政策变化与二手房资产贬值风险。',
    realEstateType: '改善型住房换房与资产配置',
    cityTier: '一线核心城市',
    budget: '600万以上',
    usageCount: '28.9k'
  },
  {
    id: 'fangchan-4',
    tag: '租房避坑',
    title: '租房押金退还维权与合同风险审核',
    prompt: '租期届满退房时房东以墙面微小划痕和自然磨损为由拒退2000元押金，提供依据合同法的正式催告函与维权诉讼谈判话术。',
    realEstateType: '租房避坑与合同风险审核',
    cityTier: '强二线省会',
    budget: '100万以内',
    usageCount: '32.4k'
  },
  {
    id: 'fangchan-5',
    tag: '改善换房',
    title: '三代同堂改善型换房与杠杆规划',
    prompt: '现有套二卖出可得200万首付，拟在南京置换一套450万的130平四房，如何规划公积金与商业贷款比例并确保家庭现金流。',
    realEstateType: '改善型住房换房与资产配置',
    cityTier: '强二线省会',
    budget: '300-600万',
    usageCount: '27.6k'
  },
  {
    id: 'fangchan-6',
    tag: '资产避坑',
    title: '商用SOHO公寓与民用住宅对比陷阱',
    prompt: '三线城市置业顾问推荐单价仅住宅一半的商住40年产权公寓，评估高水电费、落户限制、转让高税费等暗坑。',
    realEstateType: '首套刚需购房与地段评估',
    cityTier: '三四线城市',
    budget: '100万以内',
    usageCount: '23.1k'
  }
]);

function applyTemplate(item: ShowcaseItem) {
  emit('apply-template', {
    prompt: item.prompt,
    realEstateType: item.realEstateType,
    cityTier: item.cityTier,
    budget: item.budget
  });
}
</script>

<style scoped>
.nomads-showcase-section {
  margin-top: 2rem;
  width: 100%;
}

.showcase-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-end;
  margin-bottom: 1.25rem;
  padding-bottom: 0.75rem;
  border-bottom: 1px solid var(--card-border);
}

.showcase-title {
  font-size: 1.2rem;
  font-weight: 700;
  color: var(--text-primary);
  background: var(--primary-gradient);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
}

.showcase-subtitle {
  font-size: 0.825rem;
  color: var(--text-secondary);
  margin-top: 0.25rem;
}

.showcase-badge {
  font-size: 0.75rem;
  color: #a5b4fc;
  background: rgba(99, 102, 241, 0.12);
  border: 1px solid rgba(99, 102, 241, 0.25);
  padding: 4px 10px;
  border-radius: 20px;
}

.showcase-grid {
  display: grid;
  grid-template-columns: repeat(1, 1fr);
  gap: 1.25rem;
}

@media (min-width: 640px) {
  .showcase-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (min-width: 1024px) {
  .showcase-grid {
    grid-template-columns: repeat(3, 1fr);
  }
}

.showcase-card {
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  height: 100%;
  padding: 1.25rem;
  background: rgba(255, 255, 255, 0.02);
  border: 1px solid var(--card-border);
  border-radius: 14px;
  transition: all 0.25s ease;
}

.showcase-card:hover {
  background: rgba(255, 255, 255, 0.05);
  border-color: rgba(99, 102, 241, 0.4);
  transform: translateY(-3px);
  box-shadow: 0 10px 25px rgba(0, 0, 0, 0.4);
}

.card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 0.75rem;
}

.scenario-tag {
  font-size: 0.75rem;
  font-weight: 600;
  padding: 3px 8px;
  border-radius: 6px;
  background: rgba(168, 85, 247, 0.15);
  color: #c084fc;
  border: 1px solid rgba(168, 85, 247, 0.3);
}

.usage-count {
  font-size: 0.75rem;
  color: var(--text-secondary);
}

.card-content {
  margin-bottom: 1rem;
  flex: 1;
}

.item-title {
  font-size: 0.95rem;
  font-weight: 600;
  color: var(--text-primary);
  margin-bottom: 0.4rem;
}

.item-prompt {
  font-size: 0.825rem;
  color: var(--text-secondary);
  line-height: 1.45;
  display: -webkit-box;
  -webkit-line-clamp: 3;
  -webkit-box-orient: vertical;
  overflow: hidden;
  font-style: italic;
}

.card-action {
  padding-top: 0.75rem;
  border-top: 1px solid rgba(255, 255, 255, 0.04);
}

.apply-btn {
  width: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 6px;
  padding: 0.5rem 1rem;
  background: rgba(99, 102, 241, 0.1);
  border: 1px solid rgba(99, 102, 241, 0.3);
  border-radius: 8px;
  color: #a5b4fc;
  font-size: 0.825rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.2s ease;
}

.showcase-card:hover .apply-btn {
  background: var(--primary-gradient);
  border-color: transparent;
  color: white;
}

.arrow-icon {
  width: 14px;
  height: 14px;
  transition: transform 0.2s ease;
}

.apply-btn:hover .arrow-icon {
  transform: translateX(3px);
}
</style>
