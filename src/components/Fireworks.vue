<script setup>
import { ref, onMounted, onBeforeUnmount } from 'vue'

const canvas = ref(null)
const COLORS = ['#ff4d7e', '#ffd166', '#ff8fb1', '#7afcff', '#c77dff', '#ffffff', '#ff9e3d', '#9dff8a']
const GRAVITY = 0.05
const FRICTION = 0.985
const MAX_PARTICLES = 2200
const ALPHA_LEVELS = 6 // aras kelegapan untuk kumpulan lukisan partikel
const buckets = new Map() // '#rrggbb' + aras → [x0,y0,x1,y1, ...]

let ctx, w, h
let rockets = []
let particles = []
let raf = 0
let timer = 0
let last = 0
let reduce = false

const rand = (a, b) => a + Math.random() * (b - a)
const pick = (arr) => arr[Math.floor(Math.random() * arr.length)]

function resize() {
  const dpr = Math.min(window.devicePixelRatio || 1, 2)
  w = window.innerWidth
  h = window.innerHeight
  canvas.value.width = w * dpr
  canvas.value.height = h * dpr
  ctx.setTransform(dpr, 0, 0, dpr, 0, 0)
}

/** Lancar satu roket. Tanpa argumen = kedudukan rawak. */
function launch(tx, ty) {
  const targetX = tx ?? rand(w * 0.12, w * 0.88)
  const targetY = ty ?? rand(h * 0.1, h * 0.42)
  const startX = targetX + rand(-80, 80)
  const dx = targetX - startX
  const dy = targetY - h
  const dist = Math.hypot(dx, dy)
  const speed = rand(9, 12)
  rockets.push({
    x: startX,
    y: h,
    vx: (dx / dist) * speed,
    vy: (dy / dist) * speed,
    ty: targetY,
    color: pick(COLORS),
    trail: [],
  })
}

function explode(x, y, color) {
  const heart = Math.random() < 0.35
  // Had jumlah partikel supaya telefon kekal lancar walaupun ditap bertubi-tubi
  const budget = Math.max(24, MAX_PARTICLES - particles.length)
  const count = Math.min(budget, heart ? 90 : Math.floor(rand(70, 120)))
  const power = rand(3.5, 6)
  const second = Math.random() < 0.4 ? pick(COLORS) : color

  for (let i = 0; i < count; i++) {
    let vx, vy
    if (heart) {
      // Bentuk hati (parametric heart)
      const t = (i / count) * Math.PI * 2
      vx = 16 * Math.sin(t) ** 3
      vy = -(13 * Math.cos(t) - 5 * Math.cos(2 * t) - 2 * Math.cos(3 * t) - Math.cos(4 * t))
      vx *= power / 16
      vy *= power / 16
    } else {
      const a = Math.random() * Math.PI * 2
      const s = Math.random() ** 0.5 * power
      vx = Math.cos(a) * s
      vy = Math.sin(a) * s
    }
    particles.push({
      x,
      y,
      px: x,
      py: y,
      vx,
      vy,
      alpha: 1,
      decay: rand(0.008, 0.016),
      size: rand(1.2, 2.4),
      color: i % 2 ? color : second,
      flicker: Math.random() < 0.3,
    })
  }
}

function frame(now) {
  const dt = Math.min((now - last) / 16.67, 3) || 1
  last = now

  // Pudarkan frame lama supaya ada kesan ekor (canvas kekal lut sinar)
  ctx.globalCompositeOperation = 'destination-out'
  ctx.fillStyle = 'rgba(0,0,0,0.2)'
  ctx.fillRect(0, 0, w, h)
  ctx.globalCompositeOperation = 'lighter'

  for (let i = rockets.length - 1; i >= 0; i--) {
    const r = rockets[i]
    r.trail.push({ x: r.x, y: r.y })
    if (r.trail.length > 8) r.trail.shift()
    r.x += r.vx * dt
    r.y += r.vy * dt

    ctx.beginPath()
    ctx.moveTo(r.trail[0].x, r.trail[0].y)
    ctx.lineTo(r.x, r.y)
    ctx.strokeStyle = r.color
    ctx.lineWidth = 2
    ctx.lineCap = 'round'
    ctx.stroke()

    if (r.y <= r.ty) {
      explode(r.x, r.y, r.color)
      rockets.splice(i, 1)
    }
  }

  // Partikel dikumpul ikut (warna, aras kelegapan) dan dilukis satu stroke() bagi setiap kumpulan.
  // ~30 panggilan lukis setiap frame, bukan satu bagi setiap partikel (boleh sampai 2000).
  const fr = FRICTION ** dt
  for (const seg of buckets.values()) seg.length = 0
  for (let i = particles.length - 1; i >= 0; i--) {
    const p = particles[i]
    p.px = p.x
    p.py = p.y
    p.vx *= fr
    p.vy = p.vy * fr + GRAVITY * dt
    p.x += p.vx * dt
    p.y += p.vy * dt
    p.alpha -= p.decay * dt

    if (p.alpha <= 0) {
      // Buang tanpa anjak array (susunan tak penting)
      particles[i] = particles[particles.length - 1]
      particles.pop()
      continue
    }

    const a = p.flicker && Math.random() < 0.3 ? p.alpha * 0.3 : p.alpha
    const key = p.color + ((a * ALPHA_LEVELS) | 0)
    let seg = buckets.get(key)
    if (!seg) buckets.set(key, (seg = []))
    seg.push(p.px, p.py, p.x, p.y)
  }

  ctx.lineWidth = 1.8
  for (const [key, seg] of buckets) {
    if (!seg.length) continue
    ctx.globalAlpha = (Number(key.slice(7)) + 0.5) / ALPHA_LEVELS
    ctx.strokeStyle = key.slice(0, 7)
    ctx.beginPath()
    for (let j = 0; j < seg.length; j += 4) {
      ctx.moveTo(seg[j], seg[j + 1])
      ctx.lineTo(seg[j + 2], seg[j + 3])
    }
    ctx.stroke()
  }
  ctx.globalAlpha = 1

  raf = requestAnimationFrame(frame)
}

function autoLaunch() {
  // Jangan tambah roket kalau frame tersekat (telefon lambat / tab di latar), elak "letupan serentak"
  if (!document.hidden && rockets.length < 4) {
    launch()
    if (!reduce && Math.random() < 0.3) launch()
  }
  timer = setTimeout(autoLaunch, reduce ? 2500 : rand(450, 1100))
}

onMounted(() => {
  reduce = window.matchMedia('(prefers-reduced-motion: reduce)').matches
  ctx = canvas.value.getContext('2d')
  resize()
  window.addEventListener('resize', resize)

  // Pembukaan: 3 roket serentak
  launch(w * 0.25, h * 0.25)
  launch(w * 0.5, h * 0.15)
  launch(w * 0.75, h * 0.25)

  last = performance.now()
  raf = requestAnimationFrame(frame)
  timer = setTimeout(autoLaunch, 900)
})

onBeforeUnmount(() => {
  cancelAnimationFrame(raf)
  clearTimeout(timer)
  window.removeEventListener('resize', resize)
})

defineExpose({ launch })
</script>

<template>
  <canvas ref="canvas" class="fw" aria-hidden="true" />
</template>

<style scoped>
.fw {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  pointer-events: none;
}
</style>
