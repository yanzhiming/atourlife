<script setup>
import { onBeforeUnmount, onMounted, ref } from 'vue'

const year = new Date().getFullYear()
const STORAGE_KEY = 'atour.life:journey-complete'
const restored = (() => {
  try {
    return window.localStorage.getItem(STORAGE_KEY) === '1'
  } catch {
    return false
  }
})()

const spotlightActive = ref(restored)
const markActive = ref(false)
const ballSnapped = ref(restored)
const rippleActive = ref(false)
const finalActive = ref(restored)
const skipTransition = ref(restored)
const spotlightLens = ref(null)
const spotlightRipple = ref(null)
const markRef = ref(null)

const stages = [
  { at: 0.18, size: 7 },
  { at: 0.42, size: 13 },
  { at: 0.66, size: 9 },
  { at: 0.85, size: 15 },
]

let targetX = 0
let targetY = 0
let currentX = 0
let currentY = 0
let rafId = 0
let snap = null
let run = null
let enabled = false
let touchEnabled = false
let touchStartX = 0
let touchStartY = 0
let touchTriggered = false

function setSpot(x, y) {
  if (spotlightLens.value) {
    spotlightLens.value.style.left = `${x}px`
    spotlightLens.value.style.top = `${y}px`
  }
  if (spotlightRipple.value) {
    spotlightRipple.value.style.left = `${x}px`
    spotlightRipple.value.style.top = `${y}px`
  }
}

function easeOutCubic(t) {
  return 1 - Math.pow(1 - t, 3)
}

function easeInOutCubic(t) {
  return t < 0.5 ? 4 * t * t * t : 1 - Math.pow(-2 * t + 2, 3) / 2
}

function easeInOutQuart(t) {
  return t < 0.5 ? 8 * t * t * t * t : 1 - Math.pow(-2 * t + 2, 4) / 2
}

function startRun(rect) {
  const xs = stages.map((stage) => rect.left + rect.width * stage.at)
  xs.push(rect.right)

  run = {
    xs,
    y: rect.top + rect.height / 2,
    index: 0,
    segStartX: rect.left,
    segStartTime: performance.now(),
    segDuration: 550 + Math.abs(xs[0] - rect.left) * 0.9,
    holdUntil: 0,
  }

  currentX = rect.left
  currentY = run.y
  setSpot(currentX, currentY)
  if (!rafId) rafId = requestAnimationFrame(tick)
}

function beginSnap(rect, futureRect) {
  ballSnapped.value = true
  rippleActive.value = false
  run = null
  snap = {
    fromX: currentX,
    fromY: currentY,
    toX: futureRect.left,
    toY: rect.top + rect.height / 2,
    startTime: performance.now(),
    duration: 500,
    rect: futureRect,
  }

  if (!rafId) rafId = requestAnimationFrame(tick)
}

function activateFinal() {
  run = null
  rippleActive.value = false
  finalActive.value = true
  try {
    window.localStorage.setItem(STORAGE_KEY, '1')
  } catch {
    // 忽略隐私模式下的存储异常
  }
}

function tick(now) {
  rafId = 0

  if (snap) {
    const s = snap
    const progress = Math.min((now - s.startTime) / s.duration, 1)
    const eased = easeOutCubic(progress)
    currentX = s.fromX + (s.toX - s.fromX) * eased
    currentY = s.fromY + (s.toY - s.fromY) * eased
    setSpot(currentX, currentY)

    if (progress < 1) {
      rafId = requestAnimationFrame(tick)
    } else {
      snap = null
      startRun(s.rect)
    }
    return
  }

  if (run) {
    const r = run

    if (r.holdUntil) {
      if (now < r.holdUntil) {
        rafId = requestAnimationFrame(tick)
        return
      }
      r.holdUntil = 0
      rippleActive.value = false
      r.index += 1
      r.segStartX = currentX
      r.segStartTime = now
      r.segDuration = 550 + Math.abs(r.xs[r.index] - r.segStartX) * 0.9
    }

    const target = r.xs[r.index]
    const progress = Math.min((now - r.segStartTime) / r.segDuration, 1)
    const eased = easeInOutQuart(progress)
    currentX = r.segStartX + (target - r.segStartX) * eased
    currentY = r.y
    setSpot(currentX, currentY)

    if (progress < 1) {
      rafId = requestAnimationFrame(tick)
    } else if (r.index >= r.xs.length - 1) {
      activateFinal()
    } else {
      rippleActive.value = true
      r.holdUntil = now + 560
      rafId = requestAnimationFrame(tick)
    }
    return
  }

  currentX += (targetX - currentX) * 0.18
  currentY += (targetY - currentY) * 0.18

  if (Math.abs(targetX - currentX) < 0.5 && Math.abs(targetY - currentY) < 0.5) {
    currentX = targetX
    currentY = targetY
    setSpot(currentX, currentY)
    return
  }

  setSpot(currentX, currentY)
  rafId = requestAnimationFrame(tick)
}

function handleMove(event) {
  if (finalActive.value) return

  targetX = event.clientX
  targetY = event.clientY

  if (!spotlightActive.value) {
    currentX = targetX
    currentY = targetY
    setSpot(currentX, currentY)
    spotlightActive.value = true
  }

  if (ballSnapped.value) return
  if (!rafId) rafId = requestAnimationFrame(tick)
}

function handleLeave() {
  if (finalActive.value) return

  spotlightActive.value = false
  markActive.value = false
  ballSnapped.value = false
  rippleActive.value = false
  finalActive.value = false
  snap = null
  run = null
  if (rafId) {
    cancelAnimationFrame(rafId)
    rafId = 0
  }
}

function onMarkEnter(event) {
  if (!enabled || finalActive.value) return

  if (!spotlightActive.value) {
    currentX = event.clientX
    currentY = event.clientY
    setSpot(currentX, currentY)
    spotlightActive.value = true
  }

  const rect = markRef.value?.getBoundingClientRect()
  if (!rect) return

  const centerX = rect.left + rect.width / 2
  const expandedWidth = document.documentElement.clientWidth * 0.5
  const futureRect = {
    left: centerX - expandedWidth / 2,
    right: centerX + expandedWidth / 2,
    top: rect.top,
    height: rect.height,
    width: expandedWidth,
  }

  markActive.value = true
  finalActive.value = false
  beginSnap(rect, futureRect)
}

function onMarkLeave() {
  if (finalActive.value) return

  markActive.value = false
  ballSnapped.value = false
  rippleActive.value = false
  finalActive.value = false
  snap = null
  run = null
  if (spotlightActive.value && !rafId) rafId = requestAnimationFrame(tick)
}

function startTouchJourney() {
  if (finalActive.value || markActive.value || snap || run) return

  const rect = markRef.value?.getBoundingClientRect()
  if (!rect) return

  const centerX = rect.left + rect.width / 2
  const expandedWidth = document.documentElement.clientWidth * 0.5
  const futureRect = {
    left: centerX - expandedWidth / 2,
    right: centerX + expandedWidth / 2,
    top: rect.top,
    height: rect.height,
    width: expandedWidth,
  }

  markActive.value = true
  spotlightActive.value = true
  ballSnapped.value = true
  rippleActive.value = false

  currentX = rect.left
  currentY = rect.top + rect.height / 2
  setSpot(currentX, currentY)

  snap = {
    fromX: currentX,
    fromY: currentY,
    toX: futureRect.left,
    toY: currentY,
    startTime: performance.now(),
    duration: 500,
    rect: futureRect,
  }

  if (!rafId) rafId = requestAnimationFrame(tick)
}

function handleTouchStart(event) {
  const touch = event.touches[0]
  if (!touch) return

  touchStartX = touch.clientX
  touchStartY = touch.clientY
  touchTriggered = false
}

function handleTouchMove(event) {
  if (touchTriggered || finalActive.value) return

  const touch = event.touches[0]
  if (!touch) return

  const dy = touchStartY - touch.clientY
  const dx = Math.abs(touch.clientX - touchStartX)

  if (dy > 70 && dy > dx * 1.2 && touchStartY > window.innerHeight * 0.5) {
    touchTriggered = true
    startTouchJourney()
  }
}

onMounted(() => {
  if (finalActive.value) {
    setSpot(window.innerWidth / 2, window.innerHeight / 2)
    return
  }

  const reducedMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches
  if (reducedMotion) return

  const finePointer = window.matchMedia('(hover: hover) and (pointer: fine)').matches
  if (finePointer) {
    enabled = true
    window.addEventListener('pointermove', handleMove, { passive: true })
    document.documentElement.addEventListener('pointerleave', handleLeave)
    return
  }

  touchEnabled = true
  window.addEventListener('touchstart', handleTouchStart, { passive: true })
  window.addEventListener('touchmove', handleTouchMove, { passive: true })
})

onBeforeUnmount(() => {
  if (enabled) {
    window.removeEventListener('pointermove', handleMove)
    document.documentElement.removeEventListener('pointerleave', handleLeave)
  }
  if (touchEnabled) {
    window.removeEventListener('touchstart', handleTouchStart)
    window.removeEventListener('touchmove', handleTouchMove)
  }
  if (rafId) cancelAnimationFrame(rafId)
})
</script>

<template>
  <div class="page">
    <nav class="site-nav">
      <div class="container page-width">
        <a class="brand" href="/">ATOUR<span>.LIFE</span></a>
      </div>
    </nav>

    <main class="hero">
      <div class="container page-width hero-inner">
        <h1 class="hero-title">一场人生之旅</h1>
        <p class="hero-en">A Tour of Life.</p>
        <div
          ref="markRef"
          class="hero-mark"
          :class="{ 'is-active': markActive, 'is-hidden': finalActive }"
          aria-hidden="true"
          @pointerenter="onMarkEnter"
          @pointerleave="onMarkLeave"
        >
          <span
            v-for="stage in stages"
            :key="stage.at"
            class="hero-mark-tick"
            :style="{ left: `${stage.at * 100}%`, height: `${stage.size}px` }"
          ></span>
        </div>
      </div>
    </main>

    <footer class="site-footer">
      <div class="container page-width footer-inner">
        <div class="footer-meta">
          <p class="footer-copy">© {{ year }} atour.life</p>
          <a
            class="footer-icp"
            href="https://beian.miit.gov.cn/"
            target="_blank"
            rel="noopener noreferrer"
          >
            皖ICP备2023011518号-4
          </a>
        </div>
        <p class="footer-motto">A Tour of Life.</p>
      </div>
    </footer>
  </div>

  <div
    ref="spotlightLens"
    class="spotlight-lens"
    :class="{
      'is-active': spotlightActive,
      'is-snapped': ballSnapped,
      'is-expanded': finalActive,
      'no-transition': skipTransition,
    }"
    aria-hidden="true"
    inert
  >
    <div class="spotlight-layer">
      <div class="page">
        <nav class="site-nav">
          <div class="container page-width">
            <span class="brand">ATOUR<span>.LIFE</span></span>
          </div>
        </nav>

        <main class="hero">
          <div class="container page-width hero-inner">
            <h1 class="hero-title">一场人生之旅</h1>
            <p class="hero-en">A Tour of Life.</p>
            <div class="hero-mark" :class="{ 'is-active': markActive, 'is-hidden': finalActive }">
              <span
                v-for="stage in stages"
                :key="stage.at"
                class="hero-mark-tick"
                :style="{ left: `${stage.at * 100}%`, height: `${stage.size}px` }"
              ></span>
            </div>
          </div>
        </main>

        <footer class="site-footer">
          <div class="container page-width footer-inner">
            <div class="footer-meta">
              <p class="footer-copy">© {{ year }} atour.life</p>
              <span class="footer-icp">皖ICP备2023011518号-4</span>
            </div>
            <p class="footer-motto">A Tour of Life.</p>
          </div>
        </footer>
      </div>
    </div>
  </div>

  <div
    ref="spotlightRipple"
    class="spotlight-ripple"
    :class="{ 'is-active': rippleActive }"
    aria-hidden="true"
  >
    <span></span>
    <span></span>
    <span></span>
  </div>
</template>
