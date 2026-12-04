<script setup lang="ts">
// Why MSE rewards a smoother prediction, and why AMSE does not.
// One wavenumber, target amplitude 1, predicted amplitude a, coherence rho between prediction and target.
//   MSE  = (a - 1)^2 + 2 a (1 - rho)         = a^2 + 1 - 2 a rho      -> minimum at a = rho (damped)
//   AMSE = (a - 1)^2 + 2 max(a^2, 1) (1 - rho)                         -> minimum at a = 1
// AMSE is the per-wavenumber form of Subich et al. (2025): (sqrt(Pp) - sqrt(Pt))^2 + 2 max(Pp, Pt) (1 - coherence).
import { computed, ref } from 'vue'

const rho = ref(0.5)

const W = 400, H = 250, L = 46, R = 12, T = 12, B = 40
const AMAX = 1.6, YMAX = 2.4
const xs = (a: number) => L + (a / AMAX) * (W - L - R)
const ys = (v: number) => T + (1 - Math.min(v, YMAX * 1.2) / YMAX) * (H - T - B)
const mse = (a: number) => a * a + 1 - 2 * a * rho.value
const amse = (a: number) => (a - 1) ** 2 + 2 * Math.max(a * a, 1) * (1 - rho.value)
const path = (f: (a: number) => number) => {
  let d = ''
  for (let i = 0; i <= 160; i++) { const a = (i / 160) * AMAX; d += (i ? 'L' : 'M') + xs(a).toFixed(1) + ',' + ys(f(a)).toFixed(1) }
  return d
}
const mPath = computed(() => path(mse))
const aPath = computed(() => path(amse))
const aMse = computed(() => rho.value)
const xTicks = [0, 0.5, 1, 1.5]
const yTicks = [0, 1, 2]

// Wave panel: prediction with phase error phi (cos phi = rho) at each loss's optimal amplitude.
const WW = 330, WH = 250
const phi = computed(() => Math.acos(Math.max(-1, Math.min(1, rho.value))))
const wave = (amp: number, shift: number, y0: number) => {
  let d = ''
  for (let i = 0; i <= 120; i++) {
    const x = (i / 120) * 4 * Math.PI
    d += (i ? 'L' : 'M') + (10 + (x / (4 * Math.PI)) * (WW - 20)).toFixed(1) + ',' + (y0 - 30 * amp * Math.sin(x - shift)).toFixed(1)
  }
  return d
}
const hover = ref<null | { a: number }>(null)
function onMove(e: MouseEvent) {
  const svg = e.currentTarget as SVGSVGElement
  const r = svg.getBoundingClientRect()
  const px = ((e.clientX - r.left) / r.width) * W
  const a = ((px - L) / (W - L - R)) * AMAX
  hover.value = a >= 0 && a <= AMAX ? { a } : null
}
</script>

<template>
  <div class="lx">
    <div class="lx-left">
      <svg :viewBox="`0 0 ${W} ${H}`" class="lx-svg" @mousemove="onMove" @mouseleave="hover = null" role="img"
        aria-label="Loss against predicted amplitude for MSE and AMSE">
        <defs><clipPath id="lx-clip"><rect :x="L" :y="T" :width="W - L - R" :height="H - T - B" /></clipPath></defs>
        <g class="grid">
          <line v-for="v in yTicks" :key="'y' + v" :x1="L" :x2="W - R" :y1="ys(v)" :y2="ys(v)" />
        </g>
        <line class="ref" :x1="xs(1)" :x2="xs(1)" :y1="T" :y2="H - B" />
        <text class="reflab" :x="xs(1) + 4" :y="T + 10">amplitude of the truth</text>
        <g clip-path="url(#lx-clip)">
          <path :d="mPath" class="ln mse" />
          <path :d="aPath" class="ln amse" />
        </g>
        <circle :cx="xs(aMse)" :cy="ys(mse(aMse))" r="6" class="dot mse" />
        <circle :cx="xs(1)" :cy="ys(amse(1))" r="6" class="dot amse" />
        <text class="dl mse" :x="xs(aMse)" :y="ys(mse(aMse)) + 20" text-anchor="middle">MSE minimum</text>
        <text class="dl amse" :x="xs(1) + 9" :y="ys(amse(1)) - 9">AMSE minimum</text>
        <g class="axis">
          <line :x1="L" :x2="W - R" :y1="H - B" :y2="H - B" />
          <text v-for="v in xTicks" :key="'xt' + v" :x="xs(v)" :y="H - B + 15" text-anchor="middle">{{ v }}</text>
          <text v-for="v in yTicks" :key="'yt' + v" :x="L - 6" :y="ys(v) + 4" text-anchor="end">{{ v }}</text>
          <text :x="(L + W - R) / 2" :y="H - 4" text-anchor="middle" class="ttl">predicted amplitude ÷ true amplitude</text>
          <text :x="12" :y="(T + H - B) / 2" text-anchor="middle" class="ttl" :transform="`rotate(-90 12 ${(T + H - B) / 2})`">loss</text>
        </g>
        <g v-if="hover">
          <line class="cross" :x1="xs(hover.a)" :x2="xs(hover.a)" :y1="T" :y2="H - B" />
          <rect :x="Math.min(xs(hover.a) + 6, W - 128)" :y="T + 16" width="120" height="44" rx="4" class="tip" />
          <text :x="Math.min(xs(hover.a) + 12, W - 122)" :y="T + 31" class="tiptxt">amplitude {{ hover.a.toFixed(2) }}</text>
          <text :x="Math.min(xs(hover.a) + 12, W - 122)" :y="T + 45" class="tiptxt">MSE {{ mse(hover.a).toFixed(2) }}</text>
          <text :x="Math.min(xs(hover.a) + 12, W - 122)" :y="T + 57" class="tiptxt">AMSE {{ amse(hover.a).toFixed(2) }}</text>
        </g>
      </svg>
      <label class="lx-slider">
        <span>Predictability at this scale (coherence) <b>{{ rho.toFixed(2) }}</b></span>
        <input type="range" min="0" max="1" step="0.01" v-model.number="rho" />
        <span class="ends"><em>small scales, day 10</em><em>large scales, 6 h</em></span>
      </label>
    </div>
    <div class="lx-right">
      <svg :viewBox="`0 0 ${WW} ${WH}`" class="lx-svg" role="img" aria-label="Truth and the best prediction under each loss">
        <text x="10" y="16" class="wt">Truth</text>
        <path :d="wave(1, 0, 60)" class="ln truth" />
        <path :d="wave(1, 0, 135)" class="ln ghost" />
        <path :d="wave(aMse, phi, 135)" class="ln mse" />
        <text x="10" y="95" class="wt mse-t">Best MSE prediction: amplitude {{ aMse.toFixed(2) }}</text>
        <path :d="wave(1, 0, 210)" class="ln ghost" />
        <path :d="wave(1, phi, 210)" class="ln amse" />
        <text x="10" y="170" class="wt amse-t">Best AMSE prediction: amplitude 1.00</text>
      </svg>
      <div class="lx-stat">
        <div><b>{{ Math.round(aMse * aMse * 100) }}%</b><span>energy kept at this scale, MSE</span></div>
        <div><b>100%</b><span>energy kept, AMSE</span></div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.lx { display: grid; grid-template-columns: 1.2fr 1fr; gap: 1.2rem; align-items: start; font-size: 0.7rem; }
.lx-svg { width: 100%; height: auto; display: block; }
.grid line { stroke: #e6e6e6; stroke-width: 1; }
.axis line { stroke: #888; }
.axis text { fill: var(--cu-text-muted); font-size: 10px; }
.axis .ttl { fill: var(--cu-text); font-size: 11px; }
.ref { stroke: #222; stroke-dasharray: 3 3; stroke-width: 1; }
.reflab { font-size: 10px; fill: var(--cu-text-muted); }
.ln { fill: none; stroke-width: 2.5; }
.ln.mse { stroke: #D55E00; }
.ln.amse { stroke: #0072B2; }
.ln.truth { stroke: #222; }
.ln.ghost { stroke: #222; stroke-width: 1; stroke-dasharray: 3 3; opacity: 0.6; }
.dot { stroke: white; stroke-width: 2; transition: cx 0.15s, cy 0.15s; }
.dot.mse { fill: #D55E00; }
.dot.amse { fill: #0072B2; }
.dl { font-size: 11px; font-weight: 700; fill: var(--cu-text); }
.wt { font-size: 12px; fill: var(--cu-text); font-weight: 600; }
.cross { stroke: #999; stroke-width: 1; }
.tip { fill: white; stroke: #bbb; }
.tiptxt { font-size: 10px; fill: var(--cu-text); }
.lx-slider { display: flex; flex-direction: column; gap: 0.15rem; margin-top: 0.4rem; }
.lx-slider input { width: 100%; accent-color: var(--cu-gold); }
.lx-slider .ends { display: flex; justify-content: space-between; color: var(--cu-text-muted); }
.lx-slider em { font-style: normal; }
.lx-stat { display: grid; grid-template-columns: 1fr 1fr; gap: 0.6rem; margin-top: 0.4rem; }
.lx-stat > div { border-top: 4px solid var(--cu-gold); background: #FAF8F2; padding: 0.4rem 0.6rem; display: flex; flex-direction: column; }
.lx-stat b { font-size: 1.5rem; line-height: 1.1; color: var(--cu-text); }
.lx-stat > div:first-child { border-top-color: #D55E00; }
.lx-stat > div:last-child { border-top-color: #0072B2; }
.lx-stat span { color: var(--cu-text-muted); }
</style>
