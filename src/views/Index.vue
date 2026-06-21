<template>
  <div class="island-container">
    <div class="island-header">
      <h1>🏝️ 海岛生存</h1>
      <p>在荒岛上建立你的生存基地</p>
    </div>
    
    <div class="island-main">
      <div class="stats-panel">
        <div class="stat-card">
          <div class="stat-icon">🍖</div>
          <div class="stat-content">
            <div class="stat-number">{{ resources.food }}</div>
            <div class="stat-label">食物</div>
          </div>
        </div>
        
        <div class="stat-card">
          <div class="stat-icon">💧</div>
          <div class="stat-content">
            <div class="stat-number">{{ resources.water }}</div>
            <div class="stat-label">淡水</div>
          </div>
        </div>
        
        <div class="stat-card">
          <div class="stat-icon">🪵</div>
          <div class="stat-content">
            <div class="stat-number">{{ resources.wood }}</div>
            <div class="stat-label">木材</div>
          </div>
        </div>
        
        <div class="stat-card">
          <div class="stat-icon">⛏️</div>
          <div class="stat-content">
            <div class="stat-number">{{ resources.stone }}</div>
            <div class="stat-label">石头</div>
          </div>
        </div>

        <div class="stat-card">
          <div class="stat-icon">🔍</div>
          <div class="stat-content">
            <div class="stat-number">{{ totalPatrolCount }}</div>
            <div class="stat-label">巡查次数</div>
          </div>
        </div>
      </div>
      
      <div class="actions-panel">
        <h3>📋 可执行操作</h3>
        
        <div class="action-grid">
          <div class="action-card" @click="gatherFood">
            <div class="action-icon">🍓</div>
            <div class="action-title">采集食物</div>
            <div class="action-desc">在岛上寻找可食用的果实和动物</div>
            <div class="action-time">耗时: 30秒</div>
          </div>
          
          <div class="action-card" @click="collectWater">
            <div class="action-icon">💧</div>
            <div class="action-title">收集淡水</div>
            <div class="action-desc">收集雨水或净化海水</div>
            <div class="action-time">耗时: 1分钟</div>
          </div>
          
          <div class="action-card" @click="chopWood">
            <div class="action-icon">🪓</div>
            <div class="action-title">砍伐木材</div>
            <div class="action-desc">砍伐树木获取木材资源</div>
            <div class="action-time">耗时: 2分钟</div>
          </div>
          
          <div class="action-card" @click="mineStone">
            <div class="action-icon">⛏️</div>
            <div class="action-title">挖掘石头</div>
            <div class="action-desc">在岛上挖掘石头资源</div>
            <div class="action-time">耗时: 3分钟</div>
          </div>
          
          <div class="action-card" @click="buildShelter">
            <div class="action-icon">🏠</div>
            <div class="action-title">建造庇护所</div>
            <div class="action-desc">建造一个安全的住所</div>
            <div class="action-cost">需要: 50木材, 30石头</div>
          </div>
          
          <div class="action-card" @click="craftTools">
            <div class="action-icon">🔨</div>
            <div class="action-title">制作工具</div>
            <div class="action-desc">制作更高效的生存工具</div>
            <div class="action-cost">需要: 20木材, 10石头</div>
          </div>
        </div>
      </div>
      
      <div class="map-panel">
        <h3>🗺️ 海岛地图 <span class="map-subtitle">点击已探索区域进行巡查</span></h3>
        <div class="map-container">
          <div class="map-grid">
            <div v-for="(cell, index) in mapGrid" :key="index" 
                 :class="['map-cell', cell.type, { 
                   'explored': cell.explored, 
                   'cooling': isCooling(cell),
                   'patrolable': cell.explored && !isCooling(cell) && cell.type !== 'camp'
                 }]"
                 @click="handleCellClick(index)">
              <span class="cell-icon">{{ cell.icon }}</span>
              <div v-if="cell.explored && cell.type !== 'camp'" class="cell-info">
                <span v-if="isCooling(cell)" class="cooldown-timer">
                  {{ formatCooldown(getRemainingCooldown(cell)) }}
                </span>
                <span v-else class="patrol-hint">可巡查</span>
                <span class="patrol-count">巡查{{ cell.patrolCount }}次</span>
              </div>
              <div v-if="isCooling(cell)" class="cooldown-overlay">
                <div class="cooldown-progress" :style="{ height: getCooldownProgress(cell) + '%' }"></div>
              </div>
            </div>
          </div>
          <div class="map-legend">
            <div class="legend-item">
              <span class="legend-icon">🌳</span>
              <span>森林</span>
            </div>
            <div class="legend-item">
              <span class="legend-icon">🏔️</span>
              <span>山地</span>
            </div>
            <div class="legend-item">
              <span class="legend-icon">🌊</span>
              <span>海洋</span>
            </div>
            <div class="legend-item">
              <span class="legend-icon">🏠</span>
              <span>营地</span>
            </div>
            <div class="legend-item">
              <span class="legend-icon patrolable-dot"></span>
              <span>可巡查</span>
            </div>
            <div class="legend-item">
              <span class="legend-icon cooling-dot"></span>
              <span>冷却中</span>
            </div>
          </div>
        </div>
      </div>

      <div v-if="selectedCell !== null" class="patrol-detail-panel">
        <h3>📍 区域详情 - {{ mapGrid[selectedCell].icon }} {{ getRegionName(mapGrid[selectedCell].type) }}</h3>
        <div class="patrol-detail-content">
          <div class="detail-row">
            <span class="detail-label">状态:</span>
            <span class="detail-value">
              <el-tag :type="getCellStatusType(mapGrid[selectedCell])" size="small">
                {{ getCellStatusText(mapGrid[selectedCell]) }}
              </el-tag>
            </span>
          </div>
          <div class="detail-row">
            <span class="detail-label">巡查次数:</span>
            <span class="detail-value">{{ mapGrid[selectedCell].patrolCount }} 次</span>
          </div>
          <div class="detail-row">
            <span class="detail-label">冷却时间:</span>
            <span class="detail-value">{{ formatCooldown(getRegionConfig(mapGrid[selectedCell].type).cooldown) }}</span>
          </div>
          <div class="detail-row">
            <span class="detail-label">预计收益:</span>
            <span class="detail-value">{{ getEstimatedGainText(mapGrid[selectedCell]) }}</span>
          </div>
          <div class="detail-actions">
            <el-button 
              type="primary" 
              :disabled="!canPatrol(mapGrid[selectedCell])"
              @click="patrolCell(selectedCell)">
              {{ isCooling(mapGrid[selectedCell]) ? '冷却中' : '开始巡查' }}
            </el-button>
            <el-button @click="selectedCell = null">关闭</el-button>
          </div>
        </div>
      </div>
    </div>
    
    <div class="message-log">
      <h3>📜 生存日志</h3>
      <div class="log-list">
        <div v-for="(msg, index) in messageLog" :key="index" 
             :class="['log-item', msg.type ? 'log-' + msg.type : '']">
          <span class="log-time">{{ msg.time }}</span>
          <span class="log-content">{{ msg.content }}</span>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, onUnmounted } from 'vue';
import { ElMessage, ElMessageBox } from 'element-plus';

const resources = ref({
  food: 100,
  water: 100,
  wood: 100,
  stone: 100
});

const messageLog = ref([
  { time: '00:00', content: '你来到了一个荒岛，开始你的生存之旅吧！', type: 'info' }
]);

const selectedCell = ref(null);
const currentTime = ref(Date.now());
let cooldownTimer = null;

const regionConfigs = {
  forest: {
    name: '森林区域',
    cooldown: 60000,
    exploreTime: 5000,
    patrolTime: 3000,
    baseGain: { food: [10, 25], wood: [5, 15] },
    patrolGainRatio: 0.5,
    dangerChance: 0.1
  },
  mountain: {
    name: '山地区域',
    cooldown: 120000,
    exploreTime: 8000,
    patrolTime: 5000,
    baseGain: { stone: [10, 20], wood: [3, 8] },
    patrolGainRatio: 0.4,
    dangerChance: 0.15
  },
  ocean: {
    name: '海洋区域',
    cooldown: 180000,
    exploreTime: 10000,
    patrolTime: 6000,
    baseGain: { food: [8, 18], water: [10, 20] },
    patrolGainRatio: 0.45,
    dangerChance: 0.2
  },
  camp: {
    name: '营地',
    cooldown: 0,
    exploreTime: 0,
    patrolTime: 0,
    baseGain: {},
    patrolGainRatio: 0,
    dangerChance: 0
  }
};

const createMapCell = (type, explored = false) => {
  const iconMap = { forest: '🌳', mountain: '🏔️', ocean: '🌊', camp: '🏠' };
  return {
    type,
    icon: iconMap[type],
    explored,
    patrolCount: 0,
    lastPatrolTime: 0,
    patrolRecords: []
  };
};

const mapGrid = ref([
  createMapCell('forest', true),
  createMapCell('forest', true),
  createMapCell('mountain', false),
  createMapCell('ocean', false),
  createMapCell('camp', true),
  createMapCell('forest', false),
  createMapCell('ocean', false),
  createMapCell('mountain', false),
  createMapCell('forest', false)
]);

const totalPatrolCount = computed(() => {
  return mapGrid.value.reduce((sum, cell) => sum + cell.patrolCount, 0);
});

const addMessage = (content, type = 'info') => {
  const now = new Date();
  const time = `${now.getHours().toString().padStart(2, '0')}:${now.getMinutes().toString().padStart(2, '0')}`;
  messageLog.value.push({ time, content, type });
  if (messageLog.value.length > 30) {
    messageLog.value.shift();
  }
};

const getRegionConfig = (type) => regionConfigs[type] || regionConfigs.forest;

const getRegionName = (type) => getRegionConfig(type).name;

const isCooling = (cell) => {
  if (!cell.explored || cell.type === 'camp') return false;
  const config = getRegionConfig(cell.type);
  if (config.cooldown === 0) return false;
  return currentTime.value - cell.lastPatrolTime < config.cooldown;
};

const getRemainingCooldown = (cell) => {
  if (!isCooling(cell)) return 0;
  const config = getRegionConfig(cell.type);
  return config.cooldown - (currentTime.value - cell.lastPatrolTime);
};

const getCooldownProgress = (cell) => {
  if (!isCooling(cell)) return 0;
  const config = getRegionConfig(cell.type);
  const remaining = getRemainingCooldown(cell);
  return Math.floor((remaining / config.cooldown) * 100);
};

const formatCooldown = (ms) => {
  if (ms <= 0) return '就绪';
  const totalSeconds = Math.ceil(ms / 1000);
  const minutes = Math.floor(totalSeconds / 60);
  const seconds = totalSeconds % 60;
  if (minutes > 0) {
    return `${minutes}分${seconds.toString().padStart(2, '0')}秒`;
  }
  return `${seconds}秒`;
};

const canPatrol = (cell) => {
  return cell.explored && cell.type !== 'camp' && !isCooling(cell);
};

const getCellStatusType = (cell) => {
  if (!cell.explored) return 'info';
  if (cell.type === 'camp') return 'success';
  if (isCooling(cell)) return 'warning';
  return 'success';
};

const getCellStatusText = (cell) => {
  if (!cell.explored) return '未探索';
  if (cell.type === 'camp') return '营地';
  if (isCooling(cell)) return '冷却中';
  return '可巡查';
};

const getEstimatedGainText = (cell) => {
  const config = getRegionConfig(cell.type);
  if (Object.keys(config.baseGain).length === 0) return '无';
  
  const gains = [];
  const ratio = cell.patrolCount === 0 ? 1 : config.patrolGainRatio;
  
  for (const [resource, range] of Object.entries(config.baseGain)) {
    const min = Math.floor(range[0] * ratio);
    const max = Math.floor(range[1] * ratio);
    const resourceNames = { food: '食物', water: '水', wood: '木材', stone: '石头' };
    gains.push(`${resourceNames[resource]} ${min}-${max}`);
  }
  
  return gains.join('、');
};

const performAction = (name, cost, gain, time) => {
  for (const [resource, amount] of Object.entries(cost)) {
    if (resources.value[resource] < amount) {
      ElMessage.error(`资源不足，无法${name}`);
      return false;
    }
  }
  
  for (const [resource, amount] of Object.entries(cost)) {
    resources.value[resource] -= amount;
  }
  
  addMessage(`开始${name}...`);
  
  setTimeout(() => {
    for (const [resource, amount] of Object.entries(gain)) {
      resources.value[resource] += amount;
    }
    addMessage(`${name}完成！获得了${formatGain(gain)}`, 'success');
    ElMessage.success(`${name}完成！`);
  }, time);
  
  return true;
};

const formatGain = (gain) => {
  const names = { food: '食物', water: '水', wood: '木材', stone: '石头' };
  return Object.entries(gain).map(([k, v]) => `${v}${names[k] || k}`).join('、');
};

const gatherFood = () => {
  performAction('采集食物', {}, { food: 20 }, 30000);
};

const collectWater = () => {
  performAction('收集淡水', {}, { water: 30 }, 60000);
};

const chopWood = () => {
  performAction('砍伐木材', {}, { wood: 15 }, 120000);
};

const mineStone = () => {
  performAction('挖掘石头', {}, { stone: 10 }, 180000);
};

const buildShelter = () => {
  if (performAction('建造庇护所', { wood: 50, stone: 30 }, {}, 300000)) {
    addMessage('庇护所建造完成！你现在有了一个安全的住所。', 'success');
  }
};

const craftTools = () => {
  if (performAction('制作工具', { wood: 20, stone: 10 }, {}, 120000)) {
    addMessage('工具制作完成！你的工作效率提高了。', 'success');
  }
};

const handleCellClick = (index) => {
  const cell = mapGrid.value[index];
  
  if (!cell.explored) {
    exploreCell(index);
  } else if (cell.type === 'camp') {
    selectedCell.value = index;
    ElMessage.info('这是你的营地，是安全的基地');
  } else if (isCooling(cell)) {
    selectedCell.value = index;
    ElMessage.warning(`该区域正在冷却中，还需 ${formatCooldown(getRemainingCooldown(cell))}`);
  } else {
    selectedCell.value = index;
  }
};

const exploreCell = (index) => {
  const cell = mapGrid.value[index];
  const config = getRegionConfig(cell.type);
  
  ElMessageBox.confirm(
    `确定要探索这个${config.name}吗？可能会遇到危险或发现资源。`,
    '探索未知区域',
    {
      confirmButtonText: '开始探索',
      cancelButtonText: '取消',
      type: 'warning'
    }
  ).then(() => {
    addMessage(`开始探索${cell.icon}${config.name}...`, 'info');
    
    setTimeout(() => {
      cell.explored = true;
      
      const random = Math.random();
      if (random < config.dangerChance) {
        const foodLoss = Math.floor(Math.random() * 10) + 5;
        const waterLoss = Math.floor(Math.random() * 10) + 5;
        resources.value.food = Math.max(0, resources.value.food - foodLoss);
        resources.value.water = Math.max(0, resources.value.water - waterLoss);
        addMessage(`探索${config.name}时遇到了危险！损失了${foodLoss}食物和${waterLoss}水`, 'danger');
        ElMessage.warning(`探索遇到危险！损失了${foodLoss}食物和${waterLoss}水`);
      } else {
        const gain = {};
        for (const [resource, range] of Object.entries(config.baseGain)) {
          gain[resource] = Math.floor(Math.random() * (range[1] - range[0] + 1)) + range[0];
          resources.value[resource] += gain[resource];
        }
        addMessage(`探索${config.name}成功！获得${formatGain(gain)}`, 'success');
        ElMessage.success(`探索成功！获得${formatGain(gain)}`);
      }
      
      cell.lastPatrolTime = currentTime.value;
      cell.patrolRecords.push({
        type: 'explore',
        time: currentTime.value,
        result: random < config.dangerChance ? 'danger' : 'success'
      });
    }, config.exploreTime);
  }).catch(() => {
    addMessage('取消了探索', 'info');
  });
};

const patrolCell = (index) => {
  const cell = mapGrid.value[index];
  const config = getRegionConfig(cell.type);
  
  if (!canPatrol(cell)) {
    ElMessage.warning('该区域暂时无法巡查');
    return;
  }
  
  addMessage(`开始巡查${cell.icon}${config.name}...`, 'info');
  
  setTimeout(() => {
    cell.patrolCount++;
    cell.lastPatrolTime = currentTime.value;
    
    const random = Math.random();
    if (random < config.dangerChance * 0.5) {
      const loss = Math.floor(Math.random() * 5) + 2;
      resources.value.food = Math.max(0, resources.value.food - loss);
      resources.value.water = Math.max(0, resources.value.water - loss);
      addMessage(`巡查${config.name}时遇到小危险！损失了${loss}食物和${loss}水`, 'warning');
      ElMessage.warning(`巡查遇到小危险！损失了${loss}食物和${loss}水`);
      
      cell.patrolRecords.push({
        type: 'patrol',
        time: currentTime.value,
        result: 'danger',
        loss: { food: loss, water: loss }
      });
    } else {
      const gain = {};
      const ratio = config.patrolGainRatio;
      for (const [resource, range] of Object.entries(config.baseGain)) {
        const min = Math.floor(range[0] * ratio);
        const max = Math.floor(range[1] * ratio);
        gain[resource] = Math.floor(Math.random() * (max - min + 1)) + min;
        resources.value[resource] += gain[resource];
      }
      addMessage(`第${cell.patrolCount}次巡查${config.name}完成！获得${formatGain(gain)}`, 'success');
      ElMessage.success(`巡查完成！获得${formatGain(gain)}`);
      
      cell.patrolRecords.push({
        type: 'patrol',
        time: currentTime.value,
        result: 'success',
        gain
      });
    }
  }, config.patrolTime);
};

onMounted(() => {
  addMessage('欢迎来到海岛生存游戏！', 'success');
  
  cooldownTimer = setInterval(() => {
    currentTime.value = Date.now();
  }, 1000);
  
  setInterval(() => {
    resources.value.food -= 5;
    resources.value.water -= 5;
    
    if (resources.value.food <= 0 || resources.value.water <= 0) {
      ElMessageBox.alert(
        '你的食物或水耗尽了，游戏结束！',
        '游戏结束',
        {
          confirmButtonText: '重新开始',
          type: 'error'
        }
      ).then(() => {
        resources.value.food = 100;
        resources.value.water = 100;
        resources.value.wood = 100;
        resources.value.stone = 100;
        mapGrid.value = [
          createMapCell('forest', true),
          createMapCell('forest', true),
          createMapCell('mountain', false),
          createMapCell('ocean', false),
          createMapCell('camp', true),
          createMapCell('forest', false),
          createMapCell('ocean', false),
          createMapCell('mountain', false),
          createMapCell('forest', false)
        ];
        selectedCell.value = null;
        addMessage('重新开始游戏！', 'success');
      });
    }
  }, 60000);
});

onUnmounted(() => {
  if (cooldownTimer) {
    clearInterval(cooldownTimer);
  }
});
</script>

<style scoped>
.island-container {
  min-height: 100vh;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  padding: 20px;
}

.island-header {
  text-align: center;
  color: white;
  margin-bottom: 30px;
}

.island-header h1 {
  font-size: 48px;
  margin: 0 0 10px 0;
  text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.3);
}

.island-header p {
  font-size: 18px;
  margin: 0;
  opacity: 0.9;
}

.island-main {
  max-width: 1200px;
  margin: 0 auto;
}

.stats-panel {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
  gap: 15px;
  margin-bottom: 30px;
}

.stat-card {
  background: white;
  border-radius: 12px;
  padding: 16px;
  display: flex;
  align-items: center;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
}

.stat-icon {
  font-size: 36px;
  margin-right: 16px;
}

.stat-content {
  flex: 1;
}

.stat-number {
  font-size: 24px;
  font-weight: bold;
  color: #333;
  margin-bottom: 2px;
}

.stat-label {
  font-size: 12px;
  color: #666;
}

.actions-panel {
  background: white;
  border-radius: 12px;
  padding: 30px;
  margin-bottom: 30px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
}

.actions-panel h3 {
  margin: 0 0 20px 0;
  font-size: 24px;
  color: #333;
}

.action-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 20px;
}

.action-card {
  background: #f8f9fa;
  border-radius: 8px;
  padding: 20px;
  cursor: pointer;
  transition: all 0.3s ease;
  border: 2px solid transparent;
}

.action-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 8px 16px rgba(0, 0, 0, 0.1);
  border-color: #667eea;
}

.action-icon {
  font-size: 48px;
  margin-bottom: 12px;
}

.action-title {
  font-size: 18px;
  font-weight: bold;
  color: #333;
  margin-bottom: 8px;
}

.action-desc {
  font-size: 14px;
  color: #666;
  margin-bottom: 8px;
}

.action-time,
.action-cost {
  font-size: 12px;
  color: #999;
}

.map-panel {
  background: white;
  border-radius: 12px;
  padding: 30px;
  margin-bottom: 30px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
}

.map-panel h3 {
  margin: 0 0 20px 0;
  font-size: 24px;
  color: #333;
  display: flex;
  align-items: center;
  gap: 12px;
}

.map-subtitle {
  font-size: 14px;
  font-weight: normal;
  color: #999;
}

.map-container {
  text-align: center;
}

.map-grid {
  display: grid;
  grid-template-columns: repeat(3, 120px);
  gap: 12px;
  justify-content: center;
  margin-bottom: 30px;
}

.map-cell {
  width: 120px;
  height: 120px;
  background: #f0f0f0;
  border-radius: 12px;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  font-size: 40px;
  cursor: pointer;
  transition: all 0.3s ease;
  border: 2px solid #ddd;
  position: relative;
  overflow: hidden;
}

.map-cell:hover {
  transform: scale(1.05);
  border-color: #667eea;
}

.map-cell.explored {
  background: #e8f4fa;
  border-color: #409eff;
}

.map-cell.patrolable {
  background: linear-gradient(135deg, #f0f9eb 0%, #e1f3d8 100%);
  border-color: #67c23a;
  animation: pulse-green 2s infinite;
}

@keyframes pulse-green {
  0%, 100% {
    box-shadow: 0 0 0 0 rgba(103, 194, 58, 0.4);
  }
  50% {
    box-shadow: 0 0 0 8px rgba(103, 194, 58, 0);
  }
}

.map-cell.cooling {
  background: #fdf6ec;
  border-color: #e6a23c;
  cursor: not-allowed;
}

.map-cell.cooling:hover {
  transform: none;
}

.cell-icon {
  font-size: 36px;
  z-index: 2;
}

.cell-info {
  display: flex;
  flex-direction: column;
  align-items: center;
  margin-top: 4px;
  z-index: 2;
}

.cooldown-timer {
  font-size: 11px;
  font-weight: bold;
  color: #e6a23c;
  background: rgba(255, 255, 255, 0.9);
  padding: 2px 6px;
  border-radius: 4px;
}

.patrol-hint {
  font-size: 11px;
  font-weight: bold;
  color: #67c23a;
  background: rgba(255, 255, 255, 0.9);
  padding: 2px 6px;
  border-radius: 4px;
}

.patrol-count {
  font-size: 10px;
  color: #666;
  margin-top: 2px;
}

.cooldown-overlay {
  position: absolute;
  bottom: 0;
  left: 0;
  right: 0;
  height: 100%;
  pointer-events: none;
  z-index: 1;
}

.cooldown-progress {
  position: absolute;
  bottom: 0;
  left: 0;
  right: 0;
  background: linear-gradient(to top, rgba(230, 162, 60, 0.2), transparent);
  transition: height 1s linear;
}

.map-legend {
  display: flex;
  justify-content: center;
  gap: 20px;
  flex-wrap: wrap;
}

.legend-item {
  display: flex;
  align-items: center;
  gap: 6px;
  font-size: 13px;
  color: #666;
}

.legend-icon {
  font-size: 20px;
}

.legend-icon.patrolable-dot {
  width: 12px;
  height: 12px;
  border-radius: 50%;
  background: #67c23a;
  display: inline-block;
}

.legend-icon.cooling-dot {
  width: 12px;
  height: 12px;
  border-radius: 50%;
  background: #e6a23c;
  display: inline-block;
}

.patrol-detail-panel {
  background: white;
  border-radius: 12px;
  padding: 24px;
  margin-bottom: 30px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
}

.patrol-detail-panel h3 {
  margin: 0 0 16px 0;
  font-size: 20px;
  color: #333;
}

.patrol-detail-content {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.detail-row {
  display: flex;
  align-items: center;
  gap: 12px;
}

.detail-label {
  font-size: 14px;
  color: #999;
  min-width: 80px;
}

.detail-value {
  font-size: 14px;
  color: #333;
  font-weight: 500;
}

.detail-actions {
  display: flex;
  gap: 12px;
  margin-top: 8px;
}

.message-log {
  background: white;
  border-radius: 12px;
  padding: 30px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
}

.message-log h3 {
  margin: 0 0 20px 0;
  font-size: 24px;
  color: #333;
}

.log-list {
  max-height: 300px;
  overflow-y: auto;
  border: 1px solid #eee;
  border-radius: 8px;
  padding: 10px;
}

.log-item {
  display: flex;
  margin-bottom: 8px;
  padding: 8px;
  background: #f8f9fa;
  border-radius: 4px;
  border-left: 3px solid #ddd;
}

.log-item.log-success {
  background: #f0f9eb;
  border-left-color: #67c23a;
}

.log-item.log-success .log-content {
  color: #67c23a;
}

.log-item.log-danger {
  background: #fef0f0;
  border-left-color: #f56c6c;
}

.log-item.log-danger .log-content {
  color: #f56c6c;
}

.log-item.log-warning {
  background: #fdf6ec;
  border-left-color: #e6a23c;
}

.log-item.log-warning .log-content {
  color: #e6a23c;
}

.log-item.log-info {
  background: #ecf5ff;
  border-left-color: #409eff;
}

.log-time {
  font-weight: bold;
  color: #409eff;
  margin-right: 12px;
  min-width: 60px;
  font-size: 13px;
}

.log-content {
  flex: 1;
  color: #666;
  font-size: 13px;
}

@media (max-width: 768px) {
  .island-header h1 {
    font-size: 32px;
  }
  
  .stats-panel {
    grid-template-columns: repeat(2, 1fr);
  }
  
  .action-grid {
    grid-template-columns: 1fr;
  }
  
  .map-grid {
    grid-template-columns: repeat(3, 90px);
    gap: 8px;
  }
  
  .map-cell {
    width: 90px;
    height: 90px;
  }
  
  .cell-icon {
    font-size: 28px;
  }
  
  .cooldown-timer,
  .patrol-hint {
    font-size: 9px;
    padding: 1px 4px;
  }
  
  .patrol-count {
    font-size: 8px;
  }
}
</style>