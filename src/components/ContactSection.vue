<script setup>
import { ref } from "vue";

const email = "tb3508771@gmail.com";
const copied = ref(false);

async function copyEmail() {
  try {
    await navigator.clipboard.writeText(email);
    copied.value = true;
    setTimeout(() => (copied.value = false), 2000);
  } catch (e) {
    copied.value = false;
  }
}
</script>

<template>
  <section id="contact" class="section">
    <div class="container">
      <p class="section-label"><span>04</span> / Contact</p>
      <h2 class="heading">Let's talk</h2>
      <p class="intro">
        Reach out by email, or find me on GitHub and LinkedIn.
      </p>

      <div class="links">
        <div class="link-card">
          <div>
            <p class="link-label">Email</p>
            <a :href="'mailto:' + email" class="link-value">{{ email }}</a>
          </div>
          <button type="button" class="copy" @click="copyEmail">
            {{ copied ? "Copied!" : "Copy" }}
          </button>
        </div>

        <a
          class="link-card"
          href="https://github.com/JosephBanda135"
          target="_blank"
          rel="noopener"
        >
          <div>
            <p class="link-label">GitHub</p>
            <p class="link-value">JosephBanda135</p>
          </div>
          <span class="arrow">↗</span>
        </a>

        <a
          class="link-card"
          href="https://www.linkedin.com/in/thabo-joseph-banda"
          target="_blank"
          rel="noopener"
        >
          <div>
            <p class="link-label">LinkedIn</p>
            <p class="link-value">thabo-joseph-banda</p>
          </div>
          <span class="arrow">↗</span>
        </a>
      </div>
    </div>
  </section>

  <footer class="footer">
    <div class="container">© 2026 Thabo Joseph Banda</div>
  </footer>
</template>

<style scoped>
.heading {
  font-size: clamp(1.6rem, 6vw, 2.2rem);
}

.intro {
  margin: 8px 0 24px;
  font-size: 1.05rem;
}

.links {
  display: grid;
  grid-template-columns: 1fr;
  gap: 12px;
  max-width: 700px;
}

.link-card {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  padding: 16px 20px;
  background: var(--card);
  border-radius: 8px;
  box-shadow: 0 1px 3px rgba(53, 73, 94, 0.08);
  color: inherit;
  text-decoration: none;
}

a.link-card:hover {
  box-shadow: 0 2px 8px rgba(53, 73, 94, 0.15);
}

.link-label {
  margin: 0;
  font-size: 0.75rem;
  font-weight: 700;
  letter-spacing: 0.06em;
  text-transform: uppercase;
}

.link-value {
  margin: 2px 0 0;
  color: var(--slate);
  font-weight: 500;
  word-break: break-all;
}

.copy {
  padding: 8px 16px;
  background: var(--bg);
  color: var(--slate);
  border: 1px solid rgba(53, 73, 94, 0.2);
  border-radius: 6px;
  font-family: var(--font-body);
  font-weight: 600;
  cursor: pointer;
}

.arrow {
  font-size: 1.2rem;
  color: var(--green-dark);
}

.footer {
  padding: 32px 0;
  margin-top: 24px;
  border-top: 1px solid rgba(53, 73, 94, 0.1);
  font-size: 0.85rem;
}
</style>
