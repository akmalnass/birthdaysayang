<script setup>
import { ref, onMounted, onBeforeUnmount } from 'vue'
import AsciiBouquet from './components/AsciiBouquet.vue'
import BirthdayText from './components/BirthdayText.vue'
import Fireworks from './components/Fireworks.vue'

// Masa (ms) setiap babak bermula selepas page load
const TIMELINE = {
  text: 5600, // selepas bunga habis mekar
  fireworks: 8000, // selepas teks siap fade in
  replay: 9900,
}

const runId = ref(0)
const showText = ref(false)
const showFireworks = ref(false)
const showReplay = ref(false)
const fireworks = ref(null)
let timers = []

const stars = Array.from({ length: 90 }, () => ({
  left: Math.random() * 100,
  top: Math.random() * 75,
  size: Math.random() * 2 + 1,
  delay: Math.random() * 4,
  duration: 2 + Math.random() * 3,
}))

function clearTimers() {
  timers.forEach(clearTimeout)
  timers = []
}

function start() {
  clearTimers()
  showText.value = false
  showFireworks.value = false
  showReplay.value = false
  runId.value++ // remount bunga supaya animasi main semula

  const reduce = window.matchMedia('(prefers-reduced-motion: reduce)').matches
  const at = (ms) => (reduce ? 0 : ms)

  timers.push(setTimeout(() => (showText.value = true), at(TIMELINE.text)))
  timers.push(setTimeout(() => (showFireworks.value = true), at(TIMELINE.fireworks)))
  timers.push(setTimeout(() => (showReplay.value = true), at(TIMELINE.replay)))
}

// pointerdown (bukan click) supaya bunga api terus keluar sebaik jari sentuh skrin
function onTap(e) {
  if (!showFireworks.value) return
  fireworks.value?.launch(e.clientX, e.clientY)
  navigator.vibrate?.(12) // getaran ringan di Android (iOS abaikan)
}

onMounted(start)
onBeforeUnmount(clearTimers)
</script>

<template>
  <main class="stage" @pointerdown="onTap">
    <div class="sky" aria-hidden="true">
      <span
        v-for="(s, i) in stars"
        :key="i"
        class="star"
        :style="{
          left: s.left + '%',
          top: s.top + '%',
          width: s.size + 'px',
          height: s.size + 'px',
          animationDelay: s.delay + 's',
          animationDuration: s.duration + 's',
        }"
      />
    </div>

    <Fireworks v-if="showFireworks" ref="fireworks" class="fireworks" />

    <section class="text-area">
      <BirthdayText v-if="showText" />
    </section>

    <AsciiBouquet :key="runId" class="garden" />

    <Transition name="fade">
      <button
        v-if="showReplay"
        type="button"
        class="replay"
        aria-label="Main semula"
        title="Main semula"
        @pointerdown.stop
        @click="start"
      >
        ↻
      </button>
    </Transition>

    <p v-if="showReplay" class="toast" role="status">Tap skrin untuk bunga api ✨</p>
  </main>
</template>

<style scoped>
.stage {
  --safe-top: env(safe-area-inset-top, 0px);
  --safe-bottom: env(safe-area-inset-bottom, 0px);
  --safe-right: env(safe-area-inset-right, 0px);

  position: fixed;
  inset: 0;
  overflow: hidden;
  background:
    radial-gradient(ellipse 80% 50% at 50% 100%, rgba(255, 77, 126, 0.18), transparent 70%),
    radial-gradient(ellipse at 50% 0%, #2a1147 0%, #150826 45%, #0b0518 100%);
  cursor: pointer;
  user-select: none;
  -webkit-user-select: none;
  -webkit-touch-callout: none;
  touch-action: manipulation;
}

.sky {
  position: absolute;
  inset: 0;
  pointer-events: none;
}

.star {
  position: absolute;
  border-radius: 50%;
  background: #fff;
  box-shadow: 0 0 6px rgba(255, 255, 255, 0.8);
  animation: twinkle ease-in-out infinite alternate;
}

@keyframes twinkle {
  from {
    opacity: 0.15;
    transform: scale(0.7);
  }
  to {
    opacity: 1;
    transform: scale(1);
  }
}

.fireworks {
  z-index: 1;
}

.text-area {
  position: absolute;
  top: calc(max(6vh, 56px) + var(--safe-top));
  left: 0;
  right: 0;
  z-index: 3;
  padding: 0 16px;
  pointer-events: none;
}

/* Latar gelap lembut di belakang tajuk supaya kekal jelas walaupun bunga api meletup di belakang */
.text-area::before {
  content: '';
  position: absolute;
  inset: -12% -4%;
  z-index: -1;
  background: radial-gradient(ellipse closest-side, rgba(11, 5, 24, 0.7), transparent);
}

.garden {
  position: absolute;
  left: 0;
  right: 0;
  bottom: 0;
  z-index: 2;
  height: 64%;
  pointer-events: none;
}

/* Skrin landskap (desktop & telefon melintang): teks di kiri, jambangan di kanan */
@media (orientation: landscape) and (min-aspect-ratio: 4/3) {
  .text-area {
    top: 50%;
    right: 50%;
    transform: translateY(-50%);
  }

  .garden {
    left: 42%;
    right: 2%;
    height: 94%;
  }
}

.replay {
  position: absolute;
  top: calc(12px + var(--safe-top));
  right: calc(12px + var(--safe-right));
  z-index: 4;
  display: grid;
  place-items: center;
  width: 44px;
  height: 44px;
  padding: 0;
  font: 600 1.35rem/1 system-ui, sans-serif;
  color: #fff;
  background: rgba(255, 77, 126, 0.25);
  border: 1px solid rgba(255, 143, 177, 0.6);
  border-radius: 50%;
  cursor: pointer;
  backdrop-filter: blur(6px);
  -webkit-backdrop-filter: blur(6px);
  transition: background 0.2s ease, transform 0.15s ease;
}

.replay:hover {
  background: rgba(255, 77, 126, 0.45);
}

.replay:active {
  transform: scale(0.92);
}

.replay:focus-visible {
  outline: 2px solid #ffd166;
  outline-offset: 3px;
}

/* Toast di bawah, hilang sendiri selepas beberapa saat */
.toast {
  position: absolute;
  left: 50%;
  bottom: calc(20px + var(--safe-bottom));
  z-index: 4;
  margin: 0;
  padding: 10px 18px;
  font-size: 0.9rem;
  white-space: nowrap;
  color: #fff;
  background: rgba(20, 8, 38, 0.75);
  border: 1px solid rgba(255, 143, 177, 0.35);
  border-radius: 999px;
  backdrop-filter: blur(8px);
  -webkit-backdrop-filter: blur(8px);
  pointer-events: none;
  animation: toast 5s ease both;
}

@keyframes toast {
  0% {
    opacity: 0;
    transform: translate(-50%, 12px);
  }
  10%,
  80% {
    opacity: 1;
    transform: translate(-50%, 0);
  }
  100% {
    opacity: 0;
    transform: translate(-50%, 12px);
  }
}

.fade-enter-active {
  transition: opacity 0.8s ease;
}
.fade-enter-from {
  opacity: 0;
}
</style>
