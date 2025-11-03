<script setup>
import { ref, onMounted } from 'vue'

const emit = defineEmits(['switch-view'])
const props = defineProps({
  activeView: {
    type: String,
    default: 'config-manager'
  }
})

// 后端接口地址
const backendBaseUrl = 'http://localhost:8000'

// 页面状态
const loading = ref(false)
const error = ref('')
const configs = ref([])
const editingKey = ref(null)
const editForm = ref({
  key: '',
  value: '',
  description: ''
})

// Toast 提示
const showToast = ref(false)
const toastMessage = ref('')
const toastType = ref('success')

function showToastNotification(message, type = 'success') {
  toastMessage.value = message
  toastType.value = type
  showToast.value = true
  setTimeout(() => {
    showToast.value = false
  }, 3000)
}

// 确认对话框
const showConfirmDialog = ref(false)
const confirmMessage = ref('')
const pendingAction = ref(null)

function showConfirmation(message, action) {
  confirmMessage.value = message
  pendingAction.value = action
  showConfirmDialog.value = true
}

function executeConfirmAction() {
  if (pendingAction.value) {
    pendingAction.value()
  }
  showConfirmDialog.value = false
  pendingAction.value = null
}

function cancelAction() {
  showConfirmDialog.value = false
  pendingAction.value = null
}

// 加载配置
async function fetchConfigs() {
  loading.value = true
  error.value = ''
  try {
    const resp = await fetch(`${backendBaseUrl}/api/config/all`)
    if (!resp.ok) throw new Error(`HTTP ${resp.status}`)
    const data = await resp.json()

    configs.value = Object.entries(data).map(([key, value]) => ({
      key,
      value: value.value ?? '',
      description: value.description ?? '',
      updated_at: value.updated_at ?? '',
      default_value: value.default_value ?? ''
    }))

    showToastNotification('成功加载配置数据', 'success')
  } catch (e) {
    error.value = `加载配置失败: ${e.message}`
    showToastNotification('加载配置失败', 'error')
  } finally {
    loading.value = false
  }
}

// 编辑相关
function startEdit(config) {
  editingKey.value = config.key
  editForm.value = {
    key: config.key,
    value: config.value,
    description: config.description
  }
}

function cancelEdit() {
  editingKey.value = null
  editForm.value = {
    key: '',
    value: '',
    description: ''
  }
}

async function saveEdit() {
  if (!editForm.value.key) return
  loading.value = true
  try {
    const payload = {
      updates: {
        [editForm.value.key]: {
          value: editForm.value.value,
          description: editForm.value.description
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
    if (!data?.success) throw new Error(data?.message || '操作失败')

    showToastNotification(`成功更新配置 "${editForm.value.key}"`, 'success')
    cancelEdit()
    await fetchConfigs()
  } catch (e) {
    error.value = `操作失败: ${e.message}`
    showToastNotification('操作失败', 'error')
  } finally {
    loading.value = false
  }
}

function deleteConfig(config) {
  showConfirmation(`确定要删除配置 "${config.key}" 吗？这将清空当前已设置的值。`, async () => {
    loading.value = true
    try {
      const payload = {
        updates: {
          [config.key]: {
            value: '',
            description: config.description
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
      if (!data?.success) throw new Error(data?.message || '删除失败')

      showToastNotification(`已删除配置 "${config.key}"`, 'success')
      await fetchConfigs()
    } catch (e) {
      error.value = `删除配置失败: ${e.message}`
      showToastNotification('删除配置失败', 'error')
    } finally {
      loading.value = false
    }
  })
}

function formatDate(dateStr) {
  if (!dateStr) return '-'
  try {
    return new Date(dateStr).toLocaleString('zh-CN')
  } catch {
    return dateStr
  }
}

function getDisplayName(key) {
  const names = {
    ingredients: '我的食材',
    serving_count: '用餐人数',
    requirements: '特殊要求',
    budget_limit: '预算限制',
    forbidden_ingredients: '禁用食材',
    blacklist: '黑名单'
  }
  return names[key] || key
}

onMounted(() => {
  fetchConfigs()
})
</script>

<template>
  <div class="config-manager">
    <div class="config-sidebar">
      <button class="link-back" @click="emit('switch-view', 'dish-manager')">
        <span class="back-icon">←</span>
        返回菜谱管理
      </button>
    </div>

    <div class="config-content">
      <div class="surface-card manager-header">
      <h2 class="manager-title">
        <span class="title-icon">⚙️</span>
        配置管理
      </h2>
      <button 
        class="btn btn-primary"
        @click="fetchConfigs"
        :disabled="loading"
      >
        <span class="btn-icon" v-if="!loading">🔄</span>
        <span class="btn-icon loading" v-else>⏳</span>
        {{ loading ? '加载中…' : '刷新数据' }}
      </button>
    </div>

    <div v-if="error" class="error-message">
      <span class="error-icon">⚠️</span>
      {{ error }}
    </div>

    <div class="surface-card table-container">
      <table class="config-table">
        <thead>
          <tr>
            <th>配置项</th>
            <th>描述</th>
            <th>当前值</th>
            <th>默认值</th>
            <th>更新时间</th>
            <th>操作</th>
          </tr>
        </thead>
        <tbody>
          <tr v-if="configs.length === 0 && !loading">
            <td colspan="6" class="empty-cell">
              <div class="empty-state">
                <span class="empty-icon">📭</span>
                <p>暂无配置数据</p>
              </div>
            </td>
          </tr>
          <tr v-if="loading">
            <td colspan="6" class="loading-cell">
              <div class="loading-state">
                <span class="loading-icon">⏳</span>
                <p>加载中…</p>
              </div>
            </td>
          </tr>
          <tr
            v-for="config in configs"
            :key="config.key"
            :class="{ 'editing-row': editingKey === config.key }"
          >
            <td class="config-key">
              <strong>{{ getDisplayName(config.key) }}</strong>
              <span class="key-badge">{{ config.key }}</span>
            </td>
            <td>
              <template v-if="editingKey === config.key">
                <input
                  v-model="editForm.description"
                  class="edit-input"
                  placeholder="请输入描述"
                />
              </template>
              <template v-else>
                {{ config.description || '-' }}
              </template>
            </td>
            <td class="config-value">
              <template v-if="editingKey === config.key">
                <textarea
                  v-model="editForm.value"
                  class="edit-textarea"
                  placeholder="请输入值"
                  rows="3"
                ></textarea>
              </template>
              <template v-else>
                <div class="value-display">{{ config.value || '-' }}</div>
              </template>
            </td>
            <td class="default-value">
              {{ config.default_value || '-' }}
            </td>
            <td class="update-time">
              {{ formatDate(config.updated_at) }}
            </td>
            <td class="actions">
              <template v-if="editingKey === config.key">
                <button class="btn btn-success btn-sm" @click="saveEdit" :disabled="loading">
                  保存
                </button>
                <button class="btn btn-secondary btn-sm" @click="cancelEdit">
                  取消
                </button>
              </template>
              <template v-else>
                <button class="btn btn-primary btn-sm" @click="startEdit(config)">
                  编辑
                </button>
                <button class="btn btn-danger btn-sm" @click="deleteConfig(config)">
                  删除
                </button>
              </template>
            </td>
          </tr>
        </tbody>
      </table>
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

    <!-- 确认弹窗 -->
    <Transition name="fade">
      <div v-if="showConfirmDialog" class="modal-overlay" @click="cancelAction">
        <div class="modal-dialog" @click.stop>
          <div class="modal-header">
            <h3 class="modal-title">确认操作</h3>
          </div>
          <div class="modal-content">
            <p class="modal-message">{{ confirmMessage }}</p>
          </div>
          <div class="modal-actions">
            <button class="btn btn-secondary" @click="cancelAction">取消</button>
            <button class="btn btn-danger" @click="executeConfirmAction">确认</button>
          </div>
        </div>
      </div>
    </Transition>
    </div>
  </div>
</template>

<style scoped>
.config-manager {
  display: flex;
  width: 100%;
  min-height: 100vh;
  box-sizing: border-box;
}

.config-sidebar {
  width: 250px;
  min-width: 250px;
  background: var(--surface-elevated, #fff);
  border-right: 1px solid var(--border-color, #e5e7eb);
  padding: 2rem 1.5rem;
  box-sizing: border-box;
}

.config-content {
  flex: 1;
  padding: 2rem var(--layout-horizontal-padding, 2rem);
  overflow-x: auto;
}

.link-back {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.65rem 1.25rem;
  border: none;
  border-radius: var(--border-radius-sm);
  background: rgba(102, 126, 234, 0.12);
  color: var(--primary-color);
  font-weight: 600;
  cursor: pointer;
  transition: var(--transition);
}

.link-back:hover {
  background: rgba(102, 126, 234, 0.2);
}

.back-icon {
  font-size: 1.1rem;
}

.manager-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 2rem;
  padding: 1.5rem var(--layout-horizontal-padding, 2rem);
  background: var(--surface-elevated);
  border-radius: var(--border-radius);
  border: 1px solid var(--border-color);
  box-shadow: var(--shadow);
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

.btn {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.65rem 1.25rem;
  border: none;
  border-radius: var(--border-radius-sm);
  cursor: pointer;
  font-weight: 600;
  transition: var(--transition);
}

.btn-primary {
  background: linear-gradient(135deg, var(--primary-color), var(--primary-dark, #5a6fd8));
  color: #fff;
}

.btn-primary:hover {
  filter: brightness(1.05);
}

.btn-success {
  background: linear-gradient(135deg, var(--success-color, #22c55e), #16a34a);
  color: #fff;
}

.btn-secondary {
  background: var(--surface-color);
  border: 1px solid var(--border-color);
  color: var(--text-primary);
}

.btn-danger {
  background: linear-gradient(135deg, var(--error-color, #ef4444), #dc2626);
  color: #fff;
}

.btn-sm {
  padding: 0.5rem 0.9rem;
  font-size: 0.9rem;
}

.btn-icon.loading {
  animation: spin 1s linear infinite;
}

@keyframes spin {
  from { transform: rotate(0deg); }
  to { transform: rotate(360deg); }
}

.error-message {
  background: rgba(239, 68, 68, 0.1);
  border: 1px solid rgba(239, 68, 68, 0.3);
  color: var(--error-color, #ef4444);
  padding: 1rem 1.5rem;
  border-radius: var(--border-radius);
  margin-bottom: 1.5rem;
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.table-container {
  border-radius: var(--border-radius);
  border: 1px solid var(--border-color);
  overflow: hidden;
  background: var(--surface-elevated);
  box-shadow: var(--shadow);
}

.config-table {
  width: 100%;
  border-collapse: collapse;
}

.config-table thead {
  background: linear-gradient(135deg, #667eea, #764ba2);
  color: #fff;
}

.config-table th,
.config-table td {
  padding: 1rem 1.25rem;
  text-align: left;
  border-bottom: 1px solid var(--border-color);
}

.config-key {
  font-weight: 600;
  color: var(--text-primary);
}

.key-badge {
  display: inline-flex;
  align-items: center;
  padding: 0.25rem 0.6rem;
  border-radius: 999px;
  font-size: 0.75rem;
  margin-top: 0.4rem;
  background: rgba(102, 126, 234, 0.15);
  color: var(--primary-color);
}

.value-display {
  white-space: pre-wrap;
  word-break: break-word;
  color: var(--text-primary);
}

.editing-row {
  background: rgba(102, 126, 234, 0.08);
}

.edit-input,
.edit-textarea {
  width: 100%;
  font: inherit;
  padding: 0.75rem;
  border-radius: var(--border-radius-sm);
  border: 1px solid var(--border-color);
  background: var(--surface-color);
  color: var(--text-primary);
}

.edit-textarea {
  resize: vertical;
}

.actions {
  display: flex;
  gap: 0.5rem;
}

.empty-state,
.loading-state {
  text-align: center;
  padding: 2rem;
  color: var(--text-secondary);
}

.empty-icon,
.loading-icon {
  display: block;
  font-size: 2rem;
  margin-bottom: 0.5rem;
}

.toast {
  position: fixed;
  top: 2rem;
  right: 2rem;
  min-width: 260px;
  padding: 1rem 1.5rem;
  border-radius: var(--border-radius);
  box-shadow: var(--shadow-hover);
  background: var(--surface-elevated);
  display: flex;
  align-items: center;
  gap: 0.75rem;
  z-index: 2000;
}

.toast-success { border-left: 4px solid var(--success-color, #22c55e); }
.toast-warning { border-left: 4px solid var(--warning-color, #f59e0b); }
.toast-error { border-left: 4px solid var(--error-color, #ef4444); }

.toast-content {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  flex: 1;
}

.toast-close {
  border: none;
  background: none;
  font-size: 1.25rem;
  cursor: pointer;
  color: var(--text-secondary);
}

.toast-close:hover {
  color: var(--text-primary);
}

.modal-overlay {
  position: fixed;
  inset: 0;
  background: rgba(0, 0, 0, 0.5);
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 2rem;
  z-index: 1500;
}

.modal-dialog {
  width: 100%;
  max-width: 420px;
  background: var(--surface-elevated);
  border-radius: var(--border-radius);
  border: 1px solid var(--border-color);
  box-shadow: var(--shadow-hover);
  overflow: hidden;
}

.modal-header,
.modal-content,
.modal-actions {
  padding: 1.5rem;
}

.modal-header {
  border-bottom: 1px solid var(--border-color);
}

.modal-title {
  margin: 0;
  font-size: 1.2rem;
  font-weight: 600;
}

.modal-message {
  margin: 0;
  color: var(--text-primary);
  line-height: 1.6;
}

.modal-actions {
  display: flex;
  gap: 0.75rem;
  justify-content: flex-end;
  border-top: 1px solid var(--border-color);
}

@keyframes fadeIn {
  from { opacity: 0; transform: translateY(-8px); }
  to { opacity: 1; transform: translateY(0); }
}

.toast,
.modal-dialog {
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
  .config-manager {
    flex-direction: column;
  }

  .config-sidebar {
    width: 100%;
    min-width: auto;
    border-right: none;
    border-bottom: 1px solid var(--border-color, #e5e7eb);
    padding: 1rem 1.5rem;
  }

  .config-content {
    padding: 1rem;
  }

  .manager-header {
    flex-direction: column;
    align-items: flex-start;
    gap: 1rem;
  }

  .actions {
    flex-direction: column;
  }

  .btn-sm {
    width: 100%;
    justify-content: center;
  }

  .toast {
    top: 1rem;
    right: 1rem;
    left: 1rem;
    min-width: auto;
  }
}
</style>
