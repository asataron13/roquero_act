<script setup>
import OptionsCounter from './components/OptionsCounter.vue'
import CompositionCounter from './components/CompositionCounter.vue'
</script>

<template>
  <div id="app-root">
    <header class="topbar">
      <div class="brand">
        <img src="/vite.svg" alt="Vite" />
        <h1>Modern Counters</h1>
      </div>
      <nav>
        <a href="#">Home</a>
        <a href="#">Docs</a>
        <a href="#">About</a>
      </nav>
    </header>

    <main>
      <section class="intro">
        <h2>Options API & Composition API</h2>
        <p class="lead">A small demo showcasing two small counter components: one implemented with the Options API and the other with the Composition API. Clean, modern design.</p>
      </section>

      <section class="grid">
        <OptionsCounter title="Options API" />
        <CompositionCounter title="Composition API" />
      </section>

      <footer class="footer">
        <p>Built with Vite + Vue • Demo</p>
      </footer>
    </main>
  </div>
</template>

<style scoped>
:root {
  --bg: linear-gradient(180deg, #0f1724 0%, #0b1220 100%);
  --card: linear-gradient(180deg, #0f1726, #0b1220);
  --muted: rgba(255,255,255,0.7);
  --text: rgba(255,255,255,0.95);
}

#app-root {
  min-height: 100vh;
  background: var(--bg);
  color: var(--text);
  font-family: Inter, ui-sans-serif, system-ui, -apple-system, 'Segoe UI', Roboto, 'Helvetica Neue', Arial;
}

.topbar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 1.25rem 2rem;
  border-bottom: 1px solid rgba(255,255,255,0.03);
}
.brand { display: flex; align-items: center; gap: 1rem; }
.brand img { height: 40px; }
.brand h1 { font-size: 1.1rem; margin: 0; font-weight: 600; }

nav a { margin-left: 1rem; color: var(--muted); text-decoration: none; }
nav a:hover { color: #dde3ff; }

main { padding: 2.5rem; max-width: 1100px; margin: 0 auto; }
.intro { text-align: left; margin-bottom: 1.5rem; }
.lead { color: rgba(255,255,255,0.75); margin-top: 0.25rem; }

.grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
  gap: 1.25rem;
}

.footer { text-align: center; margin-top: 2rem; color: rgba(255,255,255,0.6); }

/* make the existing card styles match the new theme */
/* ...existing code... */
.card {
  background: linear-gradient(180deg, rgba(255,255,255,0.02), rgba(0,0,0,0.2));
  color: var(--text);
  padding: 1.25rem;
  border-radius: 12px;
  box-shadow: 0 10px 30px rgba(2,6,23,0.6);
}

</style>
