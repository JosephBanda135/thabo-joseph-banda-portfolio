<script setup>
const skills = [
  "Vue.js",
  "JavaScript",
  "HTML5",
  "CSS3",
  "Node.js",
  "Express",
  "MySQL",
  "Git and GitHub",
  "Responsive Design",
];
</script>

<template>
  <section id="skills" class="section">
    <div class="container">
      <p class="section-label"><span>02</span> / Skills</p>
      <ul class="chips">
        <li v-for="skill in skills" :key="skill" class="chip">{{ skill }}</li>
      </ul>
    </div>
  </section>
</template>

<style scoped>
.chips {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
  margin: 0;
  padding: 0;
  list-style: none;
}

.chip {
  padding: 10px 18px;
  background: var(--card);
  border-radius: 6px;
  font-family: var(--font-heading);
  font-size: 0.9rem;
  font-weight: 500;
  box-shadow: 0 1px 3px rgba(53, 73, 94, 0.08);
}
</style>
