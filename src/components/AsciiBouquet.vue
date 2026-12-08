<script setup>
import { ref, onMounted, onBeforeUnmount } from 'vue'

/*
 * Jambangan ros ASCII bertekstur tinggi.
 * 1. Setiap frame, jambangan dilukis sebagai bentuk biasa pada canvas tersembunyi.
 *    Setiap sel huruf diwakili oleh 3x3 pixel (supersample) supaya struktur dalam sel boleh dibaca.
 * 2. Setiap sel ditukar kepada satu huruf:
 *    - ada tepi / urat dalam sel  → huruf berarah  | / - \  ikut arah garisan (rupa "berserat")
 *    - kawasan rata               → huruf dari ramp ~40 aras ikut terang-gelap + sedikit grain
 * Koordinat jambangan guna ruang maya 800 x 1000 (lebar x tinggi).
 */

const wrap = ref(null)
const canvas = ref(null)

const VW = 800
const VH = 1000
const BUNDLE = { x: 400, y: 880 } // titik batang-batang bertemu (tempat reben)
// Huruf disusun ikut ketebalan "dakwat": nipis → tebal. Banyak aras = tekstur halus.
const RAMP = ':-=+*icvunxzrsoeaqpdbkhXYUJCZOQ0mw#MW&8%B@'
const SS = 3 // supersample: 3x3 pixel bagi setiap sel huruf (tajam; kos kecil sebab ros guna gambar cache)
const EDGE = 0.34 // beza terang minimum untuk dikira "tepi"
const BG_TINT = 0.28 // kekuatan tona warna di belakang setiap huruf (0 = huruf sahaja)
const ROSE_R = 92 // jejari kepala ros (unit maya)
const FPS_ANIM = 30
const FPS_IDLE = 15

// Warna ros: color = utama, deep = pangkal kelopak, light = tepi kelopak yang bergulung
const PALETTE = {
  red: { color: '#d8132c', deep: '#5e0410', light: '#ff7070' },
  crimson: { color: '#a00d2a', deep: '#38000a', light: '#e84a62' },
  pink: { color: '#ff6f9a', deep: '#a01a4c', light: '#ffc8d8' },
  blush: { color: '#ffbfcf', deep: '#d86888', light: '#fff2f6' },
  white: { color: '#fff1ec', deep: '#d8aaa2', light: '#ffffff' },
  peach: { color: '#ffaf86', deep: '#c85834', light: '#ffe4d2' },
  coral: { color: '#ff6e56', deep: '#a82a1a', light: '#ffbca6' },
  yellow: { color: '#ffd64a', deep: '#c87800', light: '#fff4b8' },
  bud: { color: '#9fd07a', deep: '#2f7a32', light: '#d8f5b8' },
}

// Kubah jambangan: [y, senarai x] setiap baris. Ros bertindih supaya tiada ruang kosong.
const ROWS = [
  [140, [330, 480]],
  [245, [200, 360, 520, 645]],
  [360, [125, 285, 445, 605, 720]],
  [485, [170, 335, 500, 660]],
  [605, [105, 270, 435, 600, 730]],
  [725, [195, 400, 610]],
]
const COLOR_CYCLE = ['red', 'pink', 'white', 'crimson', 'blush', 'peach', 'red', 'coral', 'pink', 'yellow', 'crimson', 'blush']

// Kedudukan rawak tetap (sama setiap kali load), supaya jambangan tak nampak macam grid
const jitter = (i, amp) => (((i * 9301 + 49297) % 233280) / 233280 - 0.5) * 2 * amp

const HEADS = ROWS.flatMap(([y, xs], r) =>
  xs.map((x, k) => {
    const i = r * 6 + k
    return {
      x: x + jitter(i, 16),
      y: y + jitter(i + 7, 14),
      size: 0.92 + Math.abs(jitter(i + 3, 0.2)) + (r >= 2 && r <= 4 ? 0.06 : 0),
      rot: jitter(i + 11, Math.PI),
      tilt: 0.8 + Math.abs(jitter(i + 5, 0.1)),
      c: COLOR_CYCLE[(r * 3 + k * 5) % COLOR_CYCLE.length],
    }
  }),
)

// Kuntum ros yang belum mekar, menjulur keluar di tepi kubah
const BUDS = [
  { x: 250, y: 110, rot: -0.6, c: 'red' },
  { x: 565, y: 100, rot: 0.55, c: 'pink' },
  { x: 410, y: 55, rot: 0.05, c: 'crimson' },
  { x: 55, y: 310, rot: -1.15, c: 'blush' },
  { x: 755, y: 270, rot: 1.1, c: 'red' },
  { x: 35, y: 510, rot: -1.45, c: 'pink' },
  { x: 770, y: 480, rot: 1.4, c: 'crimson' },
].map((b) => ({ ...b, size: 1, tilt: 1, bud: true }))

const hexToRgb = (h) => [1, 3, 5].map((i) => parseInt(h.slice(i, i + 2), 16))
const mixRgb = (a, b, k) => `rgb(${(a[0] + (b[0] - a[0]) * k) | 0},${(a[1] + (b[1] - a[1]) * k) | 0},${(a[2] + (b[2] - a[2]) * k) | 0})`
const toRgb = (p) => ({ color: hexToRgb(p.color), deep: hexToRgb(p.deep), light: hexToRgb(p.light) })
const BUD_RGB = toRgb(PALETTE.bud)

const STAGGER = 0.065
const BUD_HOLD = 0.45 // saat kuntum "mengembang" sebelum pecah mekar

// Disusun dari belakang (atas) ke depan (bawah) supaya yang bawah dilukis di atas
const ALL = [...BUDS, ...HEADS].sort((a, b) => a.y - b.y)
// Urutan tumbuh: dari tengah ke luar, macam gelombang
;[...ALL]
  .sort((a, b) => Math.abs(a.x - 400) - Math.abs(b.x - 400) || b.y - a.y)
  .forEach((f, rank) => (f.rank = rank))

const ROSES = ALL.map((f, i) => {
  const stemStart = 0.3 + f.rank * STAGGER
  // Batang lebih panjang ambil masa lebih lama, supaya kelajuan tumbuh nampak sekata
  const stemEnd = stemStart + 0.7 + Math.hypot(f.x - BUNDLE.x, VH - f.y) / 900
  return {
    ...f,
    ...PALETTE[f.c],
    rgb: toRgb(PALETTE[f.c]),
    phase: i * 1.37,
    stemStart,
    stemEnd,
    bloomStart: stemEnd + BUD_HOLD,
  }
})

// 3 lapis kelopak: luar → dalam. delay = lewat berapa saat lapisan ini mula terbuka
const LAYERS = [
  { n: 5, scale: 1.0, w: 0.8, off: 0, delay: 0 },
  { n: 5, scale: 0.76, w: 0.82, off: 36, delay: 0.25 },
  { n: 4, scale: 0.53, w: 0.88, off: 14, delay: 0.5 },
]

// Daun ros di sekeliling kubah (menghala keluar dari tengah), dan beberapa di bawah dekat reben
const LEAVES = [
  ...Array.from({ length: 14 }, (_, i) => {
    const a = Math.PI + (i / 13) * Math.PI * 1.0 + jitter(i + 31, 0.08) // separuh atas + tepi
    return {
      x: 400 + Math.cos(a) * 345,
      y: 470 + Math.sin(a) * 400,
      dir: a,
      len: 95 + Math.abs(jitter(i + 41, 25)),
      d: 0.9 + Math.abs(Math.cos(a)) * 1.2,
      back: true,
    }
  }),
  { x: 360, y: 845, dir: Math.PI * 0.82, len: 120, d: 0.4 },
  { x: 440, y: 845, dir: Math.PI * 0.18, len: 120, d: 0.45 },
  { x: 330, y: 800, dir: Math.PI * 1.0, len: 110, d: 0.6 },
  { x: 470, y: 800, dir: 0, len: 110, d: 0.65 },
]

// Bunga kecil putih (baby's breath) untuk isi celah antara ros
const FILLERS = Array.from({ length: 80 }, (_, i) => {
  const a = jitter(i + 101, Math.PI * 0.62) - Math.PI / 2
  const r = 170 + Math.abs(jitter(i + 57, 270))
  return { x: 400 + Math.cos(a) * r * 1.05, y: 470 + Math.sin(a) * r * 1.05, r: 4 + Math.abs(jitter(i + 13, 3)) }
})

// Kilauan kecil di sekeliling jambangan (kedudukan tetap supaya tak melompat bila resize)
const SPARKLES = Array.from({ length: 46 }, (_, i) => ({
  x: 40 + ((i * 137) % 720),
  y: 40 + ((i * 251) % 780),
  phase: i * 1.7,
  speed: 1.2 + (i % 5) * 0.35,
}))

// Grain tetap (bukan rawak setiap frame) supaya kawasan rata pun ada tekstur
const GRAIN = Float32Array.from({ length: 4096 }, (_, i) => jitter(i * 7 + 3, 0.07))

const clamp01 = (v) => Math.max(0, Math.min(1, v))
const easeOut = (v) => 1 - (1 - v) ** 3
const easeOutBack = (v) => 1 + 2.2 * (v - 1) ** 3 + 1.2 * (v - 1) ** 2
const progress = (t, start, dur) => clamp01((t - start) / dur)

let ctx, off, octx
let W = 0
let H = 0
let cellW = 0
let cellH = 0
let cols = 0
let rows = 0
let raf = 0
let startTime = 0
let lastDraw = 0
let renderMs = 0 // purata masa lukis satu frame (untuk kadar frame adaptif)
let reduce = false
let ro
let born = null // masa (saat) setiap sel mula muncul, untuk kesan "decode"
const DECODE_SEC = 0.25
const DECODE_WHITE = 0.55 // berapa putih kilauan sel baru (0-1)

// ---------- Lukisan bentuk (pada canvas tersembunyi) ----------

// Bayang 3D: satu sisi gelap, satu sisi berkilat
function shadeGradient(c, w) {
  const g = c.createLinearGradient(-w, 0, w, 0)
  g.addColorStop(0, 'rgba(0,0,0,0.25)')
  g.addColorStop(0.45, 'rgba(0,0,0,0)')
  g.addColorStop(0.75, 'rgba(255,255,255,0.18)')
  g.addColorStop(1, 'rgba(0,0,0,0.15)')
  return g
}

// Isi bayang terus pada bentuk (tanpa clip, yang mahal) — boleh guna semula gradien sedia ada
function shade(c, path, w, len, g = shadeGradient(c, w)) {
  c.fillStyle = g
  c.fill(path)
}

// Kedudukan kepala bunga; selepas mekar setiap kepala beralun sendiri ditiup angin
function headPos(f, t, swayIn) {
  if (swayIn <= 0) return { x: f.x, y: f.y }
  return {
    x: f.x + Math.sin(t * 0.9 + f.phase) * 6 * swayIn,
    y: f.y + Math.cos(t * 0.7 + f.phase) * 3 * swayIn,
  }
}

function stemPoint(head, wobble, t) {
  const p0x = BUNDLE.x + (head.x - BUNDLE.x) * 0.04
  const p0y = VH
  const p1x = BUNDLE.x + (head.x - BUNDLE.x) * 0.12 + wobble
  const p1y = BUNDLE.y - 60
  const a = (1 - t) ** 2
  const b = 2 * (1 - t) * t
  const c = t * t
  return { x: a * p0x + b * p1x + c * head.x, y: a * p0y + b * p1y + c * head.y }
}

function drawStem(c, f, head, t) {
  const p = easeOut(progress(t, f.stemStart, f.stemEnd - f.stemStart))
  if (p <= 0) return
  // Batang meliuk sedikit semasa tumbuh, kemudian lurus
  const wobble = Math.sin(t * 5 + f.phase) * (1 - p) * 16
  c.beginPath()
  const steps = 24
  for (let i = 0; i <= steps; i++) {
    const pt = stemPoint(head, wobble, (i / steps) * p)
    i ? c.lineTo(pt.x, pt.y) : c.moveTo(pt.x, pt.y)
  }
  c.strokeStyle = '#2c7f38'
  c.lineWidth = 9
  c.lineCap = 'round'
  c.stroke()
  c.strokeStyle = 'rgba(170,240,150,0.35)' // kilat pada batang
  c.lineWidth = 3
  c.stroke()

  // Hujung batang bercahaya semasa sedang tumbuh
  if (p < 1) {
    const tip = stemPoint(head, wobble, p)
    c.fillStyle = '#eaffc8'
    c.beginPath()
    c.arc(tip.x, tip.y, 8, 0, Math.PI * 2)
    c.fill()
  }
}

// Daun ros: bujur tirus dengan tepi bergerigi, urat tengah & urat sisi
function drawLeaf(c, leaf, t, pos = leaf) {
  const p = progress(t, leaf.d, 1.1)
  if (p <= 0) return
  const len = leaf.len * easeOutBack(p)
  const w = len * 0.34
  c.save()
  c.translate(pos.x, pos.y)
  // Daun menghala ke arah "dir"; mula terlipat sedikit kemudian terbuka
  c.rotate(leaf.dir + Math.PI / 2 - (1 - p) * 0.5)

  const path = new Path2D()
  const N = 14
  path.moveTo(0, 0)
  for (let i = 1; i <= N; i++) {
    const s = i / N
    const ww = w * Math.sin(Math.PI * s) ** 0.8 * (i % 2 ? 0.86 : 1) // gerigi
    path.lineTo(ww, -len * s)
  }
  for (let i = N - 1; i >= 1; i--) {
    const s = i / N
    const ww = w * Math.sin(Math.PI * s) ** 0.8 * (i % 2 ? 0.86 : 1)
    path.lineTo(-ww, -len * s)
  }
  path.closePath()

  const g = c.createLinearGradient(0, 0, 0, -len)
  g.addColorStop(0, '#1a5e26')
  g.addColorStop(1, '#5cbf52')
  c.fillStyle = g
  c.fill(path)
  shade(c, path, w, len)

  // Urat
  c.strokeStyle = 'rgba(200,255,180,0.5)'
  c.lineWidth = 2.5
  c.beginPath()
  c.moveTo(0, 0)
  c.lineTo(0, -len * 0.95)
  for (let j = 1; j <= 4; j++) {
    const yy = -len * (0.15 + j * 0.17)
    c.moveTo(0, yy)
    c.lineTo(w * 0.7, yy - len * 0.12)
    c.moveTo(0, yy)
    c.lineTo(-w * 0.7, yy - len * 0.12)
  }
  c.stroke()

  c.strokeStyle = 'rgba(6,20,8,0.8)'
  c.lineWidth = 2.5
  c.stroke(path)
  c.restore()
}

// Satu kelopak ros: pangkal di (0,0), bahagian atas bulat lebar
function petalPath(r, w) {
  const p = new Path2D()
  p.moveTo(0, 0)
  p.bezierCurveTo(-w * 0.9, -r * 0.15, -w * 1.1, -r * 0.85, -w * 0.38, -r)
  p.quadraticCurveTo(0, -r * 1.08, w * 0.38, -r)
  p.bezierCurveTo(w * 1.1, -r * 0.85, w * 0.9, -r * 0.15, 0, 0)
  return p
}

function petalGradient(c, col, r) {
  const g = c.createRadialGradient(0, 0, 0, 0, 0, r)
  g.addColorStop(0, col.deep)
  g.addColorStop(0.45, col.color)
  g.addColorStop(0.88, col.color)
  g.addColorStop(1, col.light)
  return g
}

// fillG & shadeG dibina sekali bagi setiap lapisan dan dikongsi semua kelopak lapisan itu.
// detail = false semasa kelopak masih bergerak laju: urat & bayang dilangkau (tak nampak pun)
function drawRosePetal(c, col, r, w, fillG, shadeG, detail) {
  const path = petalPath(r, w)
  c.fillStyle = fillG
  c.fill(path)

  if (detail) {
    shade(c, path, w, r, shadeG)
    // Urat halus kelopak (semua dalam kelopak, jadi tak perlu clip)
    c.strokeStyle = 'rgba(0,0,0,0.26)'
    c.lineWidth = 2.6
    c.beginPath()
    for (const f of [-0.5, -0.2, 0.2, 0.5]) {
      c.moveTo(0, -r * 0.08)
      c.quadraticCurveTo(f * w * 1.1, -r * 0.5, f * w * 0.7, -r * 0.92)
    }
    c.stroke()
  }

  // Tepi kelopak yang bergulung: garis cerah di bahagian atas
  c.beginPath()
  c.moveTo(-w * 0.75, -r * 0.82)
  c.quadraticCurveTo(0, -r * 1.12, w * 0.75, -r * 0.82)
  c.strokeStyle = col.light
  c.lineWidth = 3.5
  c.stroke()

  // Garis gelap di tepi supaya setiap kelopak nampak berlapis dalam ASCII
  // (dilukis sekali dalam gambar cache, jadi ketebalan tak menambah kos)
  c.strokeStyle = 'rgba(10,2,8,0.85)'
  c.lineWidth = 4
  c.stroke(path)
}

function drawSepals(c, open, len) {
  c.fillStyle = '#2f8a3a'
  c.strokeStyle = 'rgba(6,20,8,0.8)'
  c.lineWidth = 3
  for (let k = 0; k < 5; k++) {
    c.save()
    c.rotate(((k * 72 + 36) * Math.PI) / 180)
    const l = len * (0.55 + 0.5 * open)
    const w = 11
    const p = new Path2D()
    p.moveTo(-w, 0)
    p.quadraticCurveTo(-w * 0.6, -l * 0.6, 0, -l)
    p.quadraticCurveTo(w * 0.6, -l * 0.6, w, 0)
    p.closePath()
    c.fill(p)
    c.stroke(p)
    c.restore()
  }
}

// Kuntum ros tertutup (bentuk titisan) dengan sepal membalut pangkal
function drawBud(c, f, head, t) {
  if (t < f.stemEnd) return
  const appear = easeOutBack(progress(t, f.stemEnd, 0.45))
  const swell = 1 + 0.12 * easeOut(progress(t, f.bloomStart, 1.2))
  const len = 66
  const w = 26 * swell
  c.save()
  c.translate(head.x, head.y)
  c.rotate(f.rot)
  c.scale(appear, appear)

  const path = new Path2D()
  path.moveTo(0, 0)
  path.bezierCurveTo(-w, -len * 0.25, -w * 0.75, -len * 0.85, 0, -len)
  path.bezierCurveTo(w * 0.75, -len * 0.85, w, -len * 0.25, 0, 0)
  const g = c.createLinearGradient(0, 0, 0, -len)
  g.addColorStop(0, f.deep)
  g.addColorStop(0.5, f.color)
  g.addColorStop(1, f.light)
  c.fillStyle = g
  c.fill(path)
  shade(c, path, w, len)
  // Kelopak yang membalut (garis spiral pada kuntum)
  c.strokeStyle = 'rgba(10,2,8,0.75)'
  c.lineWidth = 2.5
  c.beginPath()
  c.moveTo(-w * 0.7, -len * 0.3)
  c.quadraticCurveTo(w * 0.2, -len * 0.55, w * 0.25, -len * 0.95)
  c.moveTo(w * 0.7, -len * 0.25)
  c.quadraticCurveTo(-w * 0.1, -len * 0.5, -w * 0.3, -len * 0.75)
  c.stroke()
  c.stroke(path)

  // Sepal hijau di pangkal, naik separuh kuntum
  c.fillStyle = '#2f8a3a'
  for (const s of [-1, 0, 1]) {
    c.beginPath()
    c.moveTo(s * w * 0.3, 0)
    c.quadraticCurveTo(s * w * 1.0, -len * 0.3, s * w * 0.55, -len * 0.6)
    c.quadraticCurveTo(s * w * 0.2, -len * 0.3, s * w * 0.3 - 6, 0)
    c.fill()
  }
  c.restore()
}

// ---------- Ros: setiap lapisan kelopak dilukis SEKALI sebagai gambar, kemudian diputar & dibesarkan ----------

// Gambar dalam "ruang ros" (bukan ruang skrin). Dikongsi semua ros yang sama warna.
function localSprite(key, half, drawFn) {
  let sp = spriteCache.get(key)
  if (sp) return sp
  const k = Math.max(SX, SY) * 1.35 // cukup tajam untuk ros paling besar
  const size = Math.ceil(2 * half * k) + 2
  const cv = document.createElement('canvas')
  cv.width = size
  cv.height = size
  const c = cv.getContext('2d')
  const sc = size / (2 * half)
  c.setTransform(sc, 0, 0, sc, size / 2, size / 2)
  drawFn(c)
  sp = { cv, half }
  spriteCache.set(key, sp)
  return sp
}

const blitLocal = (c, sp) => c.drawImage(sp.cv, -sp.half, -sp.half, sp.half * 2, sp.half * 2)

// Satu lapisan kelopak, terbuka penuh
function drawLayerFull(c, col, L) {
  const r = ROSE_R * L.scale
  const w = r * L.w
  const fillG = petalGradient(c, col, r)
  const shadeG = shadeGradient(c, w)
  for (let k = 0; k < L.n; k++) {
    c.save()
    c.rotate(((k * 360) / L.n + L.off) * (Math.PI / 180))
    drawRosePetal(c, col, r, w, fillG, shadeG, true)
    c.restore()
  }
}

// Pusar spiral di tengah ros
const CORE_R = ROSE_R * 0.27
function drawCoreFull(c, col) {
  const cg = c.createRadialGradient(0, 0, 0, 0, 0, CORE_R)
  cg.addColorStop(0, col.deep)
  cg.addColorStop(1, col.color)
  c.fillStyle = cg
  c.beginPath()
  c.arc(0, 0, CORE_R, 0, Math.PI * 2)
  c.fill()
  const turns = Math.PI * 2 * 2.3
  for (const [style, lw, shift] of [
    ['rgba(10,2,8,0.85)', 3.8, 0],
    [col.light, 2.5, 0.35],
  ]) {
    c.beginPath()
    for (let a = 0; a <= turns; a += 0.18) {
      const rr = 2 + (a / turns) * CORE_R
      const x = Math.cos(a + shift) * rr
      const y = Math.sin(a + shift) * rr
      a ? c.lineTo(x, y) : c.moveTo(x, y)
    }
    c.strokeStyle = style
    c.lineWidth = lw
    c.stroke()
  }
}

function drawRose(c, f, head, t) {
  if (f.bud) return drawBud(c, f, head, t)
  if (t < f.stemEnd) return
  const appear = easeOutBack(progress(t, f.stemEnd, 0.4))
  // Kuntum berdenyut sekejap sebelum pecah mekar
  const pulse = 1 + Math.sin(progress(t, f.bloomStart - 0.3, 0.3) * Math.PI) * 0.12
  // Warna bermula hijau kuntum, bertukar ke warna ros semasa mekar (cross-fade dua gambar)
  const budMix = clamp01(1 - (t - f.bloomStart) / 1.0)
  const pal = PALETTE[f.c]
  const bud = PALETTE.bud

  c.save()
  c.translate(head.x, head.y)
  const sc = f.size * appear * pulse
  c.scale(sc, sc * f.tilt)
  c.rotate(f.rot)

  // Sepal terkuak keluar dahulu
  const so = easeOut(progress(t, f.bloomStart - 0.2, 0.8))
  const sep = localSprite('sepal', ROSE_R * 1.1, (s) => drawSepals(s, 1, ROSE_R * 0.95))
  const ss = (0.55 + 0.5 * so) / 1.05
  c.save()
  c.scale(ss, ss)
  blitLocal(c, sep)
  c.restore()

  // Lapisan kelopak: luar dahulu, kemudian dalam. Setiap lapisan berpusar keluar & membesar.
  LAYERS.forEach((L, li) => {
    const o = easeOutBack(progress(t, f.bloomStart + L.delay, 1.6))
    const oc = clamp01(o)
    const half = ROSE_R * L.scale * 1.15
    c.save()
    c.rotate((1 - oc) * 0.9)
    const ls = 0.42 + 0.58 * o
    c.scale(ls, ls)
    if (budMix < 1) blitLocal(c, localSprite(`L${li}:${f.c}`, half, (s) => drawLayerFull(s, pal, L)))
    if (budMix > 0) {
      c.globalAlpha = budMix
      blitLocal(c, localSprite(`L${li}:bud`, half, (s) => drawLayerFull(s, bud, L)))
      c.globalAlpha = 1
    }
    c.restore()
  })

  // Pusar tengah: terungkai (berputar) perlahan semasa mekar
  const coreOpen = clamp01(progress(t, f.bloomStart + 0.6, 1.6))
  c.save()
  c.rotate((1 - coreOpen) * 3 + f.phase)
  const cs = 0.75 + 0.25 * coreOpen
  c.scale(cs, cs)
  const coreHalf = CORE_R * 1.1
  if (budMix < 1) blitLocal(c, localSprite(`core:${f.c}`, coreHalf, (s) => drawCoreFull(s, pal)))
  if (budMix > 0) {
    c.globalAlpha = budMix
    blitLocal(c, localSprite('core:bud', coreHalf, (s) => drawCoreFull(s, bud)))
    c.globalAlpha = 1
  }
  c.restore()

  // Percikan kilauan bila ros habis mekar
  const burst = progress(t, f.bloomStart + 1.2, 1.2)
  if (burst > 0 && burst < 1) {
    c.globalAlpha = 1 - burst
    c.fillStyle = '#ffe6a0'
    for (let k = 0; k < 9; k++) {
      const a = (k * 40 * Math.PI) / 180 + f.phase
      const rr = ROSE_R * (0.4 + 1.0 * easeOut(burst))
      c.beginPath()
      c.arc(Math.sin(a) * rr, -Math.cos(a) * rr, 5, 0, Math.PI * 2)
      c.fill()
    }
    c.globalAlpha = 1
  }
  c.restore()
}

// Reben pink di ikatan jambangan
const RIBBON_POS = { x: BUNDLE.x, y: BUNDLE.y + 20 }
function drawRibbon(c, t, pos = RIBBON_POS) {
  const p = easeOutBack(progress(t, 2.2, 0.9))
  if (p <= 0) return
  c.save()
  c.translate(pos.x, pos.y)
  c.scale(p, p)
  const pink = (y0, y1) => {
    const g = c.createLinearGradient(0, y0, 0, y1)
    g.addColorStop(0, '#ff9ec0')
    g.addColorStop(1, '#d42a64')
    return g
  }
  const outline = 'rgba(30,2,12,0.85)'

  // Ekor reben
  for (const s of [-1, 1]) {
    const tail = new Path2D()
    tail.moveTo(s * 8, 8)
    tail.lineTo(s * 70, 115)
    tail.lineTo(s * 48, 102)
    tail.lineTo(s * 40, 122)
    tail.lineTo(s * -6, 14)
    tail.closePath()
    c.fillStyle = pink(0, 120)
    c.fill(tail)
    shade(c, tail, 60, 120)
    c.strokeStyle = outline
    c.lineWidth = 2.5
    c.stroke(tail)
  }
  // Gelung reben
  for (const s of [-1, 1]) {
    const loop = new Path2D()
    loop.moveTo(0, 0)
    loop.bezierCurveTo(s * 40, -75, s * 125, -45, s * 100, 5)
    loop.bezierCurveTo(s * 85, 42, s * 32, 22, 0, 0)
    c.fillStyle = pink(-60, 40)
    c.fill(loop)
    shade(c, loop, 110, 80)
    c.strokeStyle = outline
    c.lineWidth = 2.5
    c.stroke(loop)
    // lipatan dalam gelung
    c.beginPath()
    c.moveTo(s * 12, -4)
    c.quadraticCurveTo(s * 60, -30, s * 92, 0)
    c.strokeStyle = 'rgba(120,10,50,0.6)'
    c.lineWidth = 3
    c.stroke()
  }
  // Simpulan
  c.beginPath()
  c.ellipse(0, 2, 20, 17, 0, 0, Math.PI * 2)
  c.fillStyle = pink(-16, 18)
  c.fill()
  c.strokeStyle = outline
  c.lineWidth = 2.5
  c.stroke()
  c.restore()
}

function drawFillers(c, t) {
  const p = easeOut(progress(t, 3.4, 1.2))
  if (p <= 0) return
  c.globalAlpha = p
  c.fillStyle = '#f4f0ff'
  for (const f of FILLERS) {
    c.beginPath()
    c.arc(f.x, f.y, f.r * p, 0, Math.PI * 2)
    c.fill()
  }
  c.globalAlpha = 1
}

function drawSparkles(c, t) {
  const fade = clamp01((t - 3) / 1.5)
  if (fade <= 0) return
  for (const s of SPARKLES) {
    const a = Math.max(0, Math.sin(t * s.speed + s.phase)) ** 4 * fade
    if (a < 0.05) continue
    c.globalAlpha = a
    c.fillStyle = '#fff3a0'
    c.beginPath()
    c.arc(s.x, s.y, 4, 0, Math.PI * 2)
    c.fill()
  }
  c.globalAlpha = 1
}

// ---------- Cache gambar: ros/daun/reben yang dah siap animasi dilukis sekali sahaja ----------

let SX = 1 // skala ruang maya → pixel canvas tersembunyi (paksi x)
let SY = 1 // (paksi y; berbeza sebab sel huruf tak segi empat)
let OX = 0
let OY = 0
const spriteCache = new Map()
const ORIGIN = { x: 0, y: 0 }

function getSprite(key, half, drawFn) {
  let sp = spriteCache.get(key)
  if (sp) return sp
  const w = Math.ceil(2 * half * SX) + 2
  const h = Math.ceil(2 * half * SY) + 2
  const cv = document.createElement('canvas')
  cv.width = w
  cv.height = h
  const c = cv.getContext('2d')
  c.setTransform(SX, 0, 0, SY, w / 2, h / 2)
  drawFn(c)
  sp = { cv, cx: w / 2, cy: h / 2 }
  spriteCache.set(key, sp)
  return sp
}

// Tampal gambar cache di titik maya (vx, vy) ikut transform semasa (termasuk alunan angin)
function blitSprite(sp, vx, vy, scale = 1) {
  const p = octx.getTransform().transformPoint(new DOMPoint(vx, vy))
  octx.save()
  octx.setTransform(1, 0, 0, 1, 0, 0)
  const w = sp.cv.width * scale
  const h = sp.cv.height * scale
  octx.drawImage(sp.cv, p.x - sp.cx * scale, p.y - sp.cy * scale, w, h)
  octx.restore()
}

function drawScene(t) {
  octx.setTransform(1, 0, 0, 1, 0, 0)
  octx.clearRect(0, 0, off.width, off.height)
  octx.setTransform(SX, 0, 0, SY, OX, OY)

  // Alun perlahan selepas semua bunga mekar: seluruh jambangan + setiap kepala sendiri
  const swayIn = reduce ? 0 : clamp01((t - 6.5) / 2)
  if (swayIn > 0) {
    octx.translate(BUNDLE.x, VH)
    octx.rotate(Math.sin(t * 0.8) * 0.012 * swayIn)
    octx.translate(-BUNDLE.x, -VH)
  }
  const heads = ROSES.map((f) => headPos(f, t, swayIn))

  const leaf = (lf) => {
    if (t >= lf.d + 1.15) {
      const sp = getSprite(lf, lf.len * 1.15, (c) => drawLeaf(c, lf, lf.d + 5, ORIGIN))
      blitSprite(sp, lf.x, lf.y)
    } else drawLeaf(octx, lf, t)
  }

  for (const lf of LEAVES) if (lf.back) leaf(lf)
  ROSES.forEach((f, i) => drawStem(octx, f, heads[i], t))
  for (const lf of LEAVES) if (!lf.back) leaf(lf)
  drawFillers(octx, t)

  ROSES.forEach((f, i) => {
    const doneAt = f.bloomStart + (f.bud ? 1.3 : 2.5)
    if (t >= doneAt) {
      const sp = getSprite(f, ROSE_R * 1.35 * f.size, (c) => drawRose(c, f, ORIGIN, f.bloomStart + 3))
      // "Bernafas" = skala kecil pada gambar cache (murah)
      const breathe = !reduce && !f.bud ? 1 + Math.sin(t * 1.6 + f.phase) * 0.015 : 1
      blitSprite(sp, heads[i].x, heads[i].y, breathe)
    } else drawRose(octx, f, heads[i], t)
  })

  if (t >= 3.2) {
    const sp = getSprite('ribbon', 140, (c) => drawRibbon(c, 10, ORIGIN))
    blitSprite(sp, RIBBON_POS.x, RIBBON_POS.y)
  } else drawRibbon(octx, t)

  drawSparkles(octx, t)
}

// ---------- Tukar pixel kepada huruf ----------

// Cerahkan warna; fresh (0-1) menolak warna ke arah putih untuk kesan "decode"
const boost = (v, fresh) => Math.min(255, v * 1.45 + (fresh > 0 ? (255 - v) * fresh * DECODE_WHITE : 0))

// Semua huruf yang mungkin: ramp + 4 huruf berarah (tepi)
const GLYPHS = RAMP + '|/-\\'
const EDGE_BASE = RAMP.length

// Indeks huruf berarah ikut arah garisan (tegak lurus dengan arah perubahan terang)
function edgeGlyph(gx, gy) {
  let a = (Math.atan2(gy, gx) * 180) / Math.PI
  if (a < 0) a += 180
  if (a < 22.5 || a >= 157.5) return EDGE_BASE // |
  if (a < 67.5) return EDGE_BASE + 1 // /
  if (a < 112.5) return EDGE_BASE + 2 // -
  return EDGE_BASE + 3 // \
}

// Bentuk setiap huruf dilukis SEKALI dan disimpan sebagai senarai pixel (kedudukan + kelegapan).
// Setiap frame, pixel huruf ditulis terus ke memori (Uint32) dan dihantar ke skrin dengan SATU
// putImageData. Tiada fillText / drawImage per huruf → sangat laju walaupun ada ribuan huruf.
let dprNow = 1
let glyphOffs = [] // [huruf] → Int32Array kedudukan pixel relatif kepada bucu sel
let glyphMask = [] // [huruf] → Uint8Array kelegapan pixel itu
let outImg, out32 // imej skrin penuh
let tintCv, tintCtx, tintImg // tona warna lembut di belakang huruf (1 pixel = 1 sel)

function buildGlyphs() {
  const gw = Math.ceil(cellW * dprNow)
  const gh = Math.ceil(cellH * dprNow)
  const atlas = document.createElement('canvas')
  atlas.width = gw * GLYPHS.length
  atlas.height = gh
  const a = atlas.getContext('2d', { willReadFrequently: true })
  a.font = `bold ${cellH * dprNow}px "Courier New", monospace`
  a.textBaseline = 'top'
  a.fillStyle = '#fff'
  for (let i = 0; i < GLYPHS.length; i++) a.fillText(GLYPHS[i], i * gw, 0)
  const px = a.getImageData(0, 0, atlas.width, gh).data
  const stride = canvas.value.width
  glyphOffs = []
  glyphMask = []
  for (let i = 0; i < GLYPHS.length; i++) {
    const offs = []
    const mask = []
    for (let dy = 0; dy < gh; dy++) {
      for (let dx = 0; dx < gw; dx++) {
        const al = px[(dy * atlas.width + i * gw + dx) * 4 + 3]
        if (al < 16) continue
        offs.push(dy * stride + dx)
        mask.push(al)
      }
    }
    glyphOffs.push(Int32Array.from(offs))
    glyphMask.push(Uint8Array.from(mask))
  }
}

function makeCellCanvas() {
  const cv = document.createElement('canvas')
  cv.width = cols
  cv.height = rows
  const c = cv.getContext('2d')
  return [cv, c, c.createImageData(cols, rows)]
}

// Dev sahaja: buka http://localhost:5170/?raw untuk lihat lukisan asal sebelum ditukar ke huruf
const RAW = import.meta.env.DEV && new URLSearchParams(location.search).has('raw')

function renderAscii(t) {
  drawScene(t)
  ctx.setTransform(1, 0, 0, 1, 0, 0)
  ctx.globalCompositeOperation = 'source-over'
  ctx.clearRect(0, 0, canvas.value.width, canvas.value.height)
  if (RAW) {
    ctx.drawImage(off, 0, 0, canvas.value.width, canvas.value.height)
    return
  }

  const sw = cols * SS
  const d = octx.getImageData(0, 0, sw, rows * SS).data
  const td = tintImg.data
  td.fill(0)
  out32.fill(0)
  const stride = canvas.value.width
  const maxPx = out32.length

  const n = RAMP.length
  const area = SS * SS
  const last = SS - 1
  const shimmer = !reduce && t > 4.5
  const cw = cellW * dprNow
  const chh = cellH * dprNow

  for (let y = 0; y < rows; y++) {
    const py = Math.round(y * chh)
    for (let x = 0; x < cols; x++) {
      // Kumpul pixel sel ini: warna (ikut pixel terang) + terang di setiap sisi (untuk arah tepi)
      let R = 0
      let G = 0
      let B = 0
      let Wt = 0
      let A = 0
      let Ls = 0
      let lt = 0
      let rt = 0
      let tp = 0
      let bt = 0
      for (let sy = 0; sy < SS; sy++) {
        const row = (y * SS + sy) * sw + x * SS
        for (let sx = 0; sx < SS; sx++) {
          const i = (row + sx) * 4
          const a = d[i + 3]
          if (!a) continue
          const L = ((0.299 * d[i] + 0.587 * d[i + 1] + 0.114 * d[i + 2]) * a) / 65025
          const wt = a * (0.1 + L)
          R += d[i] * wt
          G += d[i + 1] * wt
          B += d[i + 2] * wt
          Wt += wt
          A += a
          Ls += L
          if (sx === 0) lt += L
          else if (sx === last) rt += L
          if (sy === 0) tp += L
          else if (sy === last) bt += L
        }
      }
      const aAvg = A / area
      if (aAvg < 30) continue
      const lum = Ls / area
      if (lum < 0.06) continue // sel garis gelap dibiarkan kosong

      const k = y * cols + x
      if (born[k] < 0) born[k] = t
      const fresh = reduce ? 0 : 1 - (t - born[k]) / DECODE_SEC

      let g
      if (fresh > 0) {
        // Kesan "decode": sel baru tunjuk huruf rawak berkilau dulu
        g = (Math.random() * n) | 0
      } else {
        const gx = (rt - lt) / SS
        const gy = (bt - tp) / SS
        if (gx * gx + gy * gy > EDGE * EDGE) {
          g = edgeGlyph(gx, gy)
        } else {
          // Lantai 0.3 supaya kawasan gelap tetap guna huruf yang padat; + grain tetap
          g = Math.floor((0.3 + clamp01(lum + GRAIN[(y * 131 + x * 71) & 4095]) * 0.65) * n)
          if (shimmer && Math.random() < 0.04) g += Math.random() < 0.5 ? -2 : 2
          g = Math.max(0, Math.min(n - 1, g))
        }
      }

      const alpha = Math.min(1, aAvg / 255 + 0.25)
      const r = boost(R / Wt, fresh) | 0
      const gg = boost(G / Wt, fresh) | 0
      const b = boost(B / Wt, fresh) | 0

      // Tulis pixel huruf terus ke memori (format ABGR little-endian)
      const bgr = (b << 16) | (gg << 8) | r
      const a8 = (alpha * 255) | 0
      const base = py * stride + Math.round(x * cw)
      const offs = glyphOffs[g]
      const mask = glyphMask[g]
      for (let m = 0; m < offs.length; m++) {
        const o = base + offs[m]
        if (o < maxPx) out32[o] = ((((mask[m] * a8) >> 8) << 24) | bgr) >>> 0
      }

      // Tona lembut di belakang huruf
      const j = k * 4
      td[j] = r
      td[j + 1] = gg
      td[j + 2] = b
      td[j + 3] = alpha * BG_TINT * Math.min(1, lum * 2.2) * 255
    }
  }

  ctx.putImageData(outImg, 0, 0)
  tintCtx.putImageData(tintImg, 0, 0)
  ctx.imageSmoothingEnabled = false
  ctx.globalCompositeOperation = 'destination-over' // tona di BELAKANG huruf
  ctx.drawImage(tintCv, 0, 0, cols * cw, rows * chh)
  ctx.globalCompositeOperation = 'source-over'
}

function resize() {
  const rect = wrap.value.getBoundingClientRect()
  W = rect.width
  H = rect.height
  dprNow = Math.min(window.devicePixelRatio || 1, 2)
  canvas.value.width = Math.round(W * dprNow)
  canvas.value.height = Math.round(H * dprNow)

  // Huruf kecil = lebih banyak sel = lebih detail. Telefon kecil guna 5px.
  cellH = Math.max(W < 420 ? 5 : 6, Math.min(8, Math.round(H / 110)))
  cellW = cellH * 0.6
  cols = Math.ceil(W / cellW)
  rows = Math.ceil(H / cellH)
  off.width = cols * SS
  off.height = rows * SS
  born = new Float32Array(cols * rows).fill(-1)

  // Muatkan ruang maya 800x1000 ke dalam kotak, berlabuh di tengah bawah.
  // Di telefon (potret) jambangan dibenarkan melimpah sedikit ke tepi supaya penuh selebar skrin.
  const s = Math.min((W * (W < H ? 1.1 : 0.98)) / VW, H / VH)
  SX = (s * SS) / cellW
  SY = (s * SS) / cellH
  OX = (((W - VW * s) / 2) * SS) / cellW
  OY = ((H - VH * s) * SS) / cellH
  spriteCache.clear() // saiz berubah → lukis semula gambar cache

  buildGlyphs()
  outImg = ctx.createImageData(canvas.value.width, canvas.value.height)
  out32 = new Uint32Array(outImg.data.buffer)
  ;[tintCv, tintCtx, tintImg] = makeCellCanvas()

  if (reduce) renderAscii(100)
}

// Dev sahaja: window.__bench(t) ukur purata ms bagi lukisan & keseluruhan frame pada masa t
if (import.meta.env.DEV) {
  window.__bench = (t, n = 20) => {
    let a = performance.now()
    for (let i = 0; i < n; i++) drawScene(t)
    const scene = (performance.now() - a) / n
    a = performance.now()
    for (let i = 0; i < n; i++) renderAscii(t)
    const total = (performance.now() - a) / n
    return { t, cols, rows, scene: +scene.toFixed(1), ascii: +(total - scene).toFixed(1), total: +total.toFixed(1) }
  }
}

function loop(now) {
  raf = requestAnimationFrame(loop)
  const t = (now - startTime) / 1000
  const fps = t < 8 ? FPS_ANIM : FPS_IDLE
  // Adaptif: kalau peranti lambat, beri ruang (≥ 1.5x masa lukis) supaya CPU tak tepu
  // dan fireworks/teks kekal lancar. Animasi ikut masa, jadi kelajuannya tak berubah.
  if (now - lastDraw < Math.max(1000 / fps, renderMs * 1.5)) return
  lastDraw = now
  const t0 = performance.now()
  renderAscii(t)
  renderMs = renderMs * 0.8 + (performance.now() - t0) * 0.2
}

onMounted(() => {
  reduce = window.matchMedia('(prefers-reduced-motion: reduce)').matches
  ctx = canvas.value.getContext('2d')
  off = document.createElement('canvas')
  octx = off.getContext('2d', { willReadFrequently: true })

  ro = new ResizeObserver(resize)
  ro.observe(wrap.value)
  resize()

  if (reduce) {
    renderAscii(100) // terus tunjuk jambangan penuh
  } else {
    startTime = performance.now()
    raf = requestAnimationFrame(loop)
  }
})

onBeforeUnmount(() => {
  cancelAnimationFrame(raf)
  ro?.disconnect()
})
</script>

<template>
  <div ref="wrap" class="bouquet" aria-hidden="true">
    <canvas ref="canvas" />
  </div>
</template>

<style scoped>
.bouquet {
  position: relative;
}

canvas {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
}
</style>
