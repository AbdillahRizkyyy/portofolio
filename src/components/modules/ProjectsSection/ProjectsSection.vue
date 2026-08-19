<script setup lang="ts">
import { ref, onMounted, onUnmounted } from 'vue'
import { useI18n } from 'vue-i18n'
import { computed } from 'vue'

const { t, tm } = useI18n()

const projects = computed(() => tm('projects.projectsData'))

const hoveredIndex = ref(null)
const mousePosition = ref({ x: 0, y: 0 })
const smoothPosition = ref({ x: 0, y: 0 })
const isVisible = ref(false)
let animationFrameId = null

const lerp = (start, end, factor) => start + (end - start) * factor

const animate = () => {
  smoothPosition.value.x = lerp(smoothPosition.value.x, mousePosition.value.x, 0.15)
  smoothPosition.value.y = lerp(smoothPosition.value.y, mousePosition.value.y, 0.15)
  animationFrameId = requestAnimationFrame(animate)
}

onMounted(() => {
  animationFrameId = requestAnimationFrame(animate)
  smoothPosition.value = { x: window.innerWidth / 2, y: window.innerHeight / 2 }

  const observer = new IntersectionObserver((entries) => {
    entries.forEach((entry) => {
      if (entry.isIntersecting) {
        entry.target.classList.add('is-visible')
      } else {
        entry.target.classList.remove('is-visible')
      }
    })
  }, { threshold: 0.15 })

  document.querySelectorAll('.project-card, .section-header-ps').forEach(el => observer.observe(el))
})

onUnmounted(() => {
  if (animationFrameId) cancelAnimationFrame(animationFrameId)
})

const handleMouseMove = (e) => {
  mousePosition.value = {
    x: e.clientX,
    y: e.clientY,
  }
}

let touchTimer = null

const handleMouseEnter = (index) => {
  hoveredIndex.value = index
  isVisible.value = true
}

const handleMouseLeave = () => {
  if (touchTimer) clearTimeout(touchTimer)
  hoveredIndex.value = null
  isVisible.value = false
}

const handleTouchStart = (index) => {
  if (window.innerWidth <= 768) {
    touchTimer = setTimeout(() => {
      hoveredIndex.value = index
      isVisible.value = true
    }, 350)
  }
}

const handleTouchMove = () => {
  if (touchTimer) clearTimeout(touchTimer)
}

const handleContextMenu = (e) => {
  if (window.innerWidth <= 768) {
    e.preventDefault()
  }
}
</script>

<template>
  <section id="projects" class="projects-section" @mousemove="handleMouseMove">
    <div class="projects-container">
      
      <div class="section-header-ps">
        <h2 class="title">02. <span class="highlight">{{ t('projects.title') }}</span></h2>
        <div class="line-decor"></div>
      </div>

      <!-- Floating Image Preview (Retained Hover Effect) -->
      <div 
        class="floating-preview"
        :style="{
          '--mouse-x': `${smoothPosition.x + 20}px`,
          '--mouse-y': `${smoothPosition.y - 120}px`,
          '--scale': isVisible ? 1 : 0.8,
          opacity: isVisible ? 1 : 0
        }"
      >
        <div class="image-wrapper">
          <img 
            v-for="(project, index) in projects" 
            :key="project.id"
            :src="project.image"
            :alt="project.title"
            class="preview-img"
            :class="{ active: hoveredIndex === index }"
          />
          <div class="gradient-overlay"></div>
        </div>
      </div>

      <!-- Projects Grid (Software Project Card Design) -->
      <div class="projects-grid">
        <div 
          v-for="(project, index) in projects" 
          :key="project.id"
          class="project-card group"
          :style="{ '--accent': project.accent }"
          @mouseenter="handleMouseEnter(index)"
          @mouseleave="handleMouseLeave"
          @touchstart.passive="handleTouchStart(index)"
          @touchmove.passive="handleTouchMove"
          @touchend="handleMouseLeave"
          @touchcancel="handleMouseLeave"
          @contextmenu="handleContextMenu"
        >
          <div class="card-inner">
            
            <!-- Card Header: Folder Icon & Status Badge -->
            <div class="card-header">
              <div class="header-left">
                <div class="folder-icon">
                  <svg xmlns="http://www.w3.org/2000/svg" width="36" height="36" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round">
                    <path d="M22 19a2 2 0 0 1-2 2H4a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h5l2 3h9a2 2 0 0 1 2 2z"></path>
                  </svg>
                </div>
                <!-- Status Indicator -->
                <div class="status-badge" :class="project.statusCode">
                  <span class="pip"></span>
                  {{ project.status }}
                </div>
              </div>

              <!-- Action Links -->
              <div class="card-links">
                <a v-if="project.github" :href="project.github" target="_blank" rel="noopener" aria-label="GitHub Repository" class="icon-link">
                  <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M9 19c-5 1.5-5-2.5-7-3m14 6v-3.87a3.37 3.37 0 0 0-.94-2.61c3.14-.35 6.44-1.54 6.44-7A5.44 5.44 0 0 0 20 4.77 5.07 5.07 0 0 0 19.91 1S18.73.65 16 2.48a13.38 13.38 0 0 0-7 0C6.27.65 5.09 1 5.09 1A5.07 5.07 0 0 0 5 4.77a5.44 5.44 0 0 0-1.5 3.78c0 5.42 3.3 6.61 6.44 7A3.37 3.37 0 0 0 9 18.13V22"></path></svg>
                </a>
                <a v-if="project.live" :href="project.live" target="_blank" rel="noopener" aria-label="Live Demo" class="icon-link">
                  <svg xmlns="http://www.w3.org/2000/svg" width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M18 13v6a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V8a2 2 0 0 1 2-2h6"></path><polyline points="15 3 21 3 21 9"></polyline><line x1="10" y1="14" x2="21" y2="3"></line></svg>
                </a>
              </div>
            </div>
            
            <!-- Card Body: Title & Description -->
            <div class="card-body">
              <h3 class="project-title">
                <a v-if="project.live || project.github" :href="project.live || project.github" target="_blank" rel="noopener" class="title-link">
                  {{ project.title }}
                </a>
                <span v-else>
                  {{ project.title }}
                </span>
              </h3>
              <p class="project-desc">
                {{ project.description }}
              </p>
            </div>

            <!-- Card Footer: Tech Stack Tags -->
            <ul class="tech-list">
              <li v-for="tag in project.tags" :key="tag">{{ tag }}</li>
            </ul>
            
          </div>
        </div>
      </div>
      
    </div>
  </section>
</template>

<style scoped>
.projects-section {
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 6rem 2rem;
  position: relative;
  z-index: 20;
}

.projects-container {
  width: 100%;
  max-width: 1000px;
  position: relative;
}

.section-header-ps {
  margin-bottom: 4rem;
  display: flex;
  align-items: center;
  gap: 1.5rem;
}

.title {
  font-family: var(--font-mono);
  font-size: clamp(1.8rem, 3vw, 2.5rem);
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

/* ── Floating Preview ── */
.floating-preview {
  position: fixed;
  left: 0;
  top: 0;
  z-index: 100;
  border-radius: 12px;
  overflow: hidden;
  box-shadow: 0 30px 60px -15px rgba(0, 0, 0, 0.7);
  pointer-events: none;
  transform: translate3d(var(--mouse-x, 0), var(--mouse-y, 0), 0) scale(var(--scale, 0.8));
  transition: opacity 0.3s cubic-bezier(0.4, 0, 0.2, 1), transform 0.1s linear;
  will-change: transform, opacity;
}

.image-wrapper {
  position: relative;
  width: 320px;
  height: 200px;
  background-color: rgba(10, 10, 10, 0.8);
  border-radius: 12px;
  overflow: hidden;
  border: 1px solid rgba(255, 255, 255, 0.1);
}

.preview-img {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  object-fit: cover;
  opacity: 0;
  transform: scale(1.1);
  will-change: opacity, transform;
  transition: opacity 0.4s ease-out, transform 0.6s ease-out;
}

.preview-img.active {
  opacity: 1;
  transform: scale(1);
}

.gradient-overlay {
  position: absolute;
  inset: 0;
  background: linear-gradient(to top, rgba(10, 10, 10, 0.5), transparent);
  pointer-events: none;
}

/* ── Projects Grid (Software/Repo Cards) ── */
.projects-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
  gap: 1.5rem;
}

.project-card {
  display: flex;
  flex-direction: column;
  position: relative;
  border-radius: 8px;
  background: rgba(15, 15, 15, 0.6);
  border: 1px solid rgba(255, 255, 255, 0.05);
  transition: transform 0.3s cubic-bezier(0.16, 1, 0.3, 1), box-shadow 0.3s ease, border-color 0.3s ease, opacity 0.6s ease;
  overflow: hidden;
  will-change: transform, opacity;
  backface-visibility: hidden;
  opacity: 0;
  transform: perspective(1000px) rotateX(-15deg) translateY(40px);
  transform-origin: center top;
}

.project-card.is-visible {
  opacity: 1;
  transform: perspective(1000px) rotateX(0deg) translateY(0);
  transition: transform 0.8s cubic-bezier(0.34, 1.56, 0.64, 1),
              opacity 0.8s ease;
}

/* Base Hover effect */
.project-card:hover {
  transform: translateY(-8px);
  border-color: color-mix(in srgb, var(--accent) 30%, transparent);
  box-shadow: 0 15px 30px -10px rgba(0,0,0,0.5);
}

/* Card inner handles the padding and flex layout */
.card-inner {
  padding: 2rem 1.75rem;
  display: flex;
  flex-direction: column;
  height: 100%;
  z-index: 2;
}

/* Top bar: Folder icon and links */
.card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 2rem;
}

.header-left {
  display: flex;
  align-items: center;
  gap: 1rem;
}

.folder-icon {
  color: var(--accent);
  transition: transform 0.3s ease;
}

.project-card:hover .folder-icon {
  transform: scale(1.1);
}

/* Status Badge */
.status-badge {
  display: inline-flex;
  align-items: center;
  gap: 0.35rem;
  font-family: var(--font-mono);
  font-size: 0.65rem;
  font-weight: 600;
  letter-spacing: 0.05em;
  padding: 0.2rem 0.5rem;
  border-radius: 4px;
  background: rgba(255, 255, 255, 0.05);
  border: 1px solid rgba(255, 255, 255, 0.05);
  text-transform: uppercase;
}

.status-badge .pip {
  width: 6px;
  height: 6px;
  border-radius: 50%;
  background: currentColor;
}

/* Variations for Status */
.status-badge.in-progress {
  color: #fbbf24;
  background: rgba(251, 191, 36, 0.1);
  border-color: rgba(251, 191, 36, 0.2);
}

.status-badge.completed {
  color: #a3a3a3;
  background: rgba(255, 255, 255, 0.03);
}

.status-badge.live {
  color: #4ade80;
  background: rgba(74, 222, 128, 0.1);
  border-color: rgba(74, 222, 128, 0.2);
}
.status-badge.live .pip {
  animation: pulse-green 2s infinite;
}

@keyframes pulse-green {
  0% { box-shadow: 0 0 0 0 rgba(74, 222, 128, 0.4); }
  70% { box-shadow: 0 0 0 4px rgba(74, 222, 128, 0); }
  100% { box-shadow: 0 0 0 0 rgba(74, 222, 128, 0); }
}


.card-links {
  display: flex;
  align-items: center;
  gap: 1rem;
}

.icon-link {
  color: var(--color-text-muted);
  transition: color 0.2s ease, transform 0.2s ease;
  display: flex;
  align-items: center;
  justify-content: center;
}

.icon-link:hover {
  color: var(--accent);
  transform: translateY(-2px);
}

/* Main content */
.card-body {
  flex-grow: 1;
  margin-bottom: 2rem;
}

.project-title {
  font-size: 1.35rem;
  font-weight: 600;
  color: var(--color-text-main);
  margin-bottom: 1rem;
  line-height: 1.2;
}

.title-link {
  color: inherit;
  text-decoration: none;
  transition: color 0.2s ease;
}

.project-card:hover .title-link {
  color: var(--accent);
}

.project-desc {
  font-size: 0.95rem;
  color: rgba(255, 255, 255, 0.65);
  line-height: 1.6;
}

/* Tech List Footer */
.tech-list {
  display: flex;
  flex-wrap: wrap;
  align-items: flex-end;
  gap: 0.75rem 1rem;
  list-style: none;
  padding: 0;
  margin: 0;
  font-family: var(--font-mono);
  font-size: 0.75rem;
  color: var(--color-text-muted);
  margin-top: auto;
}

.tech-list li {
  white-space: nowrap;
}

@media (max-width: 768px) {
  .floating-preview {
    left: 50%;
    top: 50%;
    transform: translate3d(-50%, -50%, 0) scale(var(--scale, 0.8));
    transition: opacity 0.3s cubic-bezier(0.4, 0, 0.2, 1), transform 0.3s cubic-bezier(0.34, 1.56, 0.64, 1);
  }
  
  .image-wrapper {
    width: 90vw;
    max-width: 320px;
  }
  
  .project-card {
    -webkit-user-select: none;
    user-select: none;
  }
}
</style>
