<script setup lang="ts">
import { onMounted, ref, onUnmounted, computed } from 'vue'
import profileImg from '../../../assets/profile.png'
import GlitchPortrait from './components/GlitchPortrait.vue'
import { useI18n } from 'vue-i18n'

const { t, tm } = useI18n()

const canvasRef = ref(null)

// ── Starfield ────────────────────────────────────────────────────────
let starAnimId = null;

onMounted(() => {
  const canvas = canvasRef.value
  const ctx = canvas.getContext('2d')
  let width, height
  let stars = []
  let trails = []
  
  let mouseX = -1000
  let mouseY = -1000
  let lastMouseX = -1000
  let lastMouseY = -1000

  const initCanvas = () => {
    width = window.innerWidth
    height = window.innerHeight
    canvas.width = width
    canvas.height = height
    createStars()
  }

  const createStars = () => {
    stars = []
    const numStars = Math.floor((width * height) / 1500)
    for (let i = 0; i < numStars; i++) {
      const x = Math.random() * width
      const y = Math.random() * height
      stars.push({
        x: x,
        y: y,
        baseX: x,
        baseY: y,
        vx: 0,
        vy: 0,
        radius: Math.random() * 1.2,
        alpha: Math.random() * 0.5 + 0.1
      })
    }
  }

  const handleMouseMove = (e) => {
    const rect = canvas.getBoundingClientRect()
    mouseX = e.clientX - rect.left
    mouseY = e.clientY - rect.top
    
    // Spawn trail stars if moved enough
    const dx = mouseX - lastMouseX
    const dy = mouseY - lastMouseY
    const dist = Math.sqrt(dx*dx + dy*dy)
    
    if (dist > 8) { 
      trails.push({
        x: mouseX,
        y: mouseY,
        vx: 0,
        vy: 0,
        age: 0,
        opacity: 1,
        size: 12
      })
      lastMouseX = mouseX
      lastMouseY = mouseY
    }
  }

  const animate = () => {
    ctx.clearRect(0, 0, width, height)
    ctx.fillStyle = '#0A0A0A'
    ctx.fillRect(0, 0, width, height)
    
    // --- 1. Background Stars (Repel logic) ---
    stars.forEach(star => {
      const dx = star.x - mouseX
      const dy = star.y - mouseY
      const dist = Math.sqrt(dx*dx + dy*dy)
      
      const repelDist = 120
      if (dist < repelDist) {
        const force = (repelDist - dist) / repelDist
        const angle = Math.atan2(dy, dx)
        star.vx += Math.cos(angle) * force * 0.8 // dorongan
        star.vy += Math.sin(angle) * force * 0.8
      }
      
      // Spring kembali ke base
      star.vx += (star.baseX - star.x) * 0.03
      star.vy += (star.baseY - star.y) * 0.03
      
      // Friction
      star.vx *= 0.9
      star.vy *= 0.9
      
      star.x += star.vx
      star.y += star.vy

      // Movement natural (naik pelan)
      star.baseY -= 0.1
      if (star.baseY < 0) { 
        star.baseY = height
        star.baseX = Math.random() * width
        star.y = star.baseY
        star.x = star.baseX
      }

      ctx.beginPath()
      ctx.arc(star.x, star.y, star.radius, 0, Math.PI * 2)
      ctx.fillStyle = `rgba(248, 250, 252, ${star.alpha})`
      ctx.fill()
    })
    
    // --- 2. Trail Pixels ---
    for (let i = trails.length - 1; i >= 0; i--) {
      const trail = trails[i]
      trail.age += 1
      trail.opacity -= 0.04
      
      if (trail.opacity <= 0) {
        trails.splice(i, 1)
        continue
      }
      
      const sizeMultiplier = Math.max(0.3, 1 - trail.age / 100)
      const currentSize = trail.size * sizeMultiplier
      
      ctx.fillStyle = `rgba(255, 255, 255, ${trail.opacity})`
      ctx.fillRect(trail.x - currentSize / 2, trail.y - currentSize / 2, currentSize, currentSize)
    }

    starAnimId = requestAnimationFrame(animate)
  }

  window.addEventListener('resize', initCanvas)
  window.addEventListener('mousemove', handleMouseMove)
  
  initCanvas()
  animate()
})

onUnmounted(() => {
  window.removeEventListener('resize', () => {})
  window.removeEventListener('mousemove', () => {})
  if (starAnimId) cancelAnimationFrame(starAnimId)
})

// ── Typewriter ───────────────────────────────────────────────────────
const roles = computed(() => {
  const r = tm('hero.roles')
  return Array.isArray(r) ? r : []
})

const typedText  = ref('')
const showCursor = ref(false)
let twTimer = null
let roleIndex  = 0
let charIndex  = 0
let isDeleting = false

const typeStep = () => {
  if (!roles.value.length) return
  
  const currentRole = roles.value[roleIndex]

  if (isDeleting) {
    typedText.value = currentRole.substring(0, charIndex - 1)
    charIndex--
  } else {
    typedText.value = currentRole.substring(0, charIndex + 1)
    charIndex++
  }

  let delay = isDeleting ? 40 : 100

  if (!isDeleting && charIndex === currentRole.length) {
    delay = 2000
    isDeleting = true
  } else if (isDeleting && charIndex === 0) {
    isDeleting = false
    roleIndex = (roleIndex + 1) % roles.value.length
    delay = 500
  }

  twTimer = setTimeout(typeStep, delay)
}

const isVisible = ref(false)

onMounted(() => {
  // Start typewriter after name reveal animation (delay ~1.05s)
  setTimeout(() => {
    showCursor.value = true
    typeStep()
  }, 1200)

  const observer = new IntersectionObserver((entries) => {
    entries.forEach(e => {
      if (e.isIntersecting) {
        e.target.classList.add('is-visible')
        isVisible.value = true
      } else {
        e.target.classList.remove('is-visible')
        isVisible.value = false
      }
    })
  }, { threshold: 0.15 })

  const heroContent = document.querySelector('.hero-content')
  if (heroContent) observer.observe(heroContent)
})

onUnmounted(() => {
  clearTimeout(twTimer)
})

// ── Button Interactions ──────────────────────────────────────────────
const updateBtnOrigin = (e) => {
  const btn = e.currentTarget
  const rect = btn.getBoundingClientRect()
  const x = e.clientX - rect.left
  const y = e.clientY - rect.top
  btn.style.setProperty('--origin-x', `${x}px`)
  btn.style.setProperty('--origin-y', `${y}px`)
}
</script>

<template>
  <section class="hero">
    <canvas ref="canvasRef" class="starfield"></canvas>
    
    <div class="grid-overlay"></div>

    <div class="hero-content">
      <div class="hero-text">
        <h1 class="title">
          <span class="greeting">{{ t('hero.greeting') }}</span>
          <br />
          <span class="name">Abdillah Rizki Ramadhan</span>
        </h1>
        <h2 class="subtitle" aria-label="Software Engineer & AI Enthusiast">
          <span class="typed-text">{{ typedText }}</span><span v-if="showCursor" class="type-cursor">|</span>
        </h2>
        <p class="tagline">{{ t('hero.desc') }}</p>
        
        <div class="cta-group">
          <a href="#projects" class="btn origin-btn primary-btn" @mousemove="updateBtnOrigin">
            <span class="btn-fill"></span>
            <span class="btn-content">
              <svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><line x1="5" y1="12" x2="19" y2="12"></line><polyline points="12 5 19 12 12 19"></polyline></svg>
              {{ t('hero.ctaWork') }}
            </span>
          </a>
          <a href="#contact" class="btn origin-btn secondary-btn" @mousemove="updateBtnOrigin">
            <span class="btn-fill"></span>
            <span class="btn-content">
              <svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M4 4h16c1.1 0 2 .9 2 2v12c0 1.1-.9 2-2 2H4c-1.1 0-2-.9-2-2V6c0-1.1.9-2 2-2z"></path><polyline points="22,6 12,13 2,6"></polyline></svg>
              {{ t('hero.ctaContact') }}
            </span>
          </a>
        </div>
      </div>

      <div class="hero-visuals">
         <GlitchPortrait :src="profileImg" :is-visible="isVisible" />
      </div>
    </div>
  </section>
</template>

<style scoped>
.hero {
  position: relative;
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
}

.starfield {
  position: fixed;
  top: 0;
  left: 0;
  width: 100vw;
  height: 100vh;
  z-index: 0;
  pointer-events: none;
}

.grid-overlay {
  position: fixed;
  top: 0;
  left: 0;
  width: 100vw;
  height: 100vh;
  background-image: linear-gradient(var(--color-border) 1px, transparent 1px),
                    linear-gradient(90deg, var(--color-border) 1px, transparent 1px);
  background-size: 80px 80px;
  z-index: 1;
  pointer-events: none;
  opacity: 0.3;
}

.hero-content {
  position: relative;
  z-index: 10;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: space-between;
  width: 100%;
  max-width: 1200px;
  padding: 2rem;
  gap: 4rem;
}

@media (min-width: 992px) {
  .hero-content {
    flex-direction: row;
  }
}

.hero-text {
  flex: 1;
  max-width: 600px;
}

.title {
  font-family: var(--font-heading);
  font-weight: 700;
  line-height: 1.2;
  margin-bottom: 1rem;
}

.greeting {
  font-size: 1.2rem;
  font-weight: 400;
  color: var(--color-accent-cyan);
  display: block;
  margin-bottom: 0.5rem;
  letter-spacing: 0.05em;
  text-transform: uppercase;
  opacity: 0;
}
.hero-content.is-visible .greeting {
  /* Reveal */
  animation: revealLeft 0.7s cubic-bezier(0.22, 1, 0.36, 1) 0.2s both;
}

.name {
  font-size: clamp(2.5rem, 5vw, 4.5rem);
  color: var(--color-text-main);
  letter-spacing: -0.02em;
  display: block;
  overflow: hidden;
  opacity: 0;
}
.hero-content.is-visible .name {
  /* Reveal: clip-path wipe up — most dramatic */
  animation: revealClip 0.9s cubic-bezier(0.22, 1, 0.36, 1) 0.55s both;
}

.subtitle {
  font-size: clamp(1.2rem, 2vw, 1.5rem);
  color: var(--color-text-muted);
  margin-bottom: 1.5rem;
  font-weight: 400;
  min-height: 2em;            /* prevent layout shift as text changes */
  opacity: 0;
}
.hero-content.is-visible .subtitle {
  animation: revealUp 0.7s cubic-bezier(0.22, 1, 0.36, 1) 1.05s both;
}

.typed-text {
  color: var(--color-text-muted);
}

.type-cursor {
  display: inline-block;
  color: var(--color-accent-cyan);
  font-weight: 300;
  margin-left: 1px;
  animation: cursorBlink 0.75s step-end infinite;
}

.accent {
  color: var(--color-accent-purple);
}

.tagline {
  font-size: 1.1rem;
  color: var(--color-text-muted);
  margin-bottom: 2.5rem;
  line-height: 1.6;
  max-width: 500px;
  font-weight: 300;
  opacity: 0;
}
.hero-content.is-visible .tagline {
  animation: revealUp 0.7s cubic-bezier(0.22, 1, 0.36, 1) 1.35s both;
}

.cta-group {
  display: flex;
  gap: 1rem;
  flex-wrap: wrap;
  opacity: 0;
}
.hero-content.is-visible .cta-group {
  animation: revealUp 0.7s cubic-bezier(0.22, 1, 0.36, 1) 1.65s both;
}

.btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 0.8rem 1.5rem;
  font-family: var(--font-mono);
  font-size: 0.9rem;
  font-weight: 600;
  cursor: pointer;
  transition: transform 0.1s ease, border-color 0.2s ease;
  border: 1px solid transparent;
  border-radius: 2px;
}

.btn:active {
  transform: scale(0.96);
}

.origin-btn {
  position: relative;
  overflow: hidden;
}

.btn-fill {
  position: absolute;
  top: var(--origin-y, 50%);
  left: var(--origin-x, 50%);
  width: 0;
  height: 0;
  border-radius: 50%;
  transform: translate(-50%, -50%);
  transition: width 0.5s cubic-bezier(0.16, 1, 0.3, 1), 
              height 0.5s cubic-bezier(0.16, 1, 0.3, 1);
  z-index: 0;
  pointer-events: none;
}

.origin-btn:hover .btn-fill {
  width: 450px;
  height: 450px;
}

.btn-content {
  position: relative;
  z-index: 1;
  display: flex;
  align-items: center;
  gap: 0.5rem;
  transition: color 0.3s cubic-bezier(0.16, 1, 0.3, 1);
}

.primary-btn {
  background-color: var(--color-text-main);
  color: var(--color-bg-main);
}
.primary-btn .btn-fill {
  background-color: var(--color-accent-purple);
}
.primary-btn:hover .btn-content {
  color: var(--color-text-main);
}

.secondary-btn {
  background-color: transparent;
  color: var(--color-text-main);
  border-color: var(--color-border);
}
.secondary-btn .btn-fill {
  background-color: var(--color-text-main);
}
.secondary-btn:hover {
  border-color: var(--color-text-main);
}
.secondary-btn:hover .btn-content {
  color: var(--color-bg-main);
}

.hero-visuals {
  flex: 1;
  display: flex;
  justify-content: center;
  align-items: center;
  position: relative;
  min-height: 400px;
}

/* ASCII Portrait Styling */
.ascii-portrait {
  position: relative;
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 1.5rem;
  max-width: 350px;
  max-height: 450px;
}

.corner-frame {
  position: absolute;
  width: 15px;
  height: 15px;
  border: 2px solid var(--color-border);
}

.top-left {
  top: 0;
  left: 0;
  border-right: none;
  border-bottom: none;
}

.top-right {
  top: 0;
  right: 0;
  border-left: none;
  border-bottom: none;
}

.bottom-left {
  bottom: 0;
  left: 0;
  border-right: none;
  border-top: none;
}

.bottom-right {
  bottom: 0;
  right: 0;
  border-left: none;
  border-top: none;
}

/* Minimalist IoT Panel */
.minimal-card {
  position: absolute;
  bottom: 0;
  right: 0;
  background-color: var(--color-bg-sec);
  border: 1px solid var(--color-border);
  border-radius: 2px;
  padding: 1.5rem;
  z-index: 10;
  font-family: var(--font-mono);
  min-width: 200px;
}

.iot-header {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  font-size: 0.8rem;
  color: var(--color-text-muted);
  margin-bottom: 1rem;
  border-bottom: 1px solid var(--color-border);
  padding-bottom: 0.5rem;
  letter-spacing: 0.05em;
}

.icon-pulse {
  color: var(--color-accent-cyan);
  /* Removed glow from animation */
  animation: pulse-minimal 2s infinite;
}

@keyframes pulse-minimal {
  0% { opacity: 0.3; }
  50% { opacity: 1; }
  100% { opacity: 0.3; }
}

.iot-data {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
}

.data-row {
  display: flex;
  justify-content: space-between;
  gap: 2rem;
  font-size: 0.85rem;
}

.label {
  color: var(--color-text-muted);
}

.value {
  font-weight: 700;
  letter-spacing: 0.05em;
}

.cyan {
  color: var(--color-accent-cyan);
}

.purple {
  color: var(--color-accent-purple);
}

/* ── Reveal keyframes ─────────────────────────── */

/* Greeting: slide in from left */
@keyframes revealLeft {
  from {
    opacity: 0;
    transform: translateX(-24px);
    letter-spacing: 0.2em;
  }
  to {
    opacity: 1;
    transform: translateX(0);
    letter-spacing: 0.05em;
  }
}

/* Name: clip-path wipe up — text emerges from bottom */
@keyframes revealClip {
  from {
    clip-path: inset(100% 0 0 0);
    transform: translateY(16px);
    opacity: 0;
  }
  to {
    clip-path: inset(0% 0 0 0);
    transform: translateY(0);
    opacity: 1;
  }
}

/* Subtitle / tagline / buttons: fade + slide up */
@keyframes revealUp {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

/* Typewriter cursor blink */
@keyframes cursorBlink {
  0%, 100% { opacity: 1; }
  50%       { opacity: 0; }
}
</style>
