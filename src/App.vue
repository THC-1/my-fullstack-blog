<script setup>
import { ref, onMounted, onUnmounted } from 'vue';
import SkillTree from './components/SkillTree.vue';

// --- 1. 导航状态 ---
const currentView = ref('home');

// --- 2. 时钟逻辑 (保持不变) ---
const clockText = ref('00:00:00');
const dateText = ref('');
let timer = null;

// --- 3. 打字效果逻辑 ---
const typingText = ref('');
const fullText = '从0到1，虚拟跨越现实。';
let typingIndex = 0;
let typingTimer = null;

const updateClock = () => {
  const now = new Date();
  const pad = (n) => String(n).padStart(2, '0');
  clockText.value = `${pad(now.getHours())}:${pad(now.getMinutes())}:${pad(now.getSeconds())}`;
  
  const weekDays = ['星期日', '星期一', '星期二', '星期三', '星期四', '星期五', '星期六'];
  dateText.value = `${now.getFullYear()}年 ${pad(now.getMonth() + 1)}月 ${pad(now.getDate())}日 ${weekDays[now.getDay()]}`;
};

// --- 4. 功能卡片数据 ---
const features = ref([
  { icon: 'fas fa-laptop-code', title: '前端开发', desc: '掌握现代前端技术栈，从HTML/CSS到React、Vue等框架' },
  { icon: 'fas fa-server', title: '后端开发', desc: '学习服务器端编程，数据库设计，API开发等核心技能' },
  { icon: 'fas fa-cloud', title: 'DevOps', desc: '了解持续集成部署，容器化技术，云服务等DevOps实践' }
]);

// --- 5. 交互逻辑：平滑滚动 ---
const featuresSectionRef = ref(null); // 获取 DOM 元素

const handleLearnMore = () => {
  // 核心逻辑：只是简单地指挥浏览器“滚过去”
  // 不需要 nextTick，因为元素一直都在页面上
  featuresSectionRef.value?.scrollIntoView({ 
    behavior: 'smooth', 
    block: 'start' // 滚到元素的顶部对齐屏幕顶部
  });
};

// --- 6. 导航方法 ---
const goToSkillTree = () => {
  currentView.value = 'skillTree';
};

const goToHome = () => {
  currentView.value = 'home';
};

const startTyping = () => {
  if (typingIndex < fullText.length) {
    typingText.value += fullText.charAt(typingIndex);
    typingIndex++;
    typingTimer = setTimeout(startTyping, 400);
  }
};

onMounted(() => {
  updateClock();
  timer = setInterval(updateClock, 1000);
  startTyping();
});

onUnmounted(() => {
  if (timer) clearInterval(timer);
  if (typingTimer) clearTimeout(typingTimer);
});
</script>

<template>
  <div v-if="currentView === 'home'">
    <div class="overlay"></div>
    <div class="container">
      <div class="left-col">
        <div class="glass-card sidebar-card fade-in-up">
          <div class="brand-section">
            <div class="brand-avatar"><i class="fas fa-code"></i></div>
            <div class="brand-info">
              <h2>好难</h2>
              <p>开启你的全栈之旅</p>
            </div>
          </div>
          <div class="divider"></div>
          <div class="nav-section">
            <div class="nav-item"><i class="fas fa-home"></i><span>首页</span></div>
            <div class="nav-item"><i class="fas fa-book"></i><span>学习路径</span></div>
            <div class="nav-item"><i class="fas fa-code"></i><span>项目实战</span></div>
            <div class="nav-item"><i class="fas fa-user"></i><span>个人中心</span></div>
          </div>
          <div class="divider"></div>
          <div class="social-section">
            <div class="social-title">Connect</div>
            <div class="social-links">
              <i class="fab fa-github"></i>
              <i class="fab fa-linkedin"></i>
              <i class="fas fa-envelope"></i>
            </div>
          </div>
        </div>
      </div>

      <div class="right-col">
        <div class="hero-section fade-in-up stagger-3">
          <div class="hero-title">开启你的<br>全栈之旅</div>
          <div class="hero-subtitle">从前端到后端，从设计到部署，一站式全栈开发学习平台。</div>
          <div class="typing-text">{{ typingText }}</div>
          
          <div class="cta-section">
            <button class="btn btn-primary" @click="goToSkillTree">开始探索</button>
            <button class="btn btn-secondary" @click="handleLearnMore">了解更多</button>
          </div>
          
          <div class="minimal-time-card fade-in-up stagger-4">
            <div id="date">{{ dateText }}</div>
            <div id="clock">{{ clockText }}</div>
            <div id="weather">地球 阴 26°C</div>
          </div>
        </div>
      </div>
    </div>

    <div 
      ref="featuresSectionRef" 
      class="features-section"
    >
      <div 
        v-for="(item, index) in features" 
        :key="index"
        class="glass-card feature-card fade-in-up"
        :style="{ animationDelay: (index * 0.1 + 0.5) + 's' }" 
      >
        <div class="feature-icon"><i :class="item.icon"></i></div>
        <div class="feature-title">{{ item.title }}</div>
        <div class="feature-desc">{{ item.desc }}</div>
      </div>
    </div>
  </div>
  
  <div v-else-if="currentView === 'skillTree'">
    <SkillTree @back="goToHome" />
  </div>
</template>

<style scoped>
.features-section {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 40px;
  padding: 300px 0 60px;
  min-height: 100vh;
  width: 95%;
  max-width: 1200px;
  margin: 0 auto;
  align-content: start;
}

.typing-text {
  font-size: 1.2rem;
  font-weight: 300;
  opacity: 0.9;
  letter-spacing: 2px;
  margin: 20px 0;
  min-height: 1.5em;
}
</style>