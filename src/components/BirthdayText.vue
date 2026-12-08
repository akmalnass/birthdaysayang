<script setup>
const line1 = [...'Happy Birthday']
const line2 = [...'Sayang']

const LINE2_START = 1.0 // saat
</script>

<template>
  <div class="wrap">
    <h1 class="title" aria-label="Happy Birthday Sayang">
      <span class="line" aria-hidden="true">
        <span v-for="(c, i) in line1" :key="i" class="ch" :style="{ animationDelay: i * 0.06 + 's' }">
          {{ c === ' ' ? ' ' : c }}
        </span>
      </span>
      <span class="line line2" aria-hidden="true">
        <span
          v-for="(c, i) in line2"
          :key="i"
          class="ch"
          :style="{ animationDelay: LINE2_START + i * 0.12 + 's' }"
        >{{ c }}</span>
        <span class="ch heart" :style="{ animationDelay: LINE2_START + line2.length * 0.12 + 's' }">❤</span>
      </span>
    </h1>
    <p class="sub">Semoga panjang umur, murah rezeki &amp; sentiasa bahagia</p>
  </div>
</template>

<style scoped>
.wrap {
  text-align: center;
}

.title {
  margin: 0;
  font-family: 'Great Vibes', cursive;
  font-weight: 400;
  line-height: 1.05;
  color: #fff;
}

.line {
  display: block;
  font-size: clamp(2.4rem, 11vmin, 5.5rem);
  text-shadow:
    0 0 12px rgba(255, 209, 220, 0.6),
    0 0 30px rgba(255, 77, 126, 0.45);
}

.line2 {
  font-size: clamp(3.2rem, 15vmin, 7.5rem);
  color: #ffd1dc;
  text-shadow:
    0 0 14px rgba(255, 143, 177, 0.9),
    0 0 40px rgba(255, 61, 115, 0.7);
}

.ch {
  display: inline-block;
  opacity: 0;
  animation: letter-in 1s cubic-bezier(0.22, 1, 0.36, 1) both;
}

.heart {
  font-family: system-ui, sans-serif;
  font-size: 0.5em;
  margin-left: 0.15em;
  color: #ff3d73;
  vertical-align: middle;
  animation:
    letter-in 1s cubic-bezier(0.22, 1, 0.36, 1) both,
    beat 1.2s ease-in-out 3s infinite;
}

.sub {
  margin: 12px 0 0;
  font-size: clamp(0.9rem, 3.4vmin, 1.2rem);
  text-wrap: balance;
  color: rgba(255, 255, 255, 0.8);
  letter-spacing: 0.02em;
  animation: fade-up 1.2s ease-out 2.2s both;
}

@keyframes letter-in {
  /* Tanpa filter: blur() — blur pada setiap huruf sangat berat di telefon */
  from {
    opacity: 0;
    transform: translateY(24px) scale(0.8);
  }
  to {
    opacity: 1;
    transform: none;
  }
}

@keyframes fade-up {
  from {
    opacity: 0;
    transform: translateY(10px);
  }
  to {
    opacity: 1;
    transform: none;
  }
}

@keyframes beat {
  0%,
  100% {
    transform: scale(1);
  }
  15% {
    transform: scale(1.25);
  }
  30% {
    transform: scale(1);
  }
  45% {
    transform: scale(1.18);
  }
}
</style>
