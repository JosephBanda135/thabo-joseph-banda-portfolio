<script setup>
import HeroSection from "./components/HeroSection.vue";
import AboutSection from "./components/AboutSection.vue";
import SkillsSection from "./components/SkillsSection.vue";
import ProjectsSection from "./components/ProjectsSection.vue";
</script>

<template>
  <header class="topbar">
    <div class="container">Portfolio</div>
  </header>
  <main>
    <HeroSection />
    <AboutSection />
    <SkillsSection />
    <ProjectsSection />
  </main>
</template>

<style scoped>
.topbar {
  padding: 16px 0;
  font-family: var(--font-heading);
  font-weight: 600;
  border-bottom: 1px solid rgba(53, 73, 94, 0.1);
}
</style>
