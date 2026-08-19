<script setup lang="ts">
import { ref, computed } from 'vue'

import { useI18n } from 'vue-i18n'

const { t, tm } = useI18n()

const selectedTechId = ref(null)
const selectedTech = computed(() => {
  if (!selectedTechId.value) return null
  for (const ring of rings.value) {
    const found = ring.nodes.find(n => n.id === selectedTechId.value)
    if (found) return found
  }
  return null
})
const isActive = computed(() => selectedTechId.value !== null)

// Use Devicons CDN for official tech logos
const rings = computed(() => tm('about.skillsData'))

const closeDetails = () => { selectedTechId.value = null }
const openDetails = (node) => {
  if (selectedTechId.value === node.id) {
    selectedTechId.value = null
  } else {
    selectedTechId.value = node.id
  }
}

const getStatusColor = (status) => {
  if (status === 'MASTERED' || status === 'DIKUASAI') return '#00fff0'
  if (status === 'PROFICIENT' || status === 'MAHIR') return '#a78bfa'
  if (status === 'EXPLORING' || status === 'MENJELAJAH') return '#fbbf24'
  return '#6b7280'
}
</script>

<template>
  <div class="orbit-container">
    
    <!-- Orbit Center, docked to right -->
    <div class="orbit-center" :class="{ 'is-active': isActive }">
      
      <!-- Center Core -->
      <div class="center-core" :class="{ 'is-active': isActive }">
        <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="m18 16 4-4-4-4"></path><path d="m6 8-4 4 4 4"></path><path d="m14.5 4-5 16"></path></svg>
      </div>

      <!-- Rings -->
      <div 
        v-for="ring in rings" 
        :key="ring.name"
        class="ring"
        :class="{ 'is-paused': isActive }"
        :style="{ 
          width: `${ring.size}px`, 
          height: `${ring.size}px`,
          animationDuration: ring.duration,
          animationDirection: ring.direction,
          borderStyle: ring.name === 'middle' ? 'solid' : 'dashed',
          borderColor: ring.color,
          zIndex: ring.zIndex,
          pointerEvents: 'none'
        }"
      >
        <div 
          v-for="(node, nIdx) in ring.nodes" 
          :key="node.id"
          class="orbit-position"
          :style="{
            transform: `rotate(${(360 / ring.nodes.length) * nIdx}deg) translateX(${ring.size / 2}px)`
          }"
        >
          <div 
            class="orbit-item"
            :style="{ transform: `rotate(-${(360 / ring.nodes.length) * nIdx}deg)` }"
          >
            <div 
              class="item-content"
              :class="{
                'is-selected': selectedTech?.id === node.id,
                'is-dimmed': isActive && selectedTech?.id !== node.id
              }"
              :style="{
                animationDuration: ring.duration,
                animationDirection: ring.direction === 'reverse' ? 'normal' : 'reverse',
                pointerEvents: 'auto'
              }"
              @click="openDetails(node)"
            >
              <img :src="node.icon" :alt="node.label" class="tech-icon" draggable="false" />
            </div>
          </div>
        </div>
      </div>
      
    </div>

    <!-- Tech Details Card -->
    <transition name="slide-card">
      <div v-if="selectedTech" class="tech-details-card">
        
        <div class="td-header">
          <div class="td-status-badge" :style="{ borderColor: getStatusColor(selectedTech.status), color: getStatusColor(selectedTech.status) }">
            <span class="status-dot" :style="{ background: getStatusColor(selectedTech.status), boxShadow: `0 0 6px ${getStatusColor(selectedTech.status)}` }"></span>
            {{ selectedTech.status }}
          </div>
          <button class="close-btn" @click="closeDetails" aria-label="Close">×</button>
        </div>
        
        <div class="td-title-row">
          <img :src="selectedTech.icon" :alt="selectedTech.label" class="td-icon" />
          <div>
            <h3 class="td-title">{{ selectedTech.label }}</h3>
            <div class="td-date">{{ selectedTech.date }}</div>
          </div>
        </div>

        <p class="td-desc">{{ selectedTech.desc }}</p>
        
        <div class="td-section">
          <div class="td-section-title">
            <svg xmlns="http://www.w3.org/2000/svg" width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><polygon points="13 2 3 14 12 14 11 22 21 10 12 10 13 2"></polygon></svg>
            {{ t('about.profTitle') }}
            <span class="td-level-val">{{ selectedTech.level }}%</span>
          </div>
          <div class="progress-bar-bg">
            <div class="progress-bar-fill" :style="{ width: `${selectedTech.level}%`, background: `linear-gradient(90deg, ${getStatusColor(selectedTech.status)}, #a78bfa)` }"></div>
          </div>
        </div>

        <div class="td-section">
          <div class="td-section-title">
            <svg xmlns="http://www.w3.org/2000/svg" width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M10 13a5 5 0 0 0 7.54.54l3-3a5 5 0 0 0-7.07-7.07l-1.72 1.71"></path><path d="M14 11a5 5 0 0 0-7.54-.54l-3 3a5 5 0 0 0 7.07 7.07l1.71-1.71"></path></svg>
            {{ t('about.connNodes') }}
          </div>
          <div class="connected-nodes">
            <span v-for="conn in selectedTech.connections" :key="conn" class="conn-badge">
              {{ conn }} →
            </span>
          </div>
        </div>

      </div>
    </transition>

  </div>
</template>

<style scoped>
.orbit-container {
  position: absolute;
  top: 0; left: 0;
  width: 100%;
  height: 100%;
  overflow: hidden;
  border-radius: 4px;
  background: radial-gradient(circle at right center, rgba(0, 255, 240, 0.04) 0%, transparent 70%);
}

/* ── Orbit Center ── */
.orbit-center {
  position: absolute;
  right: 0;
  top: 50%;
  transform: translateY(-50%) translateX(50%);
  width: 0;
  height: 0;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: transform 0.7s cubic-bezier(0.16, 1, 0.3, 1);
}

/* When active: shrink orbit towards right edge */
.orbit-center.is-active {
  transform: translateY(-50%) translateX(50%) scale(0.6);
}

.center-core {
  position: absolute;
  width: 60px; height: 60px;
  background: var(--color-bg-main);
  border: 1px solid rgba(255, 255, 255, 0.2);
  border-radius: 50%;
  z-index: 10;
  display: flex;
  align-items: center;
  justify-content: center;
  color: var(--color-accent-cyan);
  box-shadow: 0 0 20px rgba(0, 255, 240, 0.2);
  transition: box-shadow 0.4s ease;
}

.center-core.is-active {
  box-shadow: 0 0 30px rgba(0, 255, 240, 0.5);
}

/* ── Rings ── */
.ring {
  position: absolute;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  animation: spin linear infinite;
  border-width: 1px;
  transition: transform 0.7s cubic-bezier(0.16, 1, 0.3, 1);
}

.ring.is-paused {
  animation-play-state: paused;
}

.orbit-position {
  position: absolute;
}

.orbit-item {
  position: relative;
  display: flex;
  align-items: center;
  justify-content: center;
}

/* ── Orbit Node ── */
.item-content {
  width: 44px; height: 44px;
  background: rgba(10, 10, 10, 0.9);
  border: 1px solid rgba(255, 255, 255, 0.12);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  animation: spin-reverse linear infinite;
  backdrop-filter: blur(4px);
  box-shadow: 0 4px 10px rgba(0,0,0,0.5);
  transition: transform 0.4s cubic-bezier(0.16, 1, 0.3, 1), 
              border-color 0.3s ease, 
              box-shadow 0.3s ease,
              opacity 0.4s ease;
  z-index: 5;
}

.item-content:hover {
  border-color: rgba(255, 255, 255, 0.4);
  transform: scale(1.15);
  z-index: 20;
}

/* Selected node: pinned and highlighted */
.item-content.is-selected {
  transform: scale(1.5) !important;
  border-color: var(--color-accent-cyan) !important;
  box-shadow: 0 0 20px rgba(0, 255, 240, 0.6), 0 0 40px rgba(0, 255, 240, 0.2) !important;
  z-index: 50 !important;
  background: rgba(0, 255, 240, 0.08) !important;
  animation-play-state: paused !important;
}

/* Dimmed nodes when another is selected */
.item-content.is-dimmed {
  opacity: 0.25;
  filter: grayscale(0.7);
}

.tech-icon {
  width: 22px; height: 22px;
  object-fit: contain;
  pointer-events: none;
  user-select: none;
}

@keyframes spin {
  from { transform: rotate(0deg); }
  to { transform: rotate(360deg); }
}

@keyframes spin-reverse {
  from { transform: rotate(360deg); }
  to { transform: rotate(0deg); }
}

/* ── Popup Card ── */
.tech-details-card {
  position: absolute;
  left: 1.5rem;
  top: 50%;
  transform: translateY(-50%);
  width: 270px;
  background: rgba(10, 10, 10, 0.9);
  backdrop-filter: blur(16px);
  border: 1px solid rgba(255, 255, 255, 0.08);
  border-radius: 10px;
  padding: 1.4rem;
  font-family: var(--font-mono);
  box-shadow: 0 25px 50px rgba(0, 0, 0, 0.8);
  z-index: 100;
}

.td-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1rem;
}

.td-status-badge {
  display: inline-flex;
  align-items: center;
  gap: 0.4rem;
  padding: 0.25rem 0.7rem;
  border: 1px solid;
  border-radius: 20px;
  font-size: 0.65rem;
  font-weight: 700;
  letter-spacing: 0.08em;
}

.status-dot {
  width: 6px; height: 6px;
  border-radius: 50%;
}

.td-date {
  font-size: 0.65rem;
  color: var(--color-text-muted);
  margin-top: 0.15rem;
}

.td-title-row {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  margin-bottom: 0.75rem;
}

.td-icon {
  width: 32px; height: 32px;
  object-fit: contain;
  flex-shrink: 0;
}

.td-title {
  font-size: 1.2rem;
  color: var(--color-text-main);
  font-weight: 600;
}

.td-desc {
  font-size: 0.78rem;
  color: var(--color-text-muted);
  line-height: 1.6;
  margin-bottom: 1.2rem;
  padding-bottom: 1rem;
  border-bottom: 1px solid rgba(255,255,255,0.05);
  font-family: var(--font-mono);
}

.td-section {
  margin-bottom: 1rem;
}

.td-section:last-of-type { margin-bottom: 0; }

.td-section-title {
  display: flex;
  align-items: center;
  gap: 0.4rem;
  font-size: 0.68rem;
  color: var(--color-text-muted);
  margin-bottom: 0.6rem;
  letter-spacing: 0.08em;
  font-weight: 600;
}

.td-level-val {
  margin-left: auto;
  color: var(--color-text-main);
}

.progress-bar-bg {
  width: 100%;
  height: 3px;
  background: rgba(255, 255, 255, 0.08);
  border-radius: 2px;
  overflow: hidden;
}

.progress-bar-fill {
  height: 100%;
  border-radius: 2px;
  transition: width 0.6s cubic-bezier(0.16, 1, 0.3, 1);
}

.connected-nodes {
  display: flex;
  flex-wrap: wrap;
  gap: 0.4rem;
}

.conn-badge {
  padding: 0.25rem 0.55rem;
  background: rgba(255, 255, 255, 0.03);
  border: 1px solid rgba(255, 255, 255, 0.08);
  border-radius: 2px;
  font-size: 0.68rem;
  color: var(--color-text-muted);
  transition: all 0.2s ease;
  cursor: default;
}

.conn-badge:hover {
  border-color: rgba(255,255,255,0.2);
  color: var(--color-text-main);
}

.close-btn {
  background: rgba(255,255,255,0.05);
  border: 1px solid rgba(255,255,255,0.1);
  color: var(--color-text-muted);
  cursor: pointer;
  width: 22px; height: 22px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1.1rem;
  border-radius: 50%;
  transition: all 0.2s ease;
  line-height: 1;
  flex-shrink: 0;
}

.close-btn:hover {
  background: rgba(255,255,255,0.1);
  color: var(--color-text-main);
}

/* ── Transition ── */
.slide-card-enter-active,
.slide-card-leave-active {
  transition: opacity 0.4s ease, transform 0.5s cubic-bezier(0.16, 1, 0.3, 1);
}

.slide-card-enter-from {
  opacity: 0;
  transform: translateY(-50%) translateX(-20px);
}

.slide-card-leave-to {
  opacity: 0;
  transform: translateY(-50%) translateX(-20px);
}
</style>
