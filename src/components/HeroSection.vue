<template>
  <section id="hero" class="hero">
    <div class="container">
      <p class="badge">
        <span class="dot"></span>
        Open to remote or hybrid roles in South Africa
      </p>
      <h1 class="name">Thabo Joseph Banda</h1>
      <p class="title">Junior Full-Stack Developer</p>
      <p class="tagline">Full-stack. Vue.js. Reliable.</p>
      <div class="buttons">
        <a href="#projects" class="btn btn-primary">View projects</a>
        <a
          href="https://github.com/JosephBanda135"
          class="btn btn-secondary"
          target="_blank"
          rel="noopener"
          >GitHub</a
        >
      </div>
    </div>
  </section>
</template>

<style scoped>
.hero {
  padding: 48px 0 56px;
}

.badge {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  margin: 0 0 24px;
  padding: 6px 14px;
  background: rgba(66, 184, 131, 0.15);
  border-radius: 999px;
  font-size: 0.75rem;
  font-weight: 600;
  letter-spacing: 0.04em;
  text-transform: uppercase;
}

.dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background: var(--green-dark);
}

.name {
  font-size: clamp(2rem, 8vw, 3.5rem);
  line-height: 1.1;
  font-weight: 700;
}

.title {
  margin: 8px 0 0;
  font-family: var(--font-heading);
  font-size: clamp(1.15rem, 4vw, 1.5rem);
  font-weight: 500;
}

.tagline {
  margin: 16px 0 32px;
  font-size: 1.1rem;
}

.buttons {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
}

.btn {
  display: inline-block;
  padding: 14px 28px;
  border-radius: 6px;
  font-weight: 600;
  text-decoration: none;
  text-align: center;
}

.btn-primary {
  background: var(--green-dark);
  color: #fff;
}
.btn-secondary {
  background: var(--card);
  color: var(--slate);
  border: 1px solid rgba(53, 73, 94, 0.2);
}

@media (max-width: 480px) {
  .buttons {
    flex-direction: column;
  }
}
</style>
