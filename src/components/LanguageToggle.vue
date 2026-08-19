<script setup lang="ts">
import { useI18n } from 'vue-i18n'

const { locale } = useI18n()

const toggleLanguage = () => {
  locale.value = locale.value === 'en' ? 'id' : 'en'
}
</script>

<template>
  <button 
    class="lang-toggle" 
    @click="toggleLanguage"
    :aria-label="locale === 'en' ? 'Switch to Indonesian' : 'Switch to English'"
  >
    <span :class="{ active: locale === 'en' }">EN</span>
    <span class="divider">/</span>
    <span :class="{ active: locale === 'id' }">ID</span>
  </button>
</template>

<style scoped>
.lang-toggle {
  position: fixed;
  top: 2rem;
  right: 2rem;
  z-index: 1000;
  background: rgba(10, 10, 10, 0.6);
  backdrop-filter: blur(8px);
  -webkit-backdrop-filter: blur(8px);
  border: 1px solid rgba(255, 255, 255, 0.1);
  padding: 0.5rem 1rem;
  border-radius: 100px;
  font-family: var(--font-mono);
  font-size: 0.85rem;
  font-weight: 600;
  color: var(--color-text-muted);
  cursor: pointer;
  display: flex;
  align-items: center;
  gap: 0.5rem;
  transition: all 0.3s ease;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.3);
}

.lang-toggle:hover {
  border-color: rgba(255, 255, 255, 0.2);
  transform: translateY(-2px);
  box-shadow: 0 6px 24px rgba(0, 0, 0, 0.4);
}

.lang-toggle:active {
  transform: translateY(0);
}

.divider {
  opacity: 0.3;
  font-weight: 400;
}

span {
  transition: color 0.3s ease;
}

span.active {
  color: var(--color-text-main);
  text-shadow: 0 0 8px rgba(255, 255, 255, 0.3);
}

@media (max-width: 768px) {
  .lang-toggle {
    top: 1rem;
    right: 1rem;
    padding: 0.4rem 0.8rem;
    font-size: 0.75rem;
  }
}
</style>
