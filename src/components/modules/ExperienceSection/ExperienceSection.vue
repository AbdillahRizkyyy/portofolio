<script setup lang="ts">
import { onMounted } from 'vue'
import { computed } from 'vue'
import { useI18n } from 'vue-i18n'

const { t, tm } = useI18n()

const experiences = computed(() => tm('experience.experienceData'))

onMounted(() => {
  const observer = new IntersectionObserver((entries) => {
    entries.forEach(e => {
      if (e.isIntersecting) {
        e.target.classList.add('is-visible')
      } else {
        e.target.classList.remove('is-visible')
      }
    })
  }, { threshold: 0.15 })

  document.querySelectorAll('.timeline-item, .section-header-ex').forEach(el => observer.observe(el))
})
</script>

<template>
  <section id="experience" class="experience-section">
    <div class="experience-container">
      
      <!-- Header -->
      <div class="section-header-ex">
        <h2 class="title">03. <span class="highlight">{{ t('experience.title') }}</span></h2>
        <div class="line-decor"></div>
      </div>

      <!-- Timeline Legend -->
      <div class="timeline-legend">
        <div class="legend-item"><span class="pip work"></span> {{ t('experience.workTab') }}</div>
        <div class="legend-item"><span class="pip edu"></span> {{ t('experience.eduTab') }}</div>
      </div>

      <!-- Timeline -->
      <div class="timeline">
        <div class="timeline-line"></div>
        
        <div 
          v-for="exp in experiences" 
          :key="exp.id"
          class="timeline-item"
          :class="exp.type === 'work' ? 'left' : 'right'"
        >
          <!-- Node on the line -->
          <div class="timeline-node" :class="exp.type">
            <span class="node-icon">
              <!-- Work SVG Icon -->
              <svg v-if="exp.type === 'work'" xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="2" y="7" width="20" height="14" rx="2" ry="2"></rect><path d="M16 21V5a2 2 0 0 0-2-2h-4a2 2 0 0 0-2 2v16"></path></svg>
              <!-- Education SVG Icon -->
              <svg v-else xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M22 10v6M2 10l10-5 10 5-10 5z"></path><path d="M6 12v5c3 3 9 3 12 0v-5"></path></svg>
            </span>
          </div>

          <!-- Content Card -->
          <div class="timeline-content">
            <div class="content-header">
              <span class="date">{{ exp.date.replace('Present', t('experience.present')) }}</span>
              <h3 class="role">{{ exp.role }}</h3>
              <h4 class="company">{{ exp.company }}</h4>
            </div>
            
            <p class="desc">{{ exp.description }}</p>
            
            <div class="tech-stack">
              <span v-for="tag in exp.tech" :key="tag" class="tech-badge">{{ tag }}</span>
            </div>
          </div>
        </div>

      </div>
    </div>
  </section>
</template>

<style scoped>
.experience-section {
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 6rem 2rem;
  position: relative;
  z-index: 20;
}

.experience-container {
  width: 100%;
  max-width: 1100px;
  position: relative;
}

/* ── Header ── */
.section-header-ex {
  margin-bottom: 2rem;
  display: flex;
  align-items: center;
  gap: 1.5rem;
  opacity: 0;
  transform: translateY(20px);
  transition: opacity 0.8s ease, transform 0.8s ease;
}

.section-header-ex.is-visible {
  opacity: 1;
  transform: translateY(0);
}

.title {
  font-family: var(--font-mono);
  font-size: clamp(1.5rem, 3vw, 2.2rem);
  font-weight: 500;
  color: var(--color-text-muted);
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

/* ── Legend ── */
.timeline-legend {
  display: flex;
  justify-content: center;
  gap: 2rem;
  margin-bottom: 4rem;
  font-family: var(--font-mono);
  font-size: 0.8rem;
  color: var(--color-text-muted);
}

.legend-item {
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.pip {
  width: 8px;
  height: 8px;
  border-radius: 50%;
}
.pip.work { background: #00fff0; }
.pip.edu { background: #f472b6; }

/* ── Timeline Container ── */
.timeline {
  position: relative;
  width: 100%;
  padding: 2rem 0;
}

/* The vertical line */
.timeline-line {
  position: absolute;
  left: 50%;
  top: 0;
  bottom: 0;
  width: 1px;
  background: linear-gradient(to bottom, transparent, rgba(255, 255, 255, 0.1) 5%, rgba(255, 255, 255, 0.1) 95%, transparent);
  transform: translateX(-50%);
  z-index: 1;
}

/* ── Timeline Items ── */
.timeline-item {
  position: relative;
  width: 100%;
  margin-bottom: 4rem;
  display: flex;
  justify-content: space-between;
  align-items: center;
  opacity: 0;
  transition: opacity 0.8s cubic-bezier(0.16, 1, 0.3, 1);
}

.timeline-item:last-child {
  margin-bottom: 0;
}

.timeline-item.is-visible {
  opacity: 1;
}

/* Work goes Left, Education goes Right */
.timeline-item.left {
  flex-direction: row-reverse;
}

/* ── Timeline Node ── */
.timeline-node {
  position: absolute;
  left: 50%;
  top: 50%;
  transform: translate(-50%, -50%) scale(0);
  width: 38px;
  height: 38px;
  background: var(--color-bg-main);
  border: 1px solid var(--color-border);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 2;
  transition: all 0.3s ease;
}

/* Colors based on type */
.timeline-node.work { border-color: rgba(0, 255, 240, 0.3); color: rgba(0, 255, 240, 0.6); }
.timeline-node.education { border-color: rgba(244, 114, 182, 0.3); color: rgba(244, 114, 182, 0.6); }

.node-icon {
  display: flex;
  align-items: center;
  justify-content: center;
  transition: transform 0.3s ease, color 0.3s ease;
}

.timeline-item:hover .timeline-node.work { border-color: #00fff0; color: #00fff0; }
.timeline-item:hover .timeline-node.education { border-color: #f472b6; color: #f472b6; }

.timeline-item:hover .node-icon {
  transform: scale(1.1);
}

/* ── Content Card ── */
.timeline-content {
  width: 45%;
  background: rgba(15, 15, 15, 0.4);
  border: 1px solid rgba(255, 255, 255, 0.05);
  border-radius: 8px;
  padding: 2rem;
  position: relative;
  transition: transform 0.8s cubic-bezier(0.16, 1, 0.3, 1), border-color 0.3s ease;
}

.timeline-item.left .timeline-content {
  transform: translateX(-40px);
}
.timeline-item.right .timeline-content {
  transform: translateX(40px);
}

.timeline-item.is-visible .timeline-node {
  transform: translate(-50%, -50%) scale(1);
  transition: transform 0.6s cubic-bezier(0.34, 1.56, 0.64, 1) 0.3s; /* Delay for node pop */
}

.timeline-item.is-visible .timeline-content {
  transform: translateX(0);
}

.timeline-item:hover .timeline-content {
  transform: translateY(-4px) !important;
}
.timeline-item.left:hover .timeline-content { border-color: rgba(0, 255, 240, 0.4); }
.timeline-item.right:hover .timeline-content { border-color: rgba(244, 114, 182, 0.4); }

/* Arrow connecting card to line */
.timeline-content::before {
  content: '';
  position: absolute;
  top: 50%;
  width: 0;
  height: 0;
  border-style: solid;
  transform: translateY(-50%);
  transition: border-color 0.3s ease;
}

.timeline-item.left .timeline-content::before {
  left: -8px;
  border-width: 8px 8px 8px 0;
  border-color: transparent rgba(255, 255, 255, 0.05) transparent transparent;
}
.timeline-item.left:hover .timeline-content::before { border-right-color: rgba(0, 255, 240, 0.4); }

.timeline-item.right .timeline-content::before {
  right: -8px;
  border-width: 8px 0 8px 8px;
  border-color: transparent transparent transparent rgba(255, 255, 255, 0.05);
}
.timeline-item.right:hover .timeline-content::before { border-left-color: rgba(244, 114, 182, 0.4); }

/* Content details */
.content-header {
  margin-bottom: 1.5rem;
}

.date {
  font-family: var(--font-mono);
  font-size: 0.75rem;
  color: var(--color-text-muted);
  display: inline-block;
  margin-bottom: 0.75rem;
  padding: 0.2rem 0.6rem;
  background: rgba(255, 255, 255, 0.03);
  border-radius: 4px;
}

.role {
  font-size: 1.3rem;
  font-weight: 600;
  color: var(--color-text-main);
  margin-bottom: 0.3rem;
  line-height: 1.3;
}

.company {
  font-size: 0.95rem;
  font-weight: 400;
  color: var(--color-text-muted);
}

.desc {
  font-size: 0.9rem;
  line-height: 1.6;
  color: rgba(255, 255, 255, 0.65);
  margin-bottom: 1.5rem;
}

.tech-stack {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
}

.tech-badge {
  font-family: var(--font-mono);
  font-size: 0.7rem;
  padding: 0.2rem 0.6rem;
  border: 1px solid rgba(255, 255, 255, 0.08);
  border-radius: 2px;
  color: var(--color-text-muted);
  transition: all 0.3s ease;
}

.timeline-item:hover .tech-badge {
  border-color: rgba(255, 255, 255, 0.2);
  color: rgba(255, 255, 255, 0.9);
}

/* ── Responsive Mobile Layout ── */
@media (max-width: 768px) {
  .timeline-legend {
    justify-content: flex-start;
  }

  .timeline-line {
    left: 20px;
    transform: none;
  }

  .timeline-node {
    left: 20px;
  }

  .timeline-item {
    flex-direction: row;
    justify-content: flex-end;
  }

  .timeline-item.left {
    flex-direction: row;
  }

  .timeline-content {
    width: calc(100% - 60px);
  }

  /* Adjust arrows for mobile */
  .timeline-item.left .timeline-content::before,
  .timeline-item.right .timeline-content::before {
    left: -8px;
    right: auto;
    border-width: 8px 8px 8px 0;
    border-color: transparent rgba(255, 255, 255, 0.05) transparent transparent;
  }

  .timeline-item.left:hover .timeline-content::before,
  .timeline-item.right:hover .timeline-content::before {
    border-right-color: var(--color-border); /* Simplified hover on mobile arrow */
    border-left-color: transparent;
  }
}
</style>
