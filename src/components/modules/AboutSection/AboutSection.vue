<script setup lang="ts">
import { onMounted, ref } from 'vue'
import OrbitSkills from './components/OrbitSkills.vue'
import { useI18n } from 'vue-i18n'

const { t, tm } = useI18n()

const observerRef = ref(null)

onMounted(() => {
  const elements = document.querySelectorAll('.bento-card, .section-header')
  
  const observer = new IntersectionObserver((entries) => {
    entries.forEach((entry) => {
      if (entry.isIntersecting) {
        entry.target.classList.add('is-visible')
      } else {
        entry.target.classList.remove('is-visible')
      }
    })
  }, { threshold: 0.15 })

  elements.forEach(el => observer.observe(el))
})
</script>

<template>
  <section id="about" class="about-section">
    <div class="about-container">
      
      <!-- Section Header -->
      <div class="section-header">
        <h2 class="title">01. <span class="highlight">{{ t('about.title') }}</span></h2>
        <div class="line-decor"></div>
      </div>

      <!-- Bento Grid Layout -->
      <div class="bento-grid">
        
        <!-- Main Bio Card -->
        <div class="bento-card bio-card">
          <div class="card-header">
            <span class="icon">/></span>
            <h3>{{ t('about.card1Title') }}</h3>
          </div>
          <div class="card-body">
            <p v-html="t('about.card1P1')"></p>
            <p v-html="t('about.card1P2')"></p>
          </div>
        </div>

        <!-- Status Card (Stats) -->
        <div class="bento-card status-card">
          <div class="card-header">
            <span class="icon">#</span>
            <h3>{{ t('about.coreMetrics') }}</h3>
          </div>
          <div class="card-body metrics-grid">
            <div v-for="stat in tm('about.statsData')" :key="stat.label" class="metric-item">
              <div class="metric-val">{{ stat.value }}</div>
              <div class="metric-label">{{ stat.label }}</div>
            </div>
          </div>
        </div>

        <!-- Skills Card (Orbit UI) -->
        <div class="bento-card skills-card">
          <div class="card-header">
            <svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="var(--color-accent-purple)" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><polygon points="12 2 22 8.5 22 15.5 12 22 2 15.5 2 8.5 12 2"></polygon><line x1="12" y1="22" x2="12" y2="15.5"></line><polyline points="22 8.5 12 15.5 2 8.5"></polyline><polyline points="2 15.5 12 8.5 22 15.5"></polyline><line x1="12" y1="2" x2="12" y2="8.5"></line></svg>
            <h3>{{ t('about.card2Title') }}</h3>
          </div>
          <div class="card-body" style="padding: 0; min-height: 400px; display: flex; position: static;">
            <OrbitSkills />
          </div>
        </div>

      </div>
    </div>
  </section>
</template>

<style scoped>
.about-section {
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 6rem 2rem;
  background-color: transparent;
  position: relative;
  z-index: 20;
}

.about-container {
  width: 100%;
  max-width: 1100px;
  display: flex;
  flex-direction: column;
  gap: 2rem;
}

/* Header */
.section-header {
  display: flex;
  align-items: center;
  gap: 1.5rem;
  margin-bottom: 2rem;
  opacity: 0;
  transform: translateY(20px);
  transition: opacity 0.8s ease, transform 0.8s ease;
}

.section-header.is-visible {
  opacity: 1;
  transform: translateY(0);
}

.title {
  font-family: var(--font-mono);
  font-size: clamp(1.8rem, 3vw, 2.5rem);
  color: var(--color-text-muted);
  font-weight: 500;
  letter-spacing: -0.02em;
  white-space: nowrap;
}

.highlight {
  color: var(--color-text-main);
  font-weight: 700;
}

.line-decor {
  flex-grow: 1;
  height: 1px;
  background: linear-gradient(90deg, var(--color-border) 0%, transparent 100%);
}

/* Bento Grid */
.bento-grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: 1.5rem;
}

@media (min-width: 768px) {
  .bento-grid {
    grid-template-columns: 1fr 1fr;
    grid-auto-rows: minmax(200px, auto);
  }
  
  .bio-card {
    grid-column: span 1;
  }
  
  .status-card {
    grid-column: span 1;
  }
  
  .skills-card {
    grid-column: 1 / -1;
  }
}

@media (min-width: 1024px) {
  .bento-grid {
    grid-template-columns: 5fr 4fr;
    grid-template-rows: auto auto;
  }

  .bio-card {
    grid-column: 1;
    grid-row: 1;
  }

  .status-card {
    grid-column: 1;
    grid-row: 2;
  }

  .skills-card {
    grid-column: 2;
    grid-row: 1 / span 2;
  }
}

/* Base Card Style */
.bento-card {
  background: rgba(15, 15, 15, 0.4);
  border: 1px solid var(--color-border);
  border-radius: 4px;
  padding: 2rem;
  /* Removed backdrop-filter for performance */
  position: relative;
  overflow: hidden;
  transition: transform 0.3s ease, border-color 0.3s ease, box-shadow 0.3s ease;
  will-change: transform, opacity;
  backface-visibility: hidden;
  
  /* Initial state for scroll reveal */
  opacity: 0;
  transform: translateY(30px) scale(0.95);
}

.bento-card.is-visible {
  opacity: 1;
  transform: translateY(0) scale(1);
  transition: opacity 0.8s cubic-bezier(0.16, 1, 0.3, 1), 
              transform 0.8s cubic-bezier(0.16, 1, 0.3, 1);
}

/* Stagger reveals */
.bio-card { transition-delay: 0.1s; }
.status-card { transition-delay: 0.2s; }
.skills-card { transition-delay: 0.3s; }

.bento-card:hover {
  border-color: rgba(255, 255, 255, 0.2);
  box-shadow: 0 10px 30px -10px rgba(0, 0, 0, 0.5);
  transform: translateY(-2px);
}

.bento-card::before {
  content: '';
  position: absolute;
  top: 0; left: 0; right: 0;
  height: 1px;
  background: linear-gradient(90deg, transparent, var(--color-accent-cyan), transparent);
  opacity: 0;
  transition: opacity 0.4s ease;
}

.bento-card:hover::before {
  opacity: 0.5;
}

/* Card Internals */
.card-header {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  margin-bottom: 1.5rem;
  font-family: var(--font-mono);
  font-size: 0.9rem;
  color: var(--color-text-muted);
  letter-spacing: 0.05em;
  position: relative;
  z-index: 10;
}

.card-header h3 {
  font-weight: 500;
}

.icon {
  color: var(--color-accent-cyan);
  font-weight: bold;
}

.card-body p {
  color: var(--color-text-muted);
  line-height: 1.7;
  font-size: 1.05rem;
  margin-bottom: 1rem;
}

.card-body p:last-child {
  margin-bottom: 0;
}

/* Metrics Grid */
.metrics-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 1.5rem;
  margin-top: 1rem;
}

.metric-item {
  display: flex;
  flex-direction: column;
  gap: 0.25rem;
}

.metric-val {
  font-family: var(--font-mono);
  font-size: 2rem;
  font-weight: 700;
  color: var(--color-accent-cyan);
  line-height: 1;
}

.metric-label {
  font-size: 0.85rem;
  color: var(--color-text-muted);
  text-transform: uppercase;
  letter-spacing: 0.05em;
  font-family: var(--font-mono);
}

:deep(.text-cyan) { color: var(--color-accent-cyan); }
:deep(.text-purple) { color: var(--color-accent-purple); }



</style>
