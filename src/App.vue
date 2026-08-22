<script setup lang="ts">
import { inject } from '@vercel/analytics'
import LanguageToggle from './components/LanguageToggle.vue'
import HeroSection from './components/modules/HeroSection/HeroSection.vue'
import AboutSection from './components/modules/AboutSection/AboutSection.vue'
import ProjectsSection from './components/modules/ProjectsSection/ProjectsSection.vue'
import ExperienceSection from './components/modules/ExperienceSection/ExperienceSection.vue'
import ContactSection from './components/modules/ContactSection/ContactSection.vue'

// Initialize Vercel Web Analytics
inject()
</script>

<template>
  <main>
    <LanguageToggle />
    <HeroSection />
    <AboutSection />
    <ProjectsSection />
    <ExperienceSection />
    <ContactSection />
  </main>
</template>

<style>
/* Any App-level styles if needed */
</style>
