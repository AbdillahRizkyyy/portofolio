<script setup lang="ts">
import { onMounted } from 'vue'
import { useI18n } from 'vue-i18n'

const { t } = useI18n()

const email = 'ramadhanabdilahrizki@gmail.com'

const socials = [
  {
    name: 'GitHub',
    url: 'https://github.com/AbdillahRizkyyy',
    icon: `<svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M9 19c-5 1.5-5-2.5-7-3m14 6v-3.87a3.37 3.37 0 0 0-.94-2.61c3.14-.35 6.44-1.54 6.44-7A5.44 5.44 0 0 0 20 4.77 5.07 5.07 0 0 0 19.91 1S18.73.65 16 2.48a13.38 13.38 0 0 0-7 0C6.27.65 5.09 1 5.09 1A5.07 5.07 0 0 0 5 4.77a5.44 5.44 0 0 0-1.5 3.78c0 5.42 3.3 6.61 6.44 7A3.37 3.37 0 0 0 9 18.13V22"></path></svg>`
  },
  {
    name: 'LinkedIn',
    url: 'https://www.linkedin.com/in/abdillah-rizki-ramadhan-5956ab31b/',
    icon: `<svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M16 8a6 6 0 0 1 6 6v7h-4v-7a2 2 0 0 0-2-2 2 2 0 0 0-2 2v7h-4v-7a6 6 0 0 1 6-6z"></path><rect x="2" y="9" width="4" height="12"></rect><circle cx="4" cy="4" r="2"></circle></svg>`
  },
  {
    name: 'Instagram',
    url: 'https://instagram.com/arrzkramadhan',
    icon: `<svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="2" y="2" width="20" height="20" rx="5" ry="5"></rect><path d="M16 11.37A4 4 0 1 1 12.63 8 4 4 0 0 1 16 11.37z"></path><line x1="17.5" y1="6.5" x2="17.51" y2="6.5"></line></svg>`
  }
]

onMounted(() => {
  const observer = new IntersectionObserver((entries) => {
    entries.forEach(e => {
      if (e.isIntersecting) {
        e.target.classList.add('is-visible')
      } else {
        e.target.classList.remove('is-visible')
      }
    })
  }, { threshold: 0.2 })

  document.querySelectorAll('.section-header, .contact-content, .terminal-wrapper, .footer-content').forEach(el => observer.observe(el))
})
</script>

<template>
  <section id="contact" class="contact-section">
    <div class="contact-container">
      
      <!-- Consistent Header -->
      <div class="section-header">
        <h2 class="title">04. <span class="highlight">{{ t('contact.title') }}</span></h2>
        <div class="line-decor"></div>
      </div>

      <!-- Two Column Grid for Desktop -->
      <div class="contact-grid">
        
        <!-- Left Side: Text & Flow Button -->
        <div class="contact-content">
          <h3 class="subtitle">{{ t('contact.subtitle') }}</h3>
          <p class="desc">
            {{ t('contact.desc') }}
          </p>
          
          <a :href="`mailto:${email}`" class="cta-button">
            <svg class="icon icon-left" xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><line x1="5" y1="12" x2="19" y2="12"></line><polyline points="12 5 19 12 12 19"></polyline></svg>
            <span class="btn-text">{{ t('contact.cta') }}</span>
            <span class="btn-circle"></span>
            <svg class="icon icon-right" xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><line x1="5" y1="12" x2="19" y2="12"></line><polyline points="12 5 19 12 12 19"></polyline></svg>
          </a>
        </div>

        <!-- Right Side: Terminal Status -->
        <div class="terminal-wrapper">
          <div class="terminal-card">
            <div class="terminal-header">
              <div class="dots">
                <span class="dot"></span>
                <span class="dot"></span>
                <span class="dot"></span>
              </div>
              <span class="term-title">usr/bin/status</span>
            </div>
            <div class="terminal-body">
              <div class="info-line">
                <span class="label">STATUS_</span>
                <span class="value success">{{ t('contact.termStatus') }}</span>
              </div>
              <div class="info-line">
                <span class="label">BASE_</span>
                <span class="value">{{ t('contact.termBase') }}</span>
              </div>
              <div class="info-line">
                <span class="label">TIMEZONE_</span>
                <span class="value">GMT+7</span>
              </div>
              <div class="info-line spacer">
                <span class="label">DIRECT_</span>
                <span class="value highlight">{{ email }}</span>
              </div>
              <div class="blinking-cursor">_</div>
            </div>
          </div>
        </div>

      </div>
    </div>
    
    <footer class="footer">
      <div class="footer-content">
        <div class="social-links">
          <a v-for="social in socials" :key="social.name" :href="social.url" target="_blank" rel="noopener" class="social-icon" v-html="social.icon" :aria-label="social.name"></a>
        </div>
        <div class="credit">
          <p>Designed & Built by <span class="name">Abdillah Rizki Ramadhan</span></p>
          <p class="year">© {{ new Date().getFullYear() }}</p>
        </div>
      </div>
    </footer>
  </section>
</template>

<style scoped>
.contact-section {
  --accent: #555555; /* Gray accent for the button */
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  position: relative;
  z-index: 20;
}

.contact-container {
  flex-grow: 1;
  display: flex;
  flex-direction: column;
  justify-content: center;
  padding: 6rem 2rem;
  width: 100%;
  max-width: 1100px;
  margin: 0 auto;
}

/* ── Header ── */
.section-header {
  margin-bottom: 4rem;
  display: flex;
  align-items: center;
  gap: 1.5rem;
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

/* ── Grid Layout ── */
.contact-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 4rem;
  align-items: flex-start;
}

@media (max-width: 768px) {
  .contact-grid {
    grid-template-columns: 1fr;
    gap: 3rem;
  }
}

/* ── Left Content ── */
.contact-content {
  text-align: left;
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  opacity: 0;
  transform: translateX(-50px);
  transition: opacity 0.8s cubic-bezier(0.16, 1, 0.3, 1), transform 0.8s cubic-bezier(0.16, 1, 0.3, 1);
}

.contact-content.is-visible {
  opacity: 1;
  transform: translateX(0);
}

.subtitle {
  font-size: clamp(2.5rem, 5vw, 3.5rem);
  font-weight: 700;
  color: var(--color-text-main);
  margin-bottom: 1.5rem;
  line-height: 1.1;
}

.desc {
  font-size: 1.05rem;
  line-height: 1.7;
  color: var(--color-text-muted);
  margin-bottom: 2.5rem;
}

/* ── Flow Button (Gray) ── */
.cta-button {
  position: relative;
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden;
  border-radius: 100px;
  border: 1.5px solid rgba(255, 255, 255, 0.15);
  background: transparent;
  padding: 0.85rem 3rem;
  font-family: var(--font-mono);
  font-size: 0.95rem;
  font-weight: 600;
  color: var(--color-text-main);
  text-decoration: none;
  cursor: pointer;
  transition: all 600ms cubic-bezier(0.23, 1, 0.32, 1);
  z-index: 1;
  min-width: 180px;
}

.cta-button:hover {
  border-color: transparent;
  color: #ffffff; /* White text on gray background */
  border-radius: 12px;
}

.cta-button:active {
  transform: scale(0.95);
}

.icon {
  position: absolute;
  width: 16px;
  height: 16px;
  stroke: currentColor;
  z-index: 9;
  transition: all 800ms cubic-bezier(0.34, 1.56, 0.64, 1);
}

.icon-left {
  left: -25%;
}
.cta-button:hover .icon-left {
  left: 1.25rem;
}

.icon-right {
  right: 1.25rem;
}
.cta-button:hover .icon-right {
  right: -25%;
}

.btn-text {
  position: relative;
  z-index: 1;
  transform: translateX(-0.6rem);
  transition: all 800ms ease-out;
  white-space: nowrap;
}
.cta-button:hover .btn-text {
  transform: translateX(0.6rem);
}

.btn-circle {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  width: 16px;
  height: 16px;
  background: var(--accent);
  border-radius: 50%;
  opacity: 0;
  transition: all 800ms cubic-bezier(0.19, 1, 0.22, 1);
  z-index: 0;
  pointer-events: none;
}
.cta-button:hover .btn-circle {
  width: 300px;
  height: 300px;
  opacity: 1;
}

/* ── Right Content: Terminal Status ── */
.terminal-wrapper {
  display: flex;
  justify-content: flex-end;
  opacity: 0;
  transform: translateX(50px);
  transition: opacity 0.8s cubic-bezier(0.16, 1, 0.3, 1) 0.2s, transform 0.8s cubic-bezier(0.16, 1, 0.3, 1) 0.2s;
}

.terminal-wrapper.is-visible {
  opacity: 1;
  transform: translateX(0);
}

.terminal-card {
  width: 100%;
  max-width: 450px;
  background: rgba(10, 10, 10, 0.8);
  border: 1px solid rgba(255, 255, 255, 0.1);
  border-radius: 8px;
  overflow: hidden;
  box-shadow: 0 10px 30px -10px rgba(0, 0, 0, 0.8);
}

.terminal-header {
  background: rgba(255, 255, 255, 0.05);
  border-bottom: 1px solid rgba(255, 255, 255, 0.05);
  padding: 0.75rem 1rem;
  display: flex;
  align-items: center;
  gap: 1rem;
}

.dots {
  display: flex;
  gap: 6px;
}

.dot {
  width: 10px;
  height: 10px;
  border-radius: 50%;
  background: rgba(255, 255, 255, 0.2);
}

.dots .dot:nth-child(1) { background: #ff5f56; }
.dots .dot:nth-child(2) { background: #ffbd2e; }
.dots .dot:nth-child(3) { background: #27c93f; }

.term-title {
  font-family: var(--font-mono);
  font-size: 0.75rem;
  color: var(--color-text-muted);
}

.terminal-body {
  padding: 1.5rem;
  font-family: var(--font-mono);
  font-size: 0.9rem;
  line-height: 1.8;
  color: var(--color-text-muted);
}

.info-line {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
}

.info-line.spacer {
  margin-top: 1.5rem;
}

.label {
  color: rgba(255, 255, 255, 0.5);
  min-width: 90px;
}

.value {
  color: var(--color-text-main);
}

.value.success {
  color: #00fff0;
  text-shadow: 0 0 8px rgba(0, 255, 240, 0.4);
}

.value.highlight {
  color: #f472b6;
}

.blinking-cursor {
  display: inline-block;
  width: 8px;
  height: 15px;
  background: var(--color-text-main);
  margin-top: 1rem;
  animation: blink 1s step-end infinite;
}

@keyframes blink {
  0%, 100% { opacity: 1; }
  50% { opacity: 0; }
}

@media (max-width: 768px) {
  .terminal-wrapper {
    justify-content: flex-start;
  }
}

/* ── Footer ── */
.footer {
  width: 100%;
  padding: 2rem;
  display: flex;
  justify-content: center;
  background: linear-gradient(to top, rgba(10, 10, 10, 1), transparent);
  margin-top: auto;
}

.footer-content {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 1.5rem;
  opacity: 0;
  transform: translateY(20px);
  transition: opacity 0.8s ease, transform 0.8s ease;
}

.footer-content.is-visible {
  opacity: 1;
  transform: translateY(0);
}

.social-links {
  display: flex;
  gap: 1.5rem;
}

.social-icon {
  color: var(--color-text-muted);
  transition: transform 0.3s ease, color 0.3s ease;
  display: flex;
  align-items: center;
  justify-content: center;
}

.social-icon:hover {
  color: var(--color-text-main);
  transform: translateY(-4px);
}

.credit {
  text-align: center;
  font-family: var(--font-mono);
  font-size: 0.75rem;
  color: var(--color-text-muted);
  line-height: 1.6;
}

.credit .name {
  color: rgba(255, 255, 255, 0.8);
}

.credit .year {
  margin-top: 0.2rem;
  opacity: 0.5;
}
</style>
