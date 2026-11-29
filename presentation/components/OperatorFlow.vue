<script setup>
defineProps({
  label: { type: String, required: true },
  steps: { type: Array, required: true },
})
</script>

<template>
  <div class="operator-flow">
    <p class="flow-label">{{ label }}</p>
    <ol class="flow-steps" :aria-label="label">
      <li v-for="([title, detail, kind], index) in steps" :key="title" class="flow-step">
        <span v-if="index > 0" class="op-arrow" aria-hidden="true">→</span>
        <div class="op-node" :class="kind">
          <strong>{{ title }}</strong>
          <small v-if="detail">{{ detail }}</small>
        </div>
      </li>
    </ol>
  </div>
</template>

<style scoped>
.flow-label {
  margin: 0 0 7px;
  color: var(--blue);
  font-size: .8rem;
  font-weight: 750;
}
.flow-steps {
  --arrow-gap: 34px;
  display: grid;
  grid-auto-flow: column;
  grid-auto-columns: minmax(0, 1fr);
  gap: var(--arrow-gap);
  margin: 0;
  padding: 0;
  list-style: none;
}
.flow-step {
  position: relative;
  display: flex;
  min-width: 0;
  margin: 0;
  padding: 0;
}
.flow-step .op-arrow {
  position: absolute;
  inset: 0 100% 0 auto;
  width: var(--arrow-gap);
}
.flow-step .op-node {
  flex: 1;
  min-width: 0;
  padding: 10px 13px;
  word-break: keep-all;
  overflow-wrap: anywhere;
}
</style>
