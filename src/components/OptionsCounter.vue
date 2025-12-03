<template>
  <div class="card">
    <div class="card-header">
      <h3>{{ title }}</h3>
      <div class="count">{{ count }}</div>
    </div>

    <div class="controls">
      <div class="step">
        <label>Step</label>
        <input type="number" v-model.number="step" min="1" />
      </div>

      <div class="buttons">
        <button @click="dec">-</button>
        <button @click="inc">+</button>
        <button class="outline" @click="reset">Reset</button>
      </div>
    </div>

    <p class="meta">Double: <strong>{{ double }}</strong></p>
  </div>
</template>

<script>
export default {
  name: 'OptionsCounter',
  props: {
    title: { type: String, default: 'Options API Counter' }
  },
  data() {
    return {
      count: 0,
      step: 1
    }
  },
  computed: {
    double() {
      return this.count * 2
    }
  },
  methods: {
    inc() { this.count += Number(this.step) },
    dec() { this.count -= Number(this.step) },
    reset() { this.count = 0 }
  }
}
</script>

<style scoped>
.card {
  background: var(--card);
  color: var(--text);
  padding: 1.25rem;
  border-radius: 12px;
  box-shadow: 0 6px 18px rgba(2,6,23,0.6);
  max-width: 380px;
}
.card-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 1rem;
}
.count {
  font-size: 1.6rem;
  font-weight: 700;
}
.controls {
  display: flex;
  gap: 1rem;
  align-items: center;
  margin-top: 1rem;
}
.step input {
  width: 72px;
  padding: 0.4rem;
  border-radius: 8px;
  border: 1px solid rgba(0,0,0,0.12);
  background: transparent;
  color: inherit;
}
.buttons button {
  margin-right: 0.5rem;
}
button {
  padding: 0.5rem 0.75rem;
  border-radius: 8px;
  border: 1px solid transparent;
  background: linear-gradient(180deg, rgba(255,255,255,0.02), rgba(255,255,255,0));
  color: inherit;
  cursor: pointer;
}
button.outline {
  background: transparent;
  border: 1px dashed rgba(255,255,255,0.08);
}
.meta { margin-top: 0.75rem; color: rgba(255,255,255,0.7); }
</style>
