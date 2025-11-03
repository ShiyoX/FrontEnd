<script setup>
import { ref } from 'vue'
import DishManager from './components/DishManager.vue'
import ConfigManager from './components/ConfigManager.vue'

const currentView = ref('dish-manager')

function switchView(view) {
  currentView.value = view
}
</script>

<template>
  <div class="app-container">
    <main class="app-main">
      <DishManager 
        v-if="currentView === 'dish-manager'" 
        @switch-view="switchView"
        :active-view="currentView"
      />
      <ConfigManager 
        v-if="currentView === 'config-manager'" 
        @switch-view="switchView"
        :active-view="currentView"
      />
    </main>
  </div>
</template>

<style scoped>
.app-container {
  display: flex;
  flex-direction: column;
  min-height: 100vh;
  background: var(--background-color);
  --layout-max-width: 1200px;
  --layout-horizontal-padding: 2rem;
  --card-background: rgba(255, 255, 255, 0.95);
  --card-border-color: rgba(102, 126, 234, 0.15);
  --card-border-radius: 22px;
  --card-shadow: 0 20px 45px rgba(102, 126, 234, 0.16);
  --card-shadow-hover: 0 28px 60px rgba(102, 126, 234, 0.18);
}

:global(.surface-card) {
  background: var(--card-background);
  border: 1px solid var(--card-border-color);
  border-radius: var(--card-border-radius);
  box-shadow: var(--card-shadow);
  backdrop-filter: blur(18px);
  transition: var(--transition);
}

:global(.surface-card:hover) {
  box-shadow: var(--card-shadow-hover);
}

.app-main {
  flex: 1;
  overflow-y: auto;
}
</style>
