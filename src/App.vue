<template>
  <div class="app-container">
    <!-- 常驻悬浮分享按钮 (H5 / 移动端与桌面端通用) -->
    <button class="floating-share-btn" @click="showShareGuide = true">
      <svg class="share-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
        <circle cx="18" cy="5" r="3"></circle>
        <circle cx="6" cy="12" r="3"></circle>
        <circle cx="18" cy="19" r="3"></circle>
        <line x1="8.59" y1="13.51" x2="15.42" y2="17.49"></line>
        <line x1="15.41" y1="6.51" x2="8.59" y2="10.49"></line>
      </svg>
      <span>分享置业神器</span>
    </button>

    <header>
      <div class="user-status-bar" style="margin-bottom: 0.75rem; font-size: 0.8rem; text-align: center;">
        <span v-if="isLoggedIn" class="status-badge logged-in" style="background: rgba(192, 132, 252, 0.15); color: #c084fc; padding: 4px 12px; border-radius: 12px; border: 1px solid rgba(192, 132, 252, 0.3);">
          已登录 (每日 15 次额度 · 今日已用: {{ authUsesCount }}/15)
        </span>
      </div>
      <h1>{{ appTitle }}</h1>
      <p>房屋地段价值诊断 · 户型采光舒适度 · 购房贷款杠杆规划 · 二手房砍价风控</p>
    </header>

    <!-- 动态广播轮播 -->
    <UserTicker />

    <!-- 核心操作区卡片 -->
    <main ref="inputCardRef" class="glass-card input-group">
      <!-- 4 种预设类型选择 -->
      <div class="selector-group">
        <label class="selector-label">选择置业与购房规划类型</label>
        <div class="style-selector">
          <button 
            v-for="rtype in realEstateTypeOptions" 
            :key="rtype"
            class="style-option"
            :class="{ active: activeRealEstateType === rtype }"
            @click="activeRealEstateType = rtype"
          >
            {{ rtype }}
          </button>
        </div>
      </div>

      <!-- 城市线级与购房预算 2 组属性 -->
      <div class="options-row" style="display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 1rem;">
        <div class="selector-group">
          <label class="selector-label">城市线级</label>
          <div class="style-selector">
            <button 
              v-for="ctier in cityTierOptions" 
              :key="ctier"
              class="style-option"
              :class="{ active: selectedCityTier === ctier }"
              @click="selectedCityTier = ctier"
            >
              {{ ctier }}
            </button>
          </div>
        </div>

        <div class="selector-group">
          <label class="selector-label">购房总预算范围</label>
          <div class="style-selector">
            <button 
              v-for="budget in budgetOptions" 
              :key="budget"
              class="style-option"
              :class="{ active: selectedBudgetBudget === budget }"
              @click="selectedBudgetBudget = budget"
            >
              {{ budget }}
            </button>
          </div>
        </div>
      </div>

      <!-- 输入框 -->
      <div class="selector-group">
        <div style="display: flex; justify-content: space-between; align-items: center;">
          <label class="selector-label">输入楼盘或二手房信息、预算、通勤诉求或租房疑虑</label>
          <div style="display: flex; gap: 0.5rem;">
            <button v-if="userInput" class="text-link-btn" @click="userInput = ''">清空输入</button>
            <button class="text-link-btn" @click="showPropertyTipsModal = true">购房交易避坑指南</button>
          </div>
        </div>
        <textarea 
          v-model="userInput" 
          placeholder="请输入您看中的楼盘或二手房信息、预算、通勤诉求、户型情况或租房疑虑...（例如：准备挂牌出售在杭州城西的一套89平次新房，首付200万置换120平改善四房，希望评估地段保值性与贷款还款压力。）"
          style="min-height: 120px;"
        ></textarea>
        <div style="display: flex; justify-content: space-between; font-size: 0.75rem; color: var(--text-secondary);">
          <span>字符数: {{ userInput.length }} 字</span>
          <span>建议包含预算、楼盘板块、户型规格及核心疑虑</span>
        </div>
      </div>

      <!-- 操作按钮区 -->
      <div style="display: flex; gap: 0.75rem;">
        <button 
          class="action-btn" 
          :disabled="loading || !userInput.trim()"
          @click="handleGenerate"
        >
          {{ loading ? '正在精准测算地段、还款杠杆与交易风控中...' : '开始生成房产置业与避坑规划' }}
        </button>
        <button class="icon-btn" style="padding: 0 1rem; border-radius: 10px;" @click="toggleHistoryDrawer">
          历史记录 ({{ historyList.length }})
        </button>
      </div>

      <!-- 异常提示 -->
      <div v-if="errorMsg" style="color: var(--accent-color); font-size: 0.85rem; text-align: center; margin-top: 0.5rem;">
        {{ errorMsg }}
      </div>
    </main>

    <!-- 生成结果卡片 -->
    <section v-if="result || loading" class="glass-card">
      <div class="result-header">
        <span class="result-title">房产买卖与置业规划方案</span>
        <div class="button-actions">
          <button v-if="result" class="icon-btn" @click="copyText">
            {{ copied ? '已复制文案' : '复制房产方案' }}
          </button>
          <button v-if="result" class="icon-btn" @click="resetResult">
            重置
          </button>
        </div>
      </div>

      <!-- 加载中骨架屏 -->
      <div v-if="loading" class="skeleton">
        <div class="skeleton-line" style="width: 85%"></div>
        <div class="skeleton-line" style="width: 95%"></div>
        <div class="skeleton-line" style="width: 70%"></div>
        <div class="skeleton-line" style="width: 90%"></div>
        <div class="skeleton-line" style="width: 60%"></div>
      </div>

      <!-- 渲染结果 -->
      <div v-else-if="result">
        <!-- AI 共识打分可视化看板 -->
        <div v-if="aiScores" class="scores-container" style="margin-bottom: 1.5rem; padding: 1.25rem; background: rgba(0,0,0,0.25); border-radius: 12px; border: 1px solid rgba(255,255,255,0.06);">
          <div style="font-weight: 700; font-size: 0.95rem; margin-bottom: 1rem; color: #a5b4fc; display: flex; justify-content: space-between; align-items: center;">
            <span>AI 房产置业与避坑评估看板</span>
            <span style="font-size: 0.8rem; font-weight: normal; color: var(--text-secondary);">综合置业质量分: {{ getAverageScoreFromMap(aiScores) }} / 100</span>
          </div>
          <div class="metrics-grid" style="display: grid; grid-template-columns: repeat(auto-fit, minmax(140px, 1fr)); gap: 1rem;">
            <div v-for="metric in metricsList" :key="metric.key" class="metric-item">
              <div style="display: flex; justify-content: space-between; font-size: 0.8rem; margin-bottom: 0.3rem;">
                <span style="color: var(--text-secondary);">{{ metric.label }}</span>
                <span style="font-weight: bold; color: var(--accent-color);">{{ aiScores[metric.key] || 90 }} 分</span>
              </div>
              <div class="bar-bg" style="height: 6px; background: rgba(255,255,255,0.08); border-radius: 3px; overflow: hidden;">
                <div class="bar-fill" :style="{ width: (aiScores[metric.key] || 90) + '%', background: 'var(--primary-gradient)', height: '100%', borderRadius: '3px', transition: 'width 0.5s ease' }"></div>
              </div>
            </div>
          </div>
        </div>

        <div class="output-content">{{ displayResultText }}</div>
      </div>
    </section>

    <!-- 历史记录面板 -->
    <section v-if="showHistory" class="glass-card" style="margin-top: 1rem;">
      <div class="result-header">
        <span class="result-title">本地房产置业历史记录</span>
        <button class="icon-btn" @click="showHistory = false">关闭记录</button>
      </div>

      <div v-if="historyList.length === 0" style="text-align: center; color: var(--text-secondary); padding: 1.5rem; font-size: 0.85rem;">
        暂无历史置业记录，立即输入楼盘需求开始评估吧！
      </div>

      <div v-else class="history-grid" style="display: flex; flex-direction: column; gap: 0.75rem; max-height: 320px; overflow-y: auto;">
        <div v-for="item in historyList" :key="item.id" class="history-item" style="padding: 1rem; background: rgba(0,0,0,0.2); border-radius: 10px; border: 1px solid var(--card-border);">
          <div style="display: flex; justify-content: space-between; font-size: 0.8rem; color: var(--text-secondary); margin-bottom: 0.4rem;">
            <span>{{ item.timestamp }} · [{{ item.realEstateType }} / {{ item.cityTier }} / {{ item.budget }}]</span>
            <span style="color: var(--primary-color);">评分: {{ getAverageScore(item) }}</span>
          </div>
          <div style="font-size: 0.85rem; font-weight: bold; margin-bottom: 0.4rem; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; color: var(--text-primary);">
            房屋/诉求: {{ item.input }}
          </div>
          <div style="display: flex; gap: 0.5rem;">
            <button class="icon-btn" style="font-size: 0.75rem;" @click="applyHistory(item)">套用场景</button>
            <button class="icon-btn" style="font-size: 0.75rem;" @click="viewHistoryOutput(item)">查看方案全文</button>
          </div>
        </div>
      </div>
    </section>

    <!-- 房产模版 Showcase -->
    <NomadsShowcase
      @apply-template="handleApplyTemplate"
    />

    <!-- 购房交易避坑与产权隐患红线指南 Modal -->
    <div v-if="showPropertyTipsModal" class="modal-overlay" @click.self="showPropertyTipsModal = false">
      <div class="modal-content" style="max-width: 480px;">
        <h3>购房交易避坑与产权隐患红线指南</h3>
        <p style="text-align: left; font-size: 0.825rem; margin-bottom: 1rem; color: var(--text-secondary);">
          确保财产安全、避免产权纠纷与二手房套路的核心守则：
        </p>
        <div class="modal-scroll-area" style="text-align: left; font-size: 0.825rem;">
          <div v-for="(rule, idx) in propertyRules" :key="idx" style="margin-bottom: 0.75rem; padding: 0.5rem 0.75rem; background: rgba(255,255,255,0.03); border-radius: 8px; border: 1px solid rgba(255,255,255,0.05);">
            <div style="color: var(--accent-color); font-weight: bold; margin-bottom: 0.2rem;">{{ rule.title }}</div>
            <div style="color: var(--text-primary); margin-bottom: 0.2rem;">避坑要点: {{ rule.advice }}</div>
            <div style="color: var(--text-secondary); font-size: 0.775rem;">风险红线: {{ rule.avoid }}</div>
          </div>
        </div>
        <button class="modal-btn" style="margin-top: 1rem;" @click="showPropertyTipsModal = false">关闭</button>
      </div>
    </div>

    <!-- 微信 H5 悬浮分享引导 Modal -->
    <div v-if="showShareGuide" class="modal-overlay" @click.self="showShareGuide = false">
      <div class="modal-content">
        <h3>分享房产买卖与置业规划专家</h3>
        <p>扫码关注或将链接分享给有买房、换房或租房需求的亲友同行，避免数十万资产踩坑。</p>
        
        <div class="qr-code-placeholder">
          <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 100 100" width="100%" height="100%">
            <rect width="100" height="100" fill="white"/>
            <rect x="5" y="5" width="25" height="25" fill="#110e24"/>
            <rect x="9" y="9" width="17" height="17" fill="white"/>
            <rect x="13" y="13" width="9" height="9" fill="#110e24"/>
            <rect x="70" y="5" width="25" height="25" fill="#110e24"/>
            <rect x="74" y="9" width="17" height="17" fill="white"/>
            <rect x="78" y="13" width="9" height="9" fill="#110e24"/>
            <rect x="5" y="70" width="25" height="25" fill="#110e24"/>
            <rect x="9" y="74" width="17" height="17" fill="white"/>
            <rect x="13" y="78" width="9" height="9" fill="#110e24"/>
            <rect x="35" y="10" width="8" height="8" fill="#110e24"/>
            <rect x="48" y="5" width="6" height="12" fill="#110e24"/>
            <rect x="60" y="15" width="5" height="5" fill="#110e24"/>
            <rect x="35" y="35" width="10" height="10" fill="#110e24"/>
            <rect x="50" y="45" width="15" height="8" fill="#110e24"/>
            <rect x="40" y="70" width="8" height="16" fill="#110e24"/>
            <rect x="55" y="65" width="10" height="10" fill="#110e24"/>
            <rect x="75" y="40" width="12" height="12" fill="#110e24"/>
            <rect x="75" y="75" width="15" height="15" fill="#110e24"/>
            <rect x="45" y="80" width="8" height="8" fill="#110e24"/>
          </svg>
        </div>

        <div style="font-size: 0.8rem; color: var(--text-secondary); margin-bottom: 1.5rem;">
          微信号: <span style="color: var(--primary-color); font-weight: bold;">{{ wechatId }}</span>
        </div>

        <button class="modal-btn" @click="showShareGuide = false">关闭</button>
      </div>
    </div>

    <!-- 底部隐私与服务条款链接 -->
    <footer class="footer-links">
      <button class="footer-link-btn" @click="showPrivacy = true">Privacy Policy</button>
      <button class="footer-link-btn" @click="showTerms = true">Terms of Service</button>
      <button class="footer-link-btn" @click="showContact = true">Contact Us</button>
      <a href="https://api.wuxian.xyz/sign-up?aff=OyRY" target="_blank" rel="noopener noreferrer" class="footer-link-btn">API 平台</a>
      <a href="https://www.kutuyun.com/aff/IPJKCKWF" target="_blank" rel="noopener noreferrer" class="footer-link-btn">酷兔云</a>
      <a href="https://bandwagonhost.com/aff.php?aff=48115" target="_blank" rel="noopener noreferrer" class="footer-link-btn">搬瓦工</a>
    </footer>

    <!-- 隐私政策弹窗 -->
    <div v-if="showPrivacy" class="modal-overlay" @click.self="showPrivacy = false">
      <div class="modal-content">
        <h3>Privacy Policy</h3>
        <div class="modal-text-content modal-scroll-area">
          <p>我们高度重视您的个人隐私与房产资产信息保密。您在本应用中输入的楼盘信息、家庭预算与交易意向仅用于实时大模型计算，系统不会在云端永久存储或泄露您的房产财务隐私。</p>
          <p>为了记录您的免费诊断额度，本应用会在您的浏览器本地（localStorage）保存生成历史与解锁状态。</p>
        </div>
        <button class="modal-btn" @click="showPrivacy = false">关闭</button>
      </div>
    </div>

    <!-- 服务条款弹窗 -->
    <div v-if="showTerms" class="modal-overlay" @click.self="showTerms = false">
      <div class="modal-content">
        <h3>Terms of Service</h3>
        <div class="modal-text-content modal-scroll-area">
          <p>欢迎使用网腾无限 AI 房产买卖与置业规划专家。本工具生成的地段诊断、贷款测算及谈判砍价建议仅供购房决策与置业参考。</p>
          <p>在签署购房合同或转账定金前，请务必咨询专业律师或当地不动产登记中心审核最新产调及法律政策。</p>
        </div>
        <button class="modal-btn" @click="showTerms = false">关闭</button>
      </div>
    </div>

    <!-- 联系我们弹窗 -->
    <div v-if="showContact" class="modal-overlay" @click.self="showContact = false">
      <div class="modal-content contact-modal-content">
        <h3>Contact Us</h3>
        <div class="modal-text-content contact-card-body">
          <p>如果您在使用过程中遇到任何问题，或有合作意向，可以通过以下方式联系我们：</p>
          <div class="contact-qr-container">
            <div class="contact-qr-card">
              <img :src="weixinImg" alt="微信交流" class="contact-qr-img" />
              <span class="contact-qr-label">微信交流</span>
            </div>
            <div class="contact-qr-card">
              <img :src="dingtalkImg" alt="钉钉联系" class="contact-qr-img" />
              <span class="contact-qr-label">钉钉联系</span>
            </div>
          </div>
          <p class="contact-email">反馈邮箱: <span style="color: var(--primary-color);">us@wuxian.xyz</span></p>
        </div>
        <button class="modal-btn" @click="showContact = false">关闭</button>
      </div>
    </div>

    <!-- 裂变拦截弹窗 -->
    <FissionModal 
      :visible="showFission" 
      :wechat-id="wechatId"
      @unlocked="handleUnlocked"
    />
  </div>
</template>

<script setup lang="ts">
import { ref, computed, onMounted } from 'vue';
import UserTicker from './components/UserTicker.vue';
import FissionModal from './components/FissionModal.vue';
import NomadsShowcase from './components/NomadsShowcase.vue';
import appConfig from './config.json';
import weixinImg from '../asset/weixin.png';
import dingtalkImg from '../asset/dingtalk.png';

// 配置参数
const appTitle = ref(appConfig.title || '网腾无限AI - 房产买卖与置业规划专家');
const wechatId = ref(appConfig.wechatId || 'ai_wuxian_xyz');

const inputCardRef = ref<HTMLElement | null>(null);
const userInput = ref('');
const loading = ref(false);
const errorMsg = ref('');
const result = ref('');
const copied = ref(false);

const showFission = ref(false);
const showPrivacy = ref(false);
const showTerms = ref(false);
const showContact = ref(false);
const showShareGuide = ref(false);
const showPropertyTipsModal = ref(false);

// 解析 Cookie
const getCookie = (name: string): string | null => {
  const nameEQ = name + "=";
  const ca = document.cookie.split(';');
  for (let i = 0; i < ca.length; i++) {
    let c = ca[i];
    while (c.charAt(0) === ' ') c = c.substring(1, c.length);
    if (c.indexOf(nameEQ) === 0) return c.substring(nameEQ.length, c.length);
  }
  return null;
};

// 用户登录状态
const userToken = ref(getCookie('wuxian_session'));
const isLoggedIn = computed(() => !!userToken.value);
const authUsesCount = ref(parseInt(localStorage.getItem('auth_uses') || '0', 10));

// 4 种预设类型
const realEstateTypeOptions = [
  '首套刚需购房与地段评估',
  '改善型住房换房与资产配置',
  '二手房买卖议价与砍价策略',
  '租房避坑与合同风险审核'
];
const activeRealEstateType = ref(realEstateTypeOptions[0]);

// 2 组属性：城市线级 & 购房预算
const cityTierOptions = ['一线核心城市', '强二线省会', '三四线城市', '县城老家'];
const selectedCityTier = ref('一线核心城市');

const budgetOptions = ['100万以内', '100-300万', '300-600万', '600万以上'];
const selectedBudgetBudget = ref('300-600万');

// 5 大评估指标列表
const metricsList = [
  { key: 'locationValueIndex', label: '地段升值潜能值' },
  { key: 'priceCostPerformance', label: '性价比与议价空间' },
  { key: 'loanFinancialSafety', label: '房贷杠杆安全度' },
  { key: 'layoutComfortDegree', label: '户型采光舒适度' },
  { key: 'transactionRiskControl', label: '交易避坑风控力' }
];

const aiScores = ref<Record<string, number> | null>(null);

// 历史记录定义
interface HistoryItem {
  id: string;
  timestamp: string;
  realEstateType: string;
  cityTier: string;
  budget: string;
  input: string;
  aiScores: Record<string, number> | null;
  output: string;
}

const historyList = ref<HistoryItem[]>([]);
const showHistory = ref(false);

// 房产交易避坑指南列表
const propertyRules = [
  { 
    title: '产权查封与产调审核红线', 
    advice: '签约前务必由中介或买卖双方去不动产登记中心调取最新产权调查表，核查是否有司法查封、二次抵押登记。', 
    avoid: '切勿在未查验产调原件前直接将首付款转入业主个人账户。' 
  },
  { 
    title: '阴阳合同与中介避坑防线', 
    advice: '所有关于满五唯一、学区名额使用情况及户口迁出期限均需明确写入补充协议并约定违约金。', 
    avoid: '阴阳合同涉嫌偷逃税款具有极大法律风险，中介口头承诺“包包退包过户”切勿轻信。' 
  },
  { 
    title: '户型动线与采光硬伤要点', 
    advice: '实地看房务必在冬至前后午间现场实测采光，核查梯户比、公摊面积与动静分区。', 
    avoid: '注意避开临近高架干道噪音、垃圾中转站、高压线及暗卫暗厨等不可逆硬伤。' 
  }
];

// 计算纯结果文本 (剔除打分标签 [FANGCHAN_SCORES])
const displayResultText = computed(() => {
  if (!result.value) return '';
  return result.value.replace(/\[FANGCHAN_SCORES\][\s\S]*?\[\/FANGCHAN_SCORES\]/g, '').trim();
});

// 解析打分标签
const parseAiScores = (rawText: string) => {
  const match = rawText.match(/\[FANGCHAN_SCORES\](.*?)\[\/FANGCHAN_SCORES\]/);
  if (!match) return null;
  const content = match[1];
  const scoresObj: Record<string, number> = {};
  content.split(',').forEach(item => {
    const [key, val] = item.split(':');
    if (key && val) {
      scoresObj[key.trim()] = parseInt(val.trim(), 10) || 90;
    }
  });
  return Object.keys(scoresObj).length > 0 ? scoresObj : null;
};

// 计算平均分
const getAverageScoreFromMap = (scores: Record<string, number>) => {
  const keys = Object.keys(scores);
  if (keys.length === 0) return '92.5';
  const sum = keys.reduce((acc, k) => acc + (scores[k] || 90), 0);
  return (sum / keys.length).toFixed(1);
};

const getAverageScore = (item: HistoryItem) => {
  if (!item.aiScores) return '92.5';
  return getAverageScoreFromMap(item.aiScores);
};

// 本地历史记录读取与保存
const HISTORY_KEY = 'fangchan_history_records';

const loadHistory = () => {
  try {
    const raw = localStorage.getItem(HISTORY_KEY);
    if (raw) {
      historyList.value = JSON.parse(raw);
    }
  } catch (e) {
    console.error('加载历史记录失败:', e);
  }
};

const saveHistory = (newItem: HistoryItem) => {
  try {
    historyList.value.unshift(newItem);
    if (historyList.value.length > 20) {
      historyList.value = historyList.value.slice(0, 20);
    }
    localStorage.setItem(HISTORY_KEY, JSON.stringify(historyList.value));
  } catch (e) {
    console.error('保存历史记录失败:', e);
  }
};

const toggleHistoryDrawer = () => {
  showHistory.value = !showHistory.value;
};

const applyHistory = (item: HistoryItem) => {
  userInput.value = item.input;
  if (item.realEstateType) activeRealEstateType.value = item.realEstateType;
  if (item.cityTier) selectedCityTier.value = item.cityTier;
  if (item.budget) selectedBudgetBudget.value = item.budget;
  showHistory.value = false;
  scrollToInput();
};

const viewHistoryOutput = (item: HistoryItem) => {
  result.value = item.output;
  aiScores.value = item.aiScores;
  showHistory.value = false;
};

const scrollToInput = () => {
  if (inputCardRef.value) {
    inputCardRef.value.scrollIntoView({ behavior: 'smooth' });
  }
};

// 裂变与免费次数逻辑
const checkFissionLimit = (): boolean => {
  if (isLoggedIn.value) {
    if (authUsesCount.value >= 15) {
      errorMsg.value = '您今日的登录额度 (15次) 已用完，请明日再试。';
      return false;
    }
    return true;
  }
  const freeUses = parseInt(localStorage.getItem('fangchan_free_uses') || '0', 10);
  const unlocked = localStorage.getItem('fangchan_unlocked') === 'true';
  if (freeUses >= 1 && !unlocked) {
    showFission.value = true;
    return false;
  }
  return true;
};

const incrementUsage = () => {
  if (isLoggedIn.value) {
    authUsesCount.value += 1;
    localStorage.setItem('auth_uses', authUsesCount.value.toString());
  } else {
    const freeUses = parseInt(localStorage.getItem('fangchan_free_uses') || '0', 10);
    localStorage.setItem('fangchan_free_uses', (freeUses + 1).toString());
  }
};

const handleUnlocked = () => {
  localStorage.setItem('fangchan_unlocked', 'true');
  showFission.value = false;
};

// 一键套用模板
const handleApplyTemplate = (payload: {
  prompt: string;
  realEstateType?: string;
  cityTier?: string;
  budget?: string;
}) => {
  userInput.value = payload.prompt;
  if (payload.realEstateType) activeRealEstateType.value = payload.realEstateType;
  if (payload.cityTier) selectedCityTier.value = payload.cityTier;
  if (payload.budget) selectedBudgetBudget.value = payload.budget;
  scrollToInput();
};

// 生成逻辑
const handleGenerate = async () => {
  if (!userInput.value.trim() || loading.value) return;

  if (!checkFissionLimit()) return;

  loading.value = true;
  errorMsg.value = '';
  result.value = '';
  aiScores.value = null;

  const systemPrompt = appConfig.agentConfig.prompt;
  const userContent = `【置业类型】：${activeRealEstateType.value}\n【城市线级】：${selectedCityTier.value}\n【购房总预算】：${selectedBudgetBudget.value}\n【详细诉求与房屋情况】：${userInput.value.trim()}`;

  try {
    const response = await fetch('/api/chat', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json'
      },
      body: JSON.stringify({
        messages: [
          { role: 'system', content: systemPrompt },
          { role: 'user', content: userContent }
        ],
        temperature: appConfig.agentConfig.temperature || 0.7
      })
    });

    if (!response.ok) {
      throw new Error(`请求失败: HTTP ${response.status}`);
    }

    if (response.headers.get('content-type')?.includes('text/event-stream')) {
      const reader = response.body?.getReader();
      const decoder = new TextDecoder();
      if (!reader) throw new Error('流式读取器无法创建');

      let accumulated = '';
      while (true) {
        const { done, value } = await reader.read();
        if (done) break;
        const chunk = decoder.decode(value, { stream: true });
        const lines = chunk.split('\n');
        for (const line of lines) {
          if (line.startsWith('data: ')) {
            const dataStr = line.replace('data: ', '').trim();
            if (dataStr === '[DONE]') continue;
            try {
              const parsed = JSON.parse(dataStr);
              const delta = parsed.choices?.[0]?.delta?.content || '';
              accumulated += delta;
              result.value = accumulated;
            } catch (e) {
              // 非 JSON 忽略
            }
          }
        }
      }
    } else {
      const json = await response.json();
      result.value = json.choices?.[0]?.message?.content || json.result || '';
    }

    // 解析打分
    aiScores.value = parseAiScores(result.value);

    // 扣减额度并保存历史
    incrementUsage();

    saveHistory({
      id: Date.now().toString(),
      timestamp: new Date().toLocaleString('zh-CN', { hour12: false }),
      realEstateType: activeRealEstateType.value,
      cityTier: selectedCityTier.value,
      budget: selectedBudgetBudget.value,
      input: userInput.value.trim(),
      aiScores: aiScores.value,
      output: result.value
    });

  } catch (err: any) {
    console.error(err);
    errorMsg.value = err.message || '生成方案时遇到网络异常，请重试。';
  } finally {
    loading.value = false;
  }
};

const copyText = async () => {
  if (!result.value) return;
  try {
    await navigator.clipboard.writeText(displayResultText.value);
    copied.value = true;
    setTimeout(() => {
      copied.value = false;
    }, 2000);
  } catch (e) {
    console.error('复制失败:', e);
  }
};

const resetResult = () => {
  result.value = '';
  aiScores.value = null;
  userInput.value = '';
};

onMounted(() => {
  loadHistory();
});
</script>

<style scoped>
.app-container {
  max-width: 960px;
  margin: 0 auto;
  padding: 1.5rem 1rem;
}

.floating-share-btn {
  position: fixed;
  right: 1.25rem;
  bottom: 2rem;
  z-index: 99;
  display: flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.65rem 1.1rem;
  background: var(--primary-gradient);
  border: 1px solid rgba(255, 255, 255, 0.2);
  border-radius: 30px;
  color: white;
  font-size: 0.85rem;
  font-weight: 600;
  box-shadow: 0 8px 20px rgba(99, 102, 241, 0.35);
  cursor: pointer;
  transition: all 0.25s ease;
}

.floating-share-btn:hover {
  transform: translateY(-2px) scale(1.03);
  box-shadow: 0 12px 25px rgba(99, 102, 241, 0.5);
}

.share-icon {
  width: 16px;
  height: 16px;
}

header {
  text-align: center;
  margin-bottom: 1.5rem;
}

header h1 {
  font-size: 1.8rem;
  font-weight: 800;
  background: var(--primary-gradient);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  margin-bottom: 0.4rem;
}

header p {
  font-size: 0.9rem;
  color: var(--text-secondary);
}

.glass-card {
  background: rgba(255, 255, 255, 0.03);
  border: 1px solid var(--card-border);
  border-radius: 16px;
  padding: 1.5rem;
  backdrop-filter: blur(12px);
  margin-bottom: 1.5rem;
}

.selector-group {
  margin-bottom: 1.25rem;
}

.selector-label {
  display: block;
  font-size: 0.85rem;
  font-weight: 600;
  color: var(--text-primary);
  margin-bottom: 0.5rem;
}

.style-selector {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
}

.style-option {
  padding: 0.45rem 0.9rem;
  border-radius: 8px;
  border: 1px solid var(--card-border);
  background: rgba(255, 255, 255, 0.02);
  color: var(--text-secondary);
  font-size: 0.825rem;
  cursor: pointer;
  transition: all 0.2s ease;
}

.style-option:hover {
  border-color: rgba(99, 102, 241, 0.4);
  color: var(--text-primary);
}

.style-option.active {
  background: rgba(99, 102, 241, 0.15);
  border-color: #6366f1;
  color: #a5b4fc;
  font-weight: 600;
}

textarea {
  width: 100%;
  padding: 0.85rem;
  border-radius: 10px;
  border: 1px solid var(--card-border);
  background: rgba(0, 0, 0, 0.2);
  color: var(--text-primary);
  font-size: 0.9rem;
  line-height: 1.5;
  resize: vertical;
  outline: none;
  transition: border-color 0.2s ease;
}

textarea:focus {
  border-color: #6366f1;
}

.text-link-btn {
  background: none;
  border: none;
  color: #a5b4fc;
  font-size: 0.775rem;
  cursor: pointer;
  padding: 0;
  text-decoration: underline;
}

.text-link-btn:hover {
  color: white;
}

.action-btn {
  flex: 1;
  padding: 0.8rem 1.5rem;
  background: var(--primary-gradient);
  border: none;
  border-radius: 10px;
  color: white;
  font-size: 0.95rem;
  font-weight: 700;
  cursor: pointer;
  transition: all 0.2s ease;
}

.action-btn:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.icon-btn {
  padding: 0.5rem 0.9rem;
  background: rgba(255, 255, 255, 0.05);
  border: 1px solid var(--card-border);
  border-radius: 8px;
  color: var(--text-primary);
  font-size: 0.825rem;
  cursor: pointer;
  transition: all 0.2s ease;
}

.icon-btn:hover {
  background: rgba(255, 255, 255, 0.1);
}

.result-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1rem;
  padding-bottom: 0.75rem;
  border-bottom: 1px solid var(--card-border);
}

.result-title {
  font-weight: 700;
  font-size: 1.05rem;
  color: var(--text-primary);
}

.button-actions {
  display: flex;
  gap: 0.5rem;
}

.output-content {
  white-space: pre-wrap;
  word-break: break-word;
  line-height: 1.7;
  font-size: 0.925rem;
  color: var(--text-primary);
}

.skeleton {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
  padding: 1rem 0;
}

.skeleton-line {
  height: 16px;
  background: linear-gradient(90deg, rgba(255,255,255,0.03) 25%, rgba(255,255,255,0.08) 50%, rgba(255,255,255,0.03) 75%);
  background-size: 200% 100%;
  animation: skeleton-loading 1.5s infinite;
  border-radius: 4px;
}

@keyframes skeleton-loading {
  0% { background-position: 200% 0; }
  100% { background-position: -200% 0; }
}

.footer-links {
  display: flex;
  justify-content: center;
  gap: 1.5rem;
  margin-top: 2.5rem;
  margin-bottom: 1rem;
}

.footer-link-btn {
  background: none;
  border: none;
  color: var(--text-secondary);
  font-size: 0.8rem;
  cursor: pointer;
}

.footer-link-btn:hover {
  color: var(--text-primary);
  text-decoration: underline;
}

.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.75);
  backdrop-filter: blur(6px);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1000;
  padding: 1rem;
}

.modal-content {
  background: #13111c;
  border: 1px solid var(--card-border);
  border-radius: 16px;
  padding: 1.5rem;
  width: 100%;
  max-width: 420px;
  text-align: center;
  box-shadow: 0 20px 40px rgba(0, 0, 0, 0.5);
}

.modal-content h3 {
  font-size: 1.15rem;
  margin-bottom: 0.75rem;
  color: var(--text-primary);
}

.modal-scroll-area {
  max-height: 260px;
  overflow-y: auto;
}

.modal-btn {
  width: 100%;
  padding: 0.65rem;
  background: var(--primary-gradient);
  border: none;
  border-radius: 8px;
  color: white;
  font-weight: 600;
  cursor: pointer;
}

.qr-code-placeholder {
  width: 160px;
  height: 160px;
  margin: 1rem auto;
  padding: 8px;
  background: white;
  border-radius: 8px;
}
</style>
