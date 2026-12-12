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
  padding: 72px 0 88px;
  color: #fff;
  background:
    radial-gradient(
      circle at 85% 15%,
      rgba(66, 184, 131, 0.25),
      transparent 45%
    ),
    linear-gradient(
      135deg,
      rgba(34, 48, 64, 0.9) 0%,
      rgba(34, 48, 64, 0.75) 100%
    ),
    url("../assets/hero-bg.jpg") 70% center / cover no-repeat;
}

.badge {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  margin: 0 0 24px;
  padding: 6px 14px;
  background: rgba(66, 184, 131, 0.2);
  color: #fff;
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
  background: var(--green);
}

.name {
  font-size: clamp(2.6rem, 11vw, 5rem);
  line-height: 1.05;
  font-weight: 700;
  text-wrap: balance;
}

.title {
  margin: 12px 0 0;
  font-family: var(--font-heading);
  font-size: clamp(1.3rem, 5vw, 1.9rem);
  font-weight: 500;
}

.tagline {
  margin: 16px 0 32px;
  font-size: 1.25rem;
  font-weight: 500;
  color: var(--green);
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
  background: var(--green);
  color: #10202f;
}

.btn-secondary {
  background: transparent;
  color: #fff;
  border: 1px solid rgba(255, 255, 255, 0.45);
}

@media (max-width: 480px) {
  .buttons {
    flex-direction: column;
  }
}
</style>
