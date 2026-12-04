<script setup lang="ts">
// One dot per tracked North Pacific AR (life cycle >= 120 h, 1980-2014).
// Filled dots: strongest 850-hPa frontogenesis in the tail and middle above 1 K per 100 km per 3 h.
// Track counts and percentages from slide 8 of AGU_2026_AR_AMSE_talk_chapman_fin.pptx:
//   CAM6 789 tracks, 8.7%; MSE 877, 4.1%; AMSE 815, 8.0%. Intense counts are those percentages rounded.
import { computed, onMounted, ref } from 'vue'

const runs = [
  { name: 'CAM6', n: 789, pct: 8.7, cls: 'cam' },
  { name: 'MSE', n: 877, pct: 4.1, cls: 'mse' },
  { name: 'AMSE', n: 815, pct: 8.0, cls: 'amse' },
].map(r => ({ ...r, k: Math.round((r.n * r.pct) / 100) }))

const COLS = 44, S = 7.4, RAD = 2.7
const shown = ref(false)
onMounted(() => setTimeout(() => (shown.value = true), 250))
const rowsOf = (n: number) => Math.ceil(n / COLS)
const H = computed(() => Math.max(...runs.map(r => rowsOf(r.n))) * S + 2)
const oneIn = (p: number) => Math.round(100 / p)
</script>

<template>
  <div class="fw">
    <div v-for="r in runs" :key="r.name" class="fw-run">
      <div class="fw-head">
        <span class="nm" :class="r.cls">{{ r.name }}</span>
        <span class="big">{{ r.pct.toFixed(1) }}%</span>
        <span class="sub">{{ r.k }} of {{ r.n }} ARs · about 1 in {{ oneIn(r.pct) }}</span>
      </div>
      <svg :viewBox="`0 0 ${COLS * S} ${H}`" class="fw-svg" role="img"
        :aria-label="`${r.name}: ${r.k} of ${r.n} ARs with intense frontogenesis`">
        <circle v-for="i in r.n" :key="i" :cx="((i - 1) % COLS) * S + S / 2" :cy="Math.floor((i - 1) / COLS) * S + S / 2" :r="RAD"
          :class="['dt', i <= r.k && shown ? r.cls : 'off']" :style="{ transitionDelay: (i <= r.k ? i * 12 : 0) + 'ms' }">
          <title v-if="i <= r.k">{{ r.name }}: intense-front AR</title>
        </circle>
      </svg>
    </div>
  </div>
</template>

<style scoped>
.fw { display: grid; grid-template-columns: repeat(3, 1fr); gap: 1.2rem; }
.fw-head { display: flex; flex-direction: column; margin-bottom: 0.3rem; }
.nm { font-weight: 700; font-size: 0.85rem; padding-left: 0.4rem; border-left: 4px solid; }
.nm.cam { border-color: #222; }
.nm.mse { border-color: #D55E00; }
.nm.amse { border-color: #0072B2; }
.big { font-size: 2rem; font-weight: 700; line-height: 1.1; color: var(--cu-text); }
.sub { font-size: 0.62rem; color: var(--cu-text-muted); }
.fw-svg { width: 100%; height: auto; display: block; }
.dt { transition: fill 0.25s; }
.dt.off { fill: #dcdcdc; }
.dt.cam { fill: #222; }
.dt.mse { fill: #D55E00; }
.dt.amse { fill: #0072B2; }
</style>
