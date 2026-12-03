<script setup>
const caseStudies = [
  {
    name: "Faith In Motion",
    banner: "Vue 3 + Node.js",
    problem:
      "A Christian streetwear brand needed an online store with a personal touch.",
    approach:
      "Built a full-stack store with Vue 3, Vue Router and Pinia on the front end, and Node.js, Express and MySQL on the back end. Orders check stock first and save nothing if any step fails.",
    outcome:
      "A working store with accounts, cart, checkout, admin-only product creation, simulated payment, and a QR-code gifting feature where customers send an item with a personal message.",
    tech: [
      "Vue 3",
      "Vue Router",
      "Pinia",
      "Axios",
      "Node.js",
      "Express",
      "MySQL",
      "JWT",
      "bcrypt",
    ],
    link: "https://github.com/JosephBanda135/LCA_C3_Core_Project_Faith_In_Motion",
  },
  {
    name: "ModernTech HR System",
    banner: "Vue 3 + Node.js",
    problem:
      "ModernTech needed to manage employee records, time off, attendance and payroll in one place, with data that persists.",
    approach:
      "Connected a Vue 3 frontend to a Node.js, Express and MySQL API, with JWT authentication and bcrypt password hashing.",
    outcome:
      "A working HR system where employees, time-off requests, attendance and payroll are saved to a real database.",
    tech: [
      "Vue 3",
      "Vite",
      "Axios",
      "Bootstrap 5",
      "Node.js",
      "Express",
      "MySQL",
    ],
    link: "https://github.com/JosephBanda135/LCA_C2_Core_Project_ModernTech_HR_System",
  },
];
</script>

<template>
  <section id="projects" class="section">
    <div class="container">
      <p class="section-label"><span>03</span> / Projects</p>
      <p class="section-intro">
        Two full-stack projects I built, then smaller Vue.js exercises.
      </p>

      <div class="case-grid">
        <article
          v-for="project in caseStudies"
          :key="project.name"
          class="case"
        >
          <!-- Swap this banner for a real screenshot later -->
          <div class="banner">
            <span class="banner-label">{{ project.banner }}</span>
            <span class="banner-name">{{ project.name }}</span>
          </div>

          <div class="case-body">
            <h3>{{ project.name }}</h3>

            <p class="part-label">Problem</p>
            <p class="part-text">{{ project.problem }}</p>

            <p class="part-label">Approach</p>
            <p class="part-text">{{ project.approach }}</p>

            <p class="part-label">Outcome</p>
            <p class="part-text">{{ project.outcome }}</p>

            <ul class="tech">
              <li v-for="item in project.tech" :key="item">{{ item }}</li>
            </ul>

            <a :href="project.link" class="btn" target="_blank" rel="noopener">
              View on GitHub
            </a>
          </div>
        </article>
      </div>
    </div>
  </section>
</template>

<style scoped>
.case-grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: 24px;
}

@media (min-width: 768px) {
  .case-grid {
    grid-template-columns: 1fr 1fr;
  }
}

.case {
  display: flex;
  flex-direction: column;
  background: var(--card);
  border-radius: 8px;
  overflow: hidden;
  box-shadow: 0 1px 3px rgba(53, 73, 94, 0.08);
}

.banner {
  position: relative;
  display: flex;
  align-items: center;
  justify-content: center;
  height: 150px;
  background: linear-gradient(
    135deg,
    rgba(66, 184, 131, 0.18),
    rgba(53, 73, 94, 0.12)
  );
}

.banner-label {
  position: absolute;
  top: 12px;
  right: 12px;
  padding: 4px 10px;
  background: rgba(66, 184, 131, 0.25);
  border-radius: 4px;
  font-size: 0.75rem;
  font-weight: 600;
}

.banner-name {
  font-family: var(--font-heading);
  font-size: 1.2rem;
  font-weight: 600;
}

.case-body {
  display: flex;
  flex: 1;
  flex-direction: column;
  padding: 24px;
}

.case-body h3 {
  margin-bottom: 8px;
  font-size: 1.4rem;
}

.part-label {
  margin: 16px 0 4px;
  font-size: 0.8rem;
  font-weight: 700;
  letter-spacing: 0.06em;
  text-transform: uppercase;
}

.part-text {
  margin: 0;
  font-size: 0.95rem;
}

.tech {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  margin: 20px 0;
  padding: 0;
  list-style: none;
}

.tech li {
  padding: 4px 10px;
  background: rgba(66, 184, 131, 0.18);
  border-radius: 4px;
  font-size: 0.8rem;
  font-weight: 500;
}

.btn {
  display: inline-block;
  margin-top: auto;
  padding: 12px 24px;
  background: var(--green-dark);
  color: #fff;
  border-radius: 6px;
  font-weight: 600;
  text-align: center;
  text-decoration: none;
}
</style>
