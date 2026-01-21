<template>
  <div class="skill-tree-container">
    <div class="glass-card back-button" @click="handleBack">
      <i class="fas fa-arrow-left"></i>
      <span>返回首页</span>
    </div>
    
    <h1 class="skill-tree-title">点亮技能树</h1>
    <p class="skill-tree-subtitle">拖拽碎片点亮你的技术栈</p>
    
    <div class="honeycomb-container">
      <div 
        v-for="(slot, index) in slots" 
        :key="index"
        class="honeycomb-slot"
        :class="{ filled: slot.filled }"
        :style="getSlotStyle(index)"
        @dragover.prevent
        @drop="handleDrop($event, index)"
      >
        <div v-if="slot.filled" class="slot-content">
          <i :class="slot.icon"></i>
          <span>{{ slot.name }}</span>
        </div>
        <div v-else class="slot-placeholder">
          <i class="fas fa-plus" style="opacity: 0.3; font-size: 1rem;"></i>
        </div>
      </div>
    </div>
    
    <div class="fragments-container">
      <div 
        v-for="(tech, index) in technologies" 
        :key="index"
        class="technology-fragment"
        :class="{ used: tech.used }"
        :style="getFragmentStyle(index)"
        draggable="true"
        @dragstart="handleDragStart($event, index)"
      >
        <i :class="tech.icon"></i>
        <span>{{ tech.name }}</span>
      </div>
    </div>
    
    <div v-if="showCompletion" class="completion-effect" @click="closeCompletion">
      <div class="completion-message">
        <h2>太棒了！</h2>
        <p>技能树已完全点亮</p>
        <div class="completion-glow"></div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, watch } from 'vue';

const technologies = ref([
  { name: 'Vue.js', icon: 'fab fa-vuejs', color: '#4FC08D', used: false },
  { name: 'Vite', icon: 'fas fa-bolt', color: '#646CFF', used: false },
  { name: 'JavaScript', icon: 'fab fa-js', color: '#F7DF1E', used: false },
  { name: 'CSS3', icon: 'fab fa-css3-alt', color: '#1572B6', used: false },
  { name: 'Java', icon: 'fab fa-java', color: '#007396', used: false },
  { name: 'Spring Boot', icon: 'fas fa-leaf', color: '#6DB33F', used: false },
  { name: 'MySQL', icon: 'fas fa-database', color: '#4479A1', used: false },
  { name: 'Redis', icon: 'fas fa-memory', color: '#DC382D', used: false },
  { name: 'Docker', icon: 'fab fa-docker', color: '#2496ED', used: false },
  { name: 'Linux', icon: 'fab fa-linux', color: '#FCC624', used: false }
]);

const slots = ref(Array(10).fill({ filled: false, icon: '', name: '' }));

const isComplete = computed(() => slots.value.every(slot => slot.filled));
const draggedIndex = ref(null);

const handleDragStart = (event, index) => {
  draggedIndex.value = index;
  event.dataTransfer.effectAllowed = 'move';
};

const handleDrop = (event, slotIndex) => {
  event.preventDefault();
  if (draggedIndex.value !== null && !slots.value[slotIndex].filled) {
    const tech = technologies.value[draggedIndex.value];
    slots.value[slotIndex] = {
      filled: true, icon: tech.icon, name: tech.name, color: tech.color
    };
    technologies.value[draggedIndex.value].used = true;
    draggedIndex.value = null;
  }
};

// 蜂巢布局坐标
const getSlotStyle = (index) => {
  const positions = [
    { top: '20px', left: '175px' }, { top: '20px', left: '300px' }, { top: '20px', left: '425px' },
    { top: '120px', left: '110px' }, { top: '120px', left: '235px' }, { top: '120px', left: '360px' }, { top: '120px', left: '485px' },
    { top: '220px', left: '175px' }, { top: '220px', left: '300px' }, { top: '220px', left: '425px' }
  ];
  return {
    ...positions[index],
    borderColor: slots.value[index].filled ? slots.value[index].color : 'rgba(255,255,255,0.3)',
    backgroundColor: slots.value[index].filled ? `${slots.value[index].color}40` : 'rgba(255,255,255,0.2)',
    boxShadow: slots.value[index].filled ? `0 0 20px ${slots.value[index].color}60` : '0 0 10px rgba(255,255,255,0.2)'
  };
};

// 【重点修改】碎片布局逻辑：更紧凑 + 错落排列
const getFragmentStyle = (index) => {
  // 每行显示的个数
  const itemsPerRow = 5;
  const row = Math.floor(index / itemsPerRow);
  const col = index % itemsPerRow;

  // 基础位置
  const baseLeft = 90; 
  // 垂直间距设为 90px，让它们紧挨着
  const rowHeight = 90; 
  // 水平间距
  const colWidth = 110; 

  // 【错位逻辑】如果是第二行(row=1)，向右偏移一半宽度的距离 (55px)
  const staggerOffset = (row % 2 === 1) ? 55 : 0;

  // 计算最终坐标，baseTop 为 0，完全由容器控制位置
  const top = row * rowHeight;
  const left = baseLeft + (col * colWidth) + staggerOffset;

  // 添加一点点随机微调，让它看起来不那么死板，但又保持队形
  // 使用固定的随机种子模拟 (index * magicNumber) 避免每次刷新乱跳太厉害，
  // 或者直接用 Math.random() 如果你希望每次刷新都不一样
  const randomRotate = (Math.random() * 10 - 5); 
  const randomY = (Math.random() * 10 - 5);

  const tech = technologies.value[index];

  return {
    top: `${top + randomY}px`,
    left: `${left}px`,
    transform: `rotate(${randomRotate}deg)`,
    opacity: tech.used ? 0.3 : 1,
    cursor: tech.used ? 'default' : 'grab',
    border: `2px solid ${tech.color}`,
    backgroundColor: `${tech.color}15`, // 很淡的背景色
    boxShadow: tech.used ? 'none' : `0 0 10px ${tech.color}30`,
    color: '#fff'
  };
};
// 处理返回
const emit = defineEmits(['back']);
const handleBack = () => emit('back');

// 完成效果控制
const showCompletion = ref(false);

// 监听完成状态变化
watch(() => isComplete.value, (newValue) => {
  if (newValue) {
    showCompletion.value = true;
  }
});

// 关闭完成效果
const closeCompletion = (event) => {
  // 只有点击空白处才关闭
  if (event.target.classList.contains('completion-effect')) {
    showCompletion.value = false;
  }
};

onMounted(() => {
  setTimeout(() => {
    // 简单的入场动画
    document.querySelectorAll('.honeycomb-slot').forEach((el, i) => {
      setTimeout(() => { el.style.opacity = '1'; el.style.transform = 'scale(1)'; }, i * 30);
    });
    document.querySelectorAll('.technology-fragment').forEach((el, i) => {
      setTimeout(() => { el.style.opacity = '1'; el.style.transform = `translateY(0) rotate(${Math.random() * 10 - 5}deg)`; }, 200 + i * 30);
    });
  }, 100);
});
</script>

<style scoped>
.skill-tree-container {
  position: relative;
  min-height: 100vh;
  padding: 10px 20px; /* 减少上下 padding */
  display: flex;
  flex-direction: column;
  align-items: center;
  overflow-y: hidden; /* 尝试锁住滚动条，让它尽量一屏展示 */
}

.back-button {
  position: absolute;
  top: 20px;
  left: 20px;
  padding: 8px 16px;
  display: flex;
  align-items: center;
  gap: 8px;
  cursor: pointer;
  color: rgba(255,255,255,0.8);
  background: rgba(255, 255, 255, 0.05);
  border-radius: 20px;
  z-index: 10;
}

.skill-tree-title {
  font-size: 1.8rem;
  font-weight: bold;
  color: #fff;
  margin-top: 20px;
  margin-bottom: 5px;
}

.skill-tree-subtitle {
  font-size: 0.9rem;
  color: rgba(255, 255, 255, 0.6);
  margin-bottom: 20px; /* 标题和蜂巢的距离 */
}

/* 蜂巢容器 */
.honeycomb-container {
  position: relative;
  width: 700px;
  /* 精确控制高度：最后一排蜂巢的 top(220) + height(138) ≈ 358 */
  height: 360px; 
  margin-bottom: 10px; /* 蜂巢和下方碎片的间距非常小 */
}

/* 蜂巢槽位 */
.honeycomb-slot {
  position: absolute;
  width: 120px;
  height: 138px;
  clip-path: polygon(50% 0%, 100% 25%, 100% 75%, 50% 100%, 0% 75%, 0% 25%);
  border: 1px dashed rgba(255, 255, 255, 0.3);
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.3s cubic-bezier(0.34, 1.56, 0.64, 1);
  opacity: 0;
  transform: scale(0.5);
  background: rgba(255,255,255,0.2); /* 加深一点背景，突出轮廓 */
}

.honeycomb-slot.filled {
  border-style: solid;
  border-width: 2px;
  background: rgba(0,0,0,0.5) !important; /* 填充后背景变深 */
  z-index: 5;
}

.slot-content {
  display: flex;
  flex-direction: column;
  align-items: center;
  z-index: 10;
}

/* 碎片容器 */
.fragments-container {
  position: relative;
  width: 700px;
  height: 200px; /* 两行的高度足够了 */
  /* 不需要 margin-top，因为蜂巢高度已经固定且刚好 */
}

/* 碎片样式 */
.technology-fragment {
  position: absolute;
  width: 80px; /* 缩小一点碎片，让排列更精致 */
  height: 80px;
  border-radius: 50%;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  cursor: grab;
  transition: transform 0.2s, opacity 0.3s;
  opacity: 0;
  transform: translateY(30px);
  backdrop-filter: blur(4px);
  /* 增加内阴影让圈圈更有立体感 */
  box-shadow: inset 0 0 10px rgba(255,255,255,0.1); 
}

.technology-fragment:hover {
  transform: scale(1.15) !important;
  z-index: 100;
}

.technology-fragment:active {
  cursor: grabbing;
}

.technology-fragment i {
  font-size: 1.8rem;
  margin-bottom: 4px;
}

.technology-fragment span {
  font-size: 0.7rem;
  font-weight: 600;
}

.completion-effect {
  position: fixed;
  inset: 0;
  background: rgba(0, 0, 0, 0.9);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 999;
  animation: fadeIn 0.5s;
}

.completion-message { text-align: center; color: white; }
.completion-message h2 { font-size: 3rem; margin-bottom: 20px; }

@keyframes fadeIn { from { opacity: 0; } to { opacity: 1; } }

/* 移动端适配 */
@media (max-width: 768px) {
  .skill-tree-container { overflow-y: auto; }
  .honeycomb-container { transform: scale(0.7); transform-origin: top center; height: 260px; margin-bottom: 0; }
  .fragments-container { transform: scale(0.8); transform-origin: top center; margin-top: -20px; }
}
</style>