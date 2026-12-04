<script setup lang="ts">
// Percent difference from CAM6 under MSE and AMSE training.
// Values read from the bar chart on slide 10 of AGU_2026_AR_AMSE_talk_chapman_fin.pptx (public/agu-ar/deficits.png).
// Click 1 moves each row from its MSE value to its AMSE value.
import { computed, ref } from 'vue'
import { useSlideContext } from '@slidev/client'

const { $clicks } = useSlideContext()
const showAmse = computed(() => $clicks.value >= 1)

const groups = [
  { name: 'Small scales', rows: [
    { label: 'Kinetic energy, 300 hPa (k ≥ 10)', mse: -29, amse: -13 },
    { label: 'Kinetic energy, 850 hPa (k ≥ 10)', mse: -16, amse: -7 },
  ] },
  { name: 'AR frontogenesis, 850 hPa', rows: [
    { label: 'Tail', mse: -26, amse: -9 },
    { label: 'Middle', mse: -24, amse: -8 },
    { label: 'Head', mse: -26, amse: -18, residual: true },
    { label: 'Front |∇θ|, 500 hPa, middle', mse: -23, amse: -13, residual: true },
  ] },
  { name: 'Cool-season rain and storms', rows: [
    { label: 'AR rain, wettest 5%, 90th pct storm', mse: -12, amse: -7 },
    { label: 'Same, 99th pct storm', mse: -13, amse: -3 },
    { label: 'Bomb cyclones (NH)', mse: -17, amse: -9 },
  ] },
]

const XMIN = -32, XMAX = 2
const W = 280, LBL = 0, PADR = 22
const x = (v: number) => LBL + ((v - XMIN) / (XMAX - XMIN)) * (W - LBL - PADR)
const ticks = [-30, -20, -10, 0]
const hover = ref<string | null>(null)
</script>

<template>
  <div class="dd">
    <div class="dd-legend">
      <span><i class="k mse" />MSE</span>
      <span :class="{ dim: !showAmse }"><i class="k amse" />AMSE</span>
      <span class="ax-note">difference from CAM6 (%)</span>
    </div>
    <div class="dd-axis-row">
      <div />
      <svg :viewBox="`0 0 ${W} 16`" class="dd-svg" aria-hidden="true">
        <text v-for="t in ticks" :key="t" :x="x(t)" y="12" text-anchor="middle" class="tk">{{ t }}</text>
      </svg>
    </div>
    <template v-for="g in groups" :key="g.name">
      <div class="dd-group">{{ g.name }}</div>
      <div v-for="r in g.rows" :key="r.label" class="dd-row" :class="{ res: r.residual && showAmse, hov: hover === r.label }"
        @mouseenter="hover = r.label" @mouseleave="hover = null">
        <div class="dd-label">{{ r.label }}</div>
        <svg :viewBox="`0 0 ${W} 26`" class="dd-svg" role="img"
          :aria-label="`${r.label}: MSE ${r.mse} percent, AMSE ${r.amse} percent`">
          <line v-for="t in ticks" :key="t" :x1="x(t)" :x2="x(t)" y1="0" y2="26" :class="t === 0 ? 'zero' : 'gl'" />
          <line :x1="x(r.mse)" :x2="showAmse ? x(r.amse) - 7 : x(r.mse)" y1="13" y2="13" class="conn" />
          <circle :cx="x(r.mse)" cy="13" r="6" class="d mse" />
          <circle :cx="showAmse ? x(r.amse) : x(r.mse)" cy="13" r="6" class="d amse" :style="{ opacity: showAmse ? 1 : 0 }" />
          <text :x="x(r.mse) - 10" y="17" text-anchor="end" class="v">{{ r.mse }}%</text>
          <text v-if="showAmse" :x="x(r.amse) + 10" y="17" class="v fade">{{ r.amse }}%</text>
        </svg>
      </div>
    </template>
  </div>
</template>

<style scoped>
.dd { font-size: 0.78rem; }
.dd-legend { display: flex; gap: 1rem; align-items: center; margin-bottom: 0.1rem; color: var(--cu-text); }
.dd-legend .dim { opacity: 0.3; transition: opacity 0.4s; }
.dd-legend .ax-note { margin-left: auto; color: var(--cu-text-muted); }
.k { display: inline-block; width: 10px; height: 10px; border-radius: 50%; margin-right: 0.3rem; vertical-align: -1px; }
.k.mse { background: #D55E00; }
.k.amse { background: #0072B2; }
.dd-axis-row, .dd-row { display: grid; grid-template-columns: 14.5rem 1fr; align-items: center; }
.dd-group { font-weight: 700; color: var(--cu-text-muted); margin-top: 0.5rem; border-bottom: 1px solid #e6e6e6; text-transform: uppercase; letter-spacing: 0.03em; font-size: 0.64rem; }
.dd-row { border-radius: 3px; transition: background 0.3s; }
.dd-row.hov { background: #F3F0E9; }
.dd-row.res .dd-label { font-weight: 700; }
.dd-row.res { background: #FBF3DF; }
.dd-label { padding-left: 0.3rem; color: var(--cu-text); }
.dd-svg { width: 100%; height: auto; display: block; overflow: visible; }
.gl { stroke: #eee; }
.zero { stroke: #222; stroke-width: 1.5; }
.conn { stroke: #9aa; stroke-width: 2; transition: x2 0.8s cubic-bezier(0.34, 1.2, 0.64, 1); }
.d { stroke: white; stroke-width: 2; }
.d.mse { fill: #D55E00; }
.d.amse { fill: #0072B2; transition: cx 0.8s cubic-bezier(0.34, 1.2, 0.64, 1), opacity 0.3s; }
.v { font-size: 10px; fill: var(--cu-text); paint-order: stroke; stroke: white; stroke-width: 3px; }
.tk { font-size: 9px; fill: var(--cu-text-muted); }
.fade { animation: fadein 0.6s 0.5s both; }
@keyframes fadein { from { opacity: 0 } to { opacity: 1 } }
</style>
