<script setup>
import { ref, onMounted, computed } from 'vue'

const emit = defineEmits(['switch-view'])
const props = defineProps({
  activeView: {
    type: String,
    default: 'dish-manager'
  }
})

// 后端接口地址
const backendBaseUrl = 'http://localhost:8000'

// 当前活动的菜单项
const activeMenu = ref('ingredients')

// 页面状态
const loading = ref(false)
const error = ref('')

// Toast 提示
const showToast = ref(false)
const toastMessage = ref('')
const toastType = ref('success')

// 我的食材数据
const ingredients = ref([])
const newIngredient = ref('')

// 黑名单数据
const blacklist = ref([])
const newBlacklistItem = ref('')

// 菜谱数据
const recipes = ref([])

// 推荐菜谱数据
const recommendations = ref(null)
const servingCount = ref(4)
const requirements = ref('')

function showToastNotification(message, type = 'success') {
  toastMessage.value = message
  toastType.value = type
  showToast.value = true
  setTimeout(() => {
    showToast.value = false
  }, 3000)
}

// 切换菜单
function switchMenu(menu) {
  activeMenu.value = menu
  error.value = ''
  
  if (menu === 'ingredients') {
    loadIngredients()
  } else if (menu === 'blacklist') {
    loadBlacklist()
  } else if (menu === 'recipes') {
    loadRecipes()
  }
}

// 加载我的食材
async function loadIngredients() {
  loading.value = true
  error.value = ''
  try {
    const resp = await fetch(`${backendBaseUrl}/api/config/all`)
    if (!resp.ok) throw new Error(`HTTP ${resp.status}`)
    const data = await resp.json()
    
    const ingredientsValue = data.ingredients?.value || ''
    ingredients.value = ingredientsValue
      .split(',')
      .map(item => item.trim())
      .filter(item => item.length > 0)
    
    showToastNotification('成功加载食材列表', 'success')
  } catch (e) {
    error.value = `加载食材失败: ${e.message}`
    showToastNotification('加载食材失败', 'error')
  } finally {
    loading.value = false
  }
}

// 添加食材
async function addIngredient() {
  if (!newIngredient.value.trim()) {
    showToastNotification('请输入食材名称', 'warning')
    return
  }
  
  const ingredient = newIngredient.value.trim()
  if (ingredients.value.includes(ingredient)) {
    showToastNotification('该食材已存在', 'warning')
    return
  }
  
  const updatedIngredients = [...ingredients.value, ingredient]
  await updateIngredients(updatedIngredients)
  newIngredient.value = ''
}

// 删除食材
async function removeIngredient(ingredient) {
  const updatedIngredients = ingredients.value.filter(item => item !== ingredient)
  await updateIngredients(updatedIngredients)
}

// 更新食材配置
async function updateIngredients(updatedList) {
  loading.value = true
  try {
    const payload = {
      updates: {
        ingredients: {
          value: updatedList.join(','),
          description: '可用食材列表'
        }
      }
    }
    
    const resp = await fetch(`${backendBaseUrl}/api/config/all`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(payload)
    })
    
    if (!resp.ok) throw new Error(`HTTP ${resp.status}`)
    const data = await resp.json()
    
    if (data?.success) {
      ingredients.value = updatedList
      showToastNotification('食材更新成功', 'success')
    } else {
      throw new Error(data?.message || '更新失败')
    }
  } catch (e) {
    error.value = `更新食材失败: ${e.message}`
    showToastNotification('更新食材失败', 'error')
  } finally {
    loading.value = false
  }
}

// 加载黑名单
async function loadBlacklist() {
  loading.value = true
  error.value = ''
  try {
    const resp = await fetch(`${backendBaseUrl}/api/config/all`)
    if (!resp.ok) throw new Error(`HTTP ${resp.status}`)
    const data = await resp.json()
    
    const blacklistValue = data.blacklist?.value || ''
    blacklist.value = blacklistValue
      .split(',')
      .map(item => item.trim())
      .filter(item => item.length > 0)
    
    showToastNotification('成功加载黑名单', 'success')
  } catch (e) {
    error.value = `加载黑名单失败: ${e.message}`
    showToastNotification('加载黑名单失败', 'error')
  } finally {
    loading.value = false
  }
}

// 添加到黑名单
async function addToBlacklist() {
  if (!newBlacklistItem.value.trim()) {
    showToastNotification('请输入菜品名称', 'warning')
    return
  }
  
  const item = newBlacklistItem.value.trim()
  if (blacklist.value.includes(item)) {
    showToastNotification('该菜品已在黑名单中', 'warning')
    return
  }
  
  const updatedBlacklist = [...blacklist.value, item]
  await updateBlacklist(updatedBlacklist)
  newBlacklistItem.value = ''
}

// 从黑名单删除
async function removeFromBlacklist(item) {
  const updatedBlacklist = blacklist.value.filter(i => i !== item)
  await updateBlacklist(updatedBlacklist)
}

// 更新黑名单配置
async function updateBlacklist(updatedList) {
  loading.value = true
  try {
    const payload = {
      updates: {
        blacklist: {
          value: updatedList.join(','),
          description: '菜谱黑名单'
        }
      }
    }
    
    const resp = await fetch(`${backendBaseUrl}/api/config/all`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(payload)
    })
    
    if (!resp.ok) throw new Error(`HTTP ${resp.status}`)
    const data = await resp.json()
    
    if (data?.success) {
      blacklist.value = updatedList
      showToastNotification('黑名单更新成功', 'success')
    } else {
      throw new Error(data?.message || '更新失败')
    }
  } catch (e) {
    error.value = `更新黑名单失败: ${e.message}`
    showToastNotification('更新黑名单失败', 'error')
  } finally {
    loading.value = false
  }
}

// 加载菜谱列表
async function loadRecipes() {
  loading.value = true
  error.value = ''
  try {
    const resp = await fetch(`${backendBaseUrl}/api/recipes/today`)
    if (!resp.ok) throw new Error(`HTTP ${resp.status}`)
    const data = await resp.json()
    
    if (data.success && data.recipe) {
      recipes.value = [data.recipe]
      showToastNotification('成功加载菜谱', 'success')
    } else {
      recipes.value = []
      showToastNotification('暂无今日菜谱', 'info')
    }
  } catch (e) {
    error.value = `加载菜谱失败: ${e.message}`
    showToastNotification('加载菜谱失败', 'error')
    recipes.value = []
  } finally {
    loading.value = false
  }
}

// 生成智能推荐
async function generateRecommendations() {
  loading.value = true
  error.value = ''
  recommendations.value = null
  
  try {
    // 先获取当前配置
    const configResp = await fetch(`${backendBaseUrl}/api/config/all`)
    if (!configResp.ok) throw new Error(`HTTP ${configResp.status}`)
    const config = await configResp.json()
    
    const payload = {
      ingredients: config.ingredients?.value || '',
      serving_count: servingCount.value,
      requirements: requirements.value || config.requirements?.value || '',
      budget_limit: config.budget_limit?.value || '',
      forbidden_ingredients: config.forbidden_ingredients?.value || '',
      blacklist: config.blacklist?.value || ''
    }
    
    const resp = await fetch(`${backendBaseUrl}/api/recipes/generate`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(payload)
    })
    
    if (!resp.ok) throw new Error(`HTTP ${resp.status}`)
    const data = await resp.json()
    
    if (data.success && data.data) {
      recommendations.value = data.data
      showToastNotification('智能推荐生成成功', 'success')
    } else {
      throw new Error(data.error || '生成失败')
    }
  } catch (e) {
    error.value = `生成推荐失败: ${e.message}`
    showToastNotification('生成推荐失败', 'error')
  } finally {
    loading.value = false
  }
}

// 页面标题
const pageTitle = computed(() => {
  switch (activeMenu.value) {
    case 'ingredients': return '我的食材'
    case 'blacklist': return '黑名单'
    case 'recipes': return '菜谱管理'
    case 'recommend': return '智能推荐'
    default: return '菜谱管理'
  }
})

// 页面图标
const pageIcon = computed(() => {
  switch (activeMenu.value) {
    case 'ingredients': return '🥬'
    case 'blacklist': return '🚫'
    case 'recipes': return '🔍'
    case 'recommend': return '💡'
    default: return '🍽️'
  }
})

onMounted(() => {
  loadIngredients()
})
</script>

<template>
  <div class="dish-manager">
    <div class="dish-sidebar">
      <div class="sidebar-header">
        <h3 class="sidebar-title">菜谱管理</h3>
      </div>
      <nav class="sidebar-nav">
        <button 
          class="nav-item" 
          :class="{ active: activeMenu === 'ingredients' }"
          @click="switchMenu('ingredients')"
        >
          <span class="nav-icon">🥬</span>
          我的食材
        </button>
        <button 
          class="nav-item"
          :class="{ active: activeMenu === 'blacklist' }"
          @click="switchMenu('blacklist')"
        >
          <span class="nav-icon">🚫</span>
          黑名单
        </button>
        <button 
          class="nav-item"
          :class="{ active: activeMenu === 'recipes' }"
          @click="switchMenu('recipes')"
        >
          <span class="nav-icon">🔍</span>
          菜谱管理
        </button>
        <button 
          class="nav-item"
          :class="{ active: activeMenu === 'recommend' }"
          @click="switchMenu('recommend')"
        >
          <span class="nav-icon">💡</span>
          智能推荐
        </button>
      </nav>
      <div class="sidebar-footer">
        <button class="nav-item" @click="emit('switch-view', 'config-manager')">
          <span class="nav-icon">⚙️</span>
          配置管理
        </button>
      </div>
    </div>

    <div class="dish-content">
      <div class="surface-card manager-header">
        <h2 class="manager-title">
          <span class="title-icon">{{ pageIcon }}</span>
          {{ pageTitle }}
        </h2>
      </div>

      <div v-if="error" class="error-message">
        <span class="error-icon">⚠️</span>
        {{ error }}
      </div>

      <!-- 我的食材页面 -->
      <div v-if="activeMenu === 'ingredients'" class="surface-card content-section">
        <div class="add-item-form">
          <input
            v-model="newIngredient"
            type="text"
            class="add-input"
            placeholder="输入食材名称，如：鸡肉、土豆等"
            @keyup.enter="addIngredient"
          />
          <button 
            class="btn btn-primary"
            @click="addIngredient"
            :disabled="loading"
          >
            <span class="btn-icon">➕</span>
            添加食材
          </button>
        </div>

        <div v-if="loading" class="loading-state">
          <span class="loading-icon">⏳</span>
          <p>加载中…</p>
        </div>

        <div v-else-if="ingredients.length === 0" class="empty-state">
          <span class="empty-icon">📭</span>
          <p>暂无食材，请添加您的食材</p>
        </div>

        <div v-else class="items-grid">
          <div 
            v-for="ingredient in ingredients" 
            :key="ingredient"
            class="item-card"
          >
            <span class="item-name">{{ ingredient }}</span>
            <button 
              class="btn-remove"
              @click="removeIngredient(ingredient)"
              :disabled="loading"
            >
              ×
            </button>
          </div>
        </div>
      </div>

      <!-- 黑名单页面 -->
      <div v-if="activeMenu === 'blacklist'" class="surface-card content-section">
        <div class="add-item-form">
          <input
            v-model="newBlacklistItem"
            type="text"
            class="add-input"
            placeholder="输入不喜欢的菜品名称"
            @keyup.enter="addToBlacklist"
          />
          <button 
            class="btn btn-primary"
            @click="addToBlacklist"
            :disabled="loading"
          >
            <span class="btn-icon">➕</span>
            添加到黑名单
          </button>
        </div>

        <div v-if="loading" class="loading-state">
          <span class="loading-icon">⏳</span>
          <p>加载中…</p>
        </div>

        <div v-else-if="blacklist.length === 0" class="empty-state">
          <span class="empty-icon">📭</span>
          <p>黑名单为空</p>
        </div>

        <div v-else class="items-grid">
          <div 
            v-for="item in blacklist" 
            :key="item"
            class="item-card blacklist-item"
          >
            <span class="item-name">{{ item }}</span>
            <button 
              class="btn-remove"
              @click="removeFromBlacklist(item)"
              :disabled="loading"
            >
              ×
            </button>
          </div>
        </div>
      </div>

      <!-- 菜谱管理页面 -->
      <div v-if="activeMenu === 'recipes'" class="surface-card content-section">
        <div class="recipes-toolbar">
          <button 
            class="btn btn-primary"
            @click="loadRecipes"
            :disabled="loading"
          >
            <span class="btn-icon" v-if="!loading">🔄</span>
            <span class="btn-icon loading" v-else>⏳</span>
            刷新菜谱
          </button>
        </div>

        <div v-if="loading" class="loading-state">
          <span class="loading-icon">⏳</span>
          <p>加载中…</p>
        </div>

        <div v-else-if="recipes.length === 0" class="empty-state">
          <span class="empty-icon">📭</span>
          <p>暂无菜谱数据</p>
        </div>

        <div v-else class="recipes-list">
          <div v-for="recipe in recipes" :key="recipe.title" class="recipe-card">
            <h3 class="recipe-title">{{ recipe.title }}</h3>
            <div class="recipe-meta">
              <span class="meta-item">⏱️ {{ recipe.cooking_time }}</span>
              <span class="meta-item">📊 {{ recipe.difficulty }}</span>
            </div>
            <div class="recipe-section">
              <h4>食材：</h4>
              <ul class="ingredient-list">
                <li v-for="ingredient in recipe.ingredients" :key="ingredient">
                  {{ ingredient }}
                </li>
              </ul>
            </div>
            <div class="recipe-section">
              <h4>步骤：</h4>
              <ol class="steps-list">
                <li v-for="(step, index) in recipe.steps" :key="index">
                  {{ step }}
                </li>
              </ol>
            </div>
          </div>
        </div>
      </div>

      <!-- 智能推荐页面 -->
      <div v-if="activeMenu === 'recommend'" class="surface-card content-section">
        <div class="recommend-form">
          <div class="form-group">
            <label>用餐人数：</label>
            <input
              v-model.number="servingCount"
              type="number"
              min="1"
              max="20"
              class="form-input"
            />
          </div>
          <div class="form-group">
            <label>特殊要求：</label>
            <input
              v-model="requirements"
              type="text"
              class="form-input"
              placeholder="如：少油少盐、低热量等"
            />
          </div>
          <button 
            class="btn btn-primary btn-large"
            @click="generateRecommendations"
            :disabled="loading"
          >
            <span class="btn-icon" v-if="!loading">✨</span>
            <span class="btn-icon loading" v-else>⏳</span>
            生成智能推荐
          </button>
        </div>

        <div v-if="loading" class="loading-state">
          <span class="loading-icon">⏳</span>
          <p>正在生成推荐…</p>
        </div>

        <div v-else-if="recommendations" class="recommendations-result">
          <div class="summary-card">
            <h3>菜单汇总</h3>
            <p><strong>总菜谱数：</strong>{{ recommendations.menu_summary?.total_recipes || 0 }}</p>
            <p><strong>营养搭配：</strong>{{ recommendations.menu_summary?.nutrition_balance }}</p>
            <p><strong>成本汇总：</strong>{{ recommendations.menu_summary?.cost_summary }}</p>
          </div>

          <div class="recipes-grid">
            <div 
              v-for="recipe in recommendations.recipes" 
              :key="recipe.name"
              class="recommend-card"
            >
              <div class="recommend-header">
                <h3>{{ recipe.name }}</h3>
                <span class="category-badge">{{ recipe.category }}</span>
              </div>
              <p class="description">{{ recipe.description }}</p>
              <div class="recipe-meta">
                <span class="meta-item">⏱️ 准备: {{ recipe.prep_time }}分钟</span>
                <span class="meta-item">🔥 烹饪: {{ recipe.cooking_time }}分钟</span>
                <span class="meta-item">📊 难度: {{ recipe.difficulty_level }}/5</span>
              </div>
              <div class="ingredients-summary">
                <h4>主要食材：</h4>
                <div class="tags">
                  <span 
                    v-for="ing in recipe.ingredients_used.slice(0, 5)" 
                    :key="ing.name"
                    class="tag"
                  >
                    {{ ing.name }}
                  </span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- Toast -->
      <Transition name="fade">
        <div v-if="showToast" class="toast" :class="`toast-${toastType}`">
          <div class="toast-content">
            <span class="toast-icon">
              <span v-if="toastType === 'success'">✅</span>
              <span v-else-if="toastType === 'warning'">⚠️</span>
              <span v-else-if="toastType === 'error'">❌</span>
              <span v-else>ℹ️</span>
            </span>
            <span class="toast-message">{{ toastMessage }}</span>
          </div>
          <button class="toast-close" @click="showToast = false">×</button>
        </div>
      </Transition>
    </div>
  </div>
</template>

<style scoped>
.dish-manager {
  display: flex;
  width: 100%;
  min-height: 100vh;
  box-sizing: border-box;
  background: var(--background-color, #f5f7fa);
}

.dish-sidebar {
  width: 250px;
  min-width: 250px;
  background: linear-gradient(180deg, #6a7ff5 0%, #8b5cf6 100%);
  padding: 0;
  box-sizing: border-box;
  display: flex;
  flex-direction: column;
}

.sidebar-header {
  padding: 2rem 1.5rem 1rem;
  border-bottom: 1px solid rgba(255, 255, 255, 0.2);
}

.sidebar-title {
  margin: 0;
  color: white;
  font-size: 1.5rem;
  font-weight: 700;
}

.sidebar-nav {
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 0.25rem;
  padding: 1.5rem 1rem;
}

.sidebar-footer {
  padding: 1rem;
  border-top: 1px solid rgba(255, 255, 255, 0.2);
}

.nav-item {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  padding: 0.9rem 1.25rem;
  border: none;
  border-radius: 10px;
  background: transparent;
  color: rgba(255, 255, 255, 0.8);
  font-weight: 600;
  font-size: 0.95rem;
  cursor: pointer;
  transition: all 0.3s ease;
  text-align: left;
}

.nav-item:hover {
  background: rgba(255, 255, 255, 0.15);
  color: white;
}

.nav-item.active {
  background: rgba(255, 255, 255, 0.25);
  color: white;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
}

.nav-icon {
  font-size: 1.35rem;
}

.dish-content {
  flex: 1;
  padding: 2rem;
  overflow-x: auto;
}

.manager-header {
  margin-bottom: 2rem;
  padding: 1.5rem 2rem;
}

.manager-title {
  font-size: 2rem;
  font-weight: 700;
  margin: 0;
  display: flex;
  align-items: center;
  gap: 0.75rem;
  color: var(--text-primary);
}

.title-icon {
  font-size: 2rem;
}

.content-section {
  padding: 2rem;
}

.add-item-form {
  display: flex;
  gap: 1rem;
  margin-bottom: 2rem;
}

.add-input {
  flex: 1;
  padding: 0.85rem 1.25rem;
  border: 2px solid var(--border-color, #e5e7eb);
  border-radius: 10px;
  font-size: 1rem;
  transition: all 0.3s ease;
}

.add-input:focus {
  outline: none;
  border-color: #667eea;
  box-shadow: 0 0 0 3px rgba(102, 126, 234, 0.1);
}

.btn {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.85rem 1.5rem;
  border: none;
  border-radius: 10px;
  cursor: pointer;
  font-weight: 600;
  font-size: 0.95rem;
  transition: all 0.3s ease;
  white-space: nowrap;
}

.btn-primary {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  box-shadow: 0 4px 12px rgba(102, 126, 234, 0.3);
}

.btn-primary:hover:not(:disabled) {
  transform: translateY(-2px);
  box-shadow: 0 6px 20px rgba(102, 126, 234, 0.4);
}

.btn-primary:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}

.btn-large {
  padding: 1rem 2rem;
  font-size: 1.1rem;
}

.btn-icon {
  font-size: 1.1em;
}

.btn-icon.loading {
  animation: spin 1s linear infinite;
}

@keyframes spin {
  from { transform: rotate(0deg); }
  to { transform: rotate(360deg); }
}

.items-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(180px, 1fr));
  gap: 1rem;
}

.item-card {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 1rem 1.25rem;
  background: white;
  border: 2px solid var(--border-color, #e5e7eb);
  border-radius: 10px;
  transition: all 0.3s ease;
}

.item-card:hover {
  border-color: #667eea;
  box-shadow: 0 4px 12px rgba(102, 126, 234, 0.15);
  transform: translateY(-2px);
}

.blacklist-item {
  border-color: #fca5a5;
}

.blacklist-item:hover {
  border-color: #ef4444;
  box-shadow: 0 4px 12px rgba(239, 68, 68, 0.15);
}

.item-name {
  font-weight: 600;
  color: var(--text-primary);
}

.btn-remove {
  width: 28px;
  height: 28px;
  display: flex;
  align-items: center;
  justify-content: center;
  border: none;
  background: rgba(239, 68, 68, 0.1);
  color: #ef4444;
  border-radius: 50%;
  font-size: 1.5rem;
  line-height: 1;
  cursor: pointer;
  transition: all 0.3s ease;
}

.btn-remove:hover:not(:disabled) {
  background: #ef4444;
  color: white;
  transform: scale(1.1);
}

.btn-remove:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.error-message {
  background: rgba(239, 68, 68, 0.1);
  border: 1px solid rgba(239, 68, 68, 0.3);
  color: #ef4444;
  padding: 1rem 1.5rem;
  border-radius: 10px;
  margin-bottom: 1.5rem;
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.empty-state,
.loading-state {
  text-align: center;
  padding: 3rem 2rem;
  color: var(--text-secondary);
}

.empty-icon,
.loading-icon {
  display: block;
  font-size: 3rem;
  margin-bottom: 1rem;
}

.loading-icon {
  animation: spin 1s linear infinite;
}

.recipes-toolbar {
  margin-bottom: 2rem;
}

.recipes-list {
  display: flex;
  flex-direction: column;
  gap: 2rem;
}

.recipe-card {
  background: white;
  border: 1px solid var(--border-color);
  border-radius: 12px;
  padding: 2rem;
}

.recipe-title {
  font-size: 1.5rem;
  font-weight: 700;
  margin: 0 0 1rem 0;
  color: var(--text-primary);
}

.recipe-meta {
  display: flex;
  gap: 1.5rem;
  margin-bottom: 1.5rem;
}

.meta-item {
  font-size: 0.9rem;
  color: var(--text-secondary);
}

.recipe-section {
  margin-bottom: 1.5rem;
}

.recipe-section h4 {
  font-size: 1.1rem;
  font-weight: 600;
  margin: 0 0 0.75rem 0;
  color: var(--text-primary);
}

.ingredient-list,
.steps-list {
  margin: 0;
  padding-left: 1.5rem;
}

.ingredient-list li,
.steps-list li {
  margin-bottom: 0.5rem;
  color: var(--text-secondary);
  line-height: 1.6;
}

.recommend-form {
  margin-bottom: 2rem;
}

.form-group {
  margin-bottom: 1.5rem;
}

.form-group label {
  display: block;
  font-weight: 600;
  margin-bottom: 0.5rem;
  color: var(--text-primary);
}

.form-input {
  width: 100%;
  padding: 0.85rem 1.25rem;
  border: 2px solid var(--border-color, #e5e7eb);
  border-radius: 10px;
  font-size: 1rem;
  transition: all 0.3s ease;
}

.form-input:focus {
  outline: none;
  border-color: #667eea;
  box-shadow: 0 0 0 3px rgba(102, 126, 234, 0.1);
}

.recommendations-result {
  margin-top: 2rem;
}

.summary-card {
  background: linear-gradient(135deg, rgba(102, 126, 234, 0.1), rgba(118, 75, 162, 0.1));
  border: 2px solid rgba(102, 126, 234, 0.2);
  border-radius: 12px;
  padding: 2rem;
  margin-bottom: 2rem;
}

.summary-card h3 {
  font-size: 1.3rem;
  font-weight: 700;
  margin: 0 0 1rem 0;
  color: var(--text-primary);
}

.summary-card p {
  margin: 0.5rem 0;
  line-height: 1.6;
  color: var(--text-secondary);
}

.recipes-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(350px, 1fr));
  gap: 1.5rem;
}

.recommend-card {
  background: white;
  border: 1px solid var(--border-color);
  border-radius: 12px;
  padding: 1.5rem;
  transition: all 0.3s ease;
}

.recommend-card:hover {
  box-shadow: 0 8px 24px rgba(102, 126, 234, 0.15);
  transform: translateY(-4px);
}

.recommend-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  margin-bottom: 1rem;
}

.recommend-header h3 {
  font-size: 1.25rem;
  font-weight: 700;
  margin: 0;
  color: var(--text-primary);
  flex: 1;
}

.category-badge {
  display: inline-block;
  padding: 0.4rem 0.9rem;
  border-radius: 999px;
  font-size: 0.8rem;
  font-weight: 600;
  background: linear-gradient(135deg, rgba(102, 126, 234, 0.15), rgba(118, 75, 162, 0.15));
  color: #667eea;
  white-space: nowrap;
}

.description {
  color: var(--text-secondary);
  line-height: 1.6;
  margin-bottom: 1rem;
}

.ingredients-summary {
  margin-top: 1.5rem;
  padding-top: 1.5rem;
  border-top: 1px solid var(--border-color);
}

.ingredients-summary h4 {
  font-size: 0.95rem;
  font-weight: 600;
  margin: 0 0 0.75rem 0;
  color: var(--text-primary);
}

.tags {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
}

.tag {
  display: inline-block;
  padding: 0.4rem 0.8rem;
  background: rgba(102, 126, 234, 0.1);
  color: #667eea;
  border-radius: 6px;
  font-size: 0.85rem;
  font-weight: 500;
}

.toast {
  position: fixed;
  top: 2rem;
  right: 2rem;
  min-width: 260px;
  padding: 1rem 1.5rem;
  border-radius: 10px;
  box-shadow: 0 8px 24px rgba(0, 0, 0, 0.15);
  background: white;
  display: flex;
  align-items: center;
  gap: 0.75rem;
  z-index: 2000;
}

.toast-success {
  border-left: 4px solid #22c55e;
}

.toast-warning {
  border-left: 4px solid #f59e0b;
}

.toast-error {
  border-left: 4px solid #ef4444;
}

.toast-content {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  flex: 1;
}

.toast-icon {
  font-size: 1.25rem;
}

.toast-message {
  font-weight: 500;
  color: var(--text-primary);
}

.toast-close {
  border: none;
  background: none;
  font-size: 1.5rem;
  cursor: pointer;
  color: var(--text-secondary);
  transition: color 0.3s ease;
}

.toast-close:hover {
  color: var(--text-primary);
}

@keyframes fadeIn {
  from {
    opacity: 0;
    transform: translateY(-8px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.toast {
  animation: fadeIn 0.2s ease-out;
}

.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.2s ease;
}

.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}

@media (max-width: 768px) {
  .dish-manager {
    flex-direction: column;
  }

  .dish-sidebar {
    width: 100%;
    min-width: auto;
    border-right: none;
    border-bottom: 1px solid rgba(255, 255, 255, 0.2);
  }

  .sidebar-nav {
    flex-direction: row;
    overflow-x: auto;
  }

  .dish-content {
    padding: 1rem;
  }

  .add-item-form {
    flex-direction: column;
  }

  .items-grid {
    grid-template-columns: 1fr;
  }

  .recipes-grid {
    grid-template-columns: 1fr;
  }

  .toast {
    top: 1rem;
    right: 1rem;
    left: 1rem;
    min-width: auto;
  }
}
</style>
