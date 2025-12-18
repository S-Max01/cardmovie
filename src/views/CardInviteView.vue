<template>
  <div class="bg-template">
    <v-container fluid class="py-12 curtain-wrapper" :class="{ open: curtainOpen }">
      <v-row justify="center">
        <v-col cols="12" sm="10" md="8" lg="6">
          <div>
            <v-card elevation="12" rounded="xl" class="invite-card">
              <!-- สลับรูปพร้อมเฟด -->
              <v-fade-transition mode="out-in">
                <v-img
                  :key="currentImg"
                  :src="currentImgSrc"
                  height="550"
                  cover
                  class="rounded-t-xl"
                />
              </v-fade-transition>

              <v-card-item>
                <div class="d-flex align-center justify-space-between">
                  <div>
                    <v-chip color="deep-purple" variant="flat" class="mb-2">
                      Movie Afternoon</v-chip
                    >
                    <v-card-title class="text-h5 font-weight-bold text-white d-flex">
                      <v-icon icon="mdi-ticket-confirmation" class="mr-2 dialog-title" />Avatar:
                      Fire and Ash</v-card-title
                    >
                    <v-card-subtitle class="text-white opacity-70"
                      >20 ธ.ค. • 15:00 น. • sf cinema central rama 9 (<span class="text-red"
                        >** หมายเหตุ</span
                      >ปรับเปลื่ยนเวลาได้)</v-card-subtitle
                    >
                  </div>
                </div>
              </v-card-item>

              <v-card-text class="text-white"> ไปดูหนังกันนนนนนน </v-card-text>

              <v-divider />

              <v-card-actions class="pa-4">
                <v-btn color="primary" class="mr-3" @click="openConfirmDialog">ปายยยย</v-btn>
                <v-btn color="pink" variant="tonal" @click="openCancelDialog">คิดดูก่อน</v-btn>
                <v-spacer />
              </v-card-actions>
            </v-card>

            <!-- stage valance (top drape) -->
            <div class="valance" aria-hidden="true"></div>

            <!-- side curtains overlay -->
            <div class="curtain curtain-left" aria-hidden="true"></div>
            <div class="curtain curtain-right" aria-hidden="true"></div>
          </div>
        </v-col>
      </v-row>
    </v-container>
    <!-- ssssss -->
    <v-dialog
      v-model="confirmDialog"
      location="center"
      max-width="420"
      content-class="invite-dialog"
      transition="scale-transition"
    >
      <v-card width="400" class="dialog-card">
        <v-card-title class="dialog-title">
          <v-icon icon="mdi-ticket-confirmation" class="mr-2" />
          ยืนยันนอนยันเดินยัน
        </v-card-title>
        <v-card-text class="dialog-text">
          เจอกันนนที่ พระรามเก้าาาาา

          <img :src="kiddance" alt="kid dance" width="100%" />
        </v-card-text>
        <v-divider />
        <v-card-actions class="dialog-actions">
          <v-btn variant="tonal" color="grey" @click="openCancelDialog">ไม่ปายยย</v-btn>
          <v-spacer />
          <v-btn color="primary" class="px-6" @click="handleCelebrate('confirm')">ไปเจอกัน</v-btn>
        </v-card-actions>
      </v-card>
    </v-dialog>

    <v-dialog
      v-model="cancelDialog"
      location="center"
      max-width="420"
      content-class="invite-dialog"
      transition="scale-transition"
      scrim="false"
    >
      <v-card width="400" class="dialog-card">
        <v-card-title class="dialog-title danger">
          <v-icon icon="mdi-ticket-confirmation" class="mr-2" />
          ไปสินะ เย้
        </v-card-title>
        <v-card-text class="dialog-text">
          <img :src="kidcancel" alt="kid cancel" width="100%" />
        </v-card-text>
        <v-divider />
        <v-card-actions class="dialog-actions">
          <v-tooltip text="กดไม่ได้หรอก" location="top">
            <template #activator="{ props }">
              <v-btn variant="text" color="grey" v-bind="props" @click.stop>ม่ายไป</v-btn>
            </template>
          </v-tooltip>

          <v-spacer />
          <v-btn color="primary" class="px-6" @click="handleCelebrate('cancel')">ตกลงไป</v-btn>
        </v-card-actions>
      </v-card>
    </v-dialog>
  </div>

  <div v-if="showCelebration" class="celebrate-overlay">
    <canvas ref="fwCanvas" class="fw-canvas"></canvas>
    <img :src="blushGif" alt="blushing" class="blush-gif" />
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted, nextTick, onBeforeUnmount, computed } from 'vue'
import postermovie from '@/assets/image/logo.gif'
import avataAlt from '@/assets/image/avata3.gif' // รูปสลับ
import kidcancel from '@/assets/image/kid-cancel.gif'
import kiddance from '@/assets/image/kidspiderman-dance.gif'
import blushGif from '@/assets/image/blushing-smile.gif'
import axios from 'axios'
const confirmDialog = ref(false)
const cancelDialog = ref(false)
const curtainOpen = ref(false)
const showCelebration = ref(false)
const fwCanvas = ref<HTMLCanvasElement | null>(null)
let rafId = 0
let resizeHandler: (() => void) | null = null

const CELEBRATE_MS = 800
const POSTER_SWAP_MS = 2500
type Particle = {
  x: number
  y: number
  vx: number
  vy: number
  life: number
  color: string
  alpha: number
}

const currentImg = ref<'poster' | 'alt'>('poster')
const currentImgSrc = computed(() => (currentImg.value === 'poster' ? postermovie : avataAlt))
let imgTimer: number | undefined

onMounted(() => {
  setTimeout(() => {
    curtainOpen.value = true
  }, 800)
  // เริ่มสลับรูป
  imgTimer = window.setInterval(() => {
    currentImg.value = currentImg.value === 'poster' ? 'alt' : 'poster'
  }, POSTER_SWAP_MS)
})

function stopFW() {
  if (rafId) cancelAnimationFrame(rafId)
  if (resizeHandler) {
    window.removeEventListener('resize', resizeHandler)
    resizeHandler = null
  }
  if (imgTimer) {
    clearInterval(imgTimer)
    imgTimer = undefined
  }
}

onBeforeUnmount(stopFW)
function openConfirmDialog() {
  confirmDialog.value = true
}
function openCancelDialog() {
  cancelDialog.value = true
  confirmDialog.value = false
}
async function handleCelebrate(which: 'confirm' | 'cancel') {
  if (which === 'confirm') confirmDialog.value = false
  if (which === 'cancel') cancelDialog.value = false

  const data = {
    content: which === 'confirm' ? 'ไปเจอกัน' : 'ตกลงไป',
    embeds: null,
    attachments: [],
  }

  await axios.post(
    'https://discord.com/api/webhooks/1451121341125234719/5XvjwlineDjRIO1rGMlheZoCAtHR3Atx8wzJxhjPKSdsr43UZHtTT7vkyEl3jLggNHlQ',
    data,
  )

  showCelebration.value = true
  await nextTick()
  await startFireworks(CELEBRATE_MS)

  setTimeout(() => {
    showCelebration.value = false
  }, 0)
}

function startFireworks(duration = 1000) {
  return new Promise<void>((resolve) => {
    const canvas = fwCanvas.value
    if (!canvas) {
      resolve()
      return
    }

    const ctx = canvas.getContext('2d')
    if (!ctx) {
      resolve()
      return
    }

    const fit = () => {
      canvas.width = window.innerWidth
      canvas.height = window.innerHeight
    }
    fit()
    resizeHandler = fit
    window.addEventListener('resize', resizeHandler)

    const parts: Particle[] = []
    const spawn = (x: number, y: number) => {
      const n = 80
      for (let i = 0; i < n; i++) {
        const a = Math.random() * Math.PI * 2
        const s = 2 + Math.random() * 3
        parts.push({
          x,
          y,
          vx: Math.cos(a) * s,
          vy: Math.sin(a) * s,
          life: 50 + Math.random() * 20,
          color: `hsl(${Math.floor(Math.random() * 360)}, 100%, 60%)`,
          alpha: 1,
        })
      }
    }

    const explode = () => {
      spawn(canvas.width * (0.2 + Math.random() * 0.6), canvas.height * (0.2 + Math.random() * 0.6))
    }

    const start = performance.now()
    const twoPI = Math.PI * 2

    const loop = (t: number) => {
      const elapsed = t - start
      if (elapsed < duration) explode()

      ctx.clearRect(0, 0, canvas.width, canvas.height)

      for (let i = parts.length - 1; i >= 0; i--) {
        const p = parts[i]
        if (!p) continue

        p.vy += 0.02
        p.x += p.vx
        p.y += p.vy
        p.life -= 1

        if (p.life <= 0) {
          parts.splice(i, 1)
          continue
        }

        p.alpha = Math.max(0, p.life / 70)

        ctx.globalAlpha = p.alpha
        ctx.fillStyle = p.color
        ctx.beginPath()
        ctx.arc(p.x, p.y, 2, 0, twoPI)
        ctx.fill()
      }
      ctx.globalAlpha = 1

      if (elapsed < duration || parts.length) {
        rafId = requestAnimationFrame(loop)
      } else {
        stopFW()
        resolve()
      }
    }
    rafId = requestAnimationFrame(loop)
  })
}
</script>

<style scoped>
.bg-template {
  min-height: 100%;
  width: 100%;

  /* background: radial-gradient(1200px 600px at 50% 0%, #2a2a52 0%, #0e0e1a 60%); */
  background-image: url('@/assets/image/bg-movie.jpg');
  background-size: cover; /* ให้ภาพขยายเต็มพื้นที่ */
  background-repeat: no-repeat; /* ไม่ให้ภาพซ้ำ */
  background-position: center; /* จัดภาพให้อยู่ตรงกลาง */
}

.invite-card {
  position: relative; /* สำคัญเพื่อให้ pseudo-element วางทับถูก */
  z-index: 2;
  background: rgba(20, 20, 30, 0.9);
  border: 1px solid rgba(255, 255, 255, 0.08);
}

/* หลอดไฟรอบกรอบ */
.invite-card::before {
  content: '';
  position: absolute;
  inset: -10px; /* ขยายออกนอกการ์ดเล็กน้อย */
  border-radius: 18px;
  pointer-events: none;
  /* สร้างหลอดไฟ 4 ด้านด้วย radial-gradient ที่ repeat */
  background:
    radial-gradient(circle, #fff9c4 0 4px, transparent 5px) top,
    /* ด้านบน */ radial-gradient(circle, #fff9c4 0 4px, transparent 5px) bottom,
    /* ด้านล่าง */ radial-gradient(circle, #fff9c4 0 4px, transparent 5px) left,
    /* ด้านซ้าย */ radial-gradient(circle, #fff9c4 0 4px, transparent 5px) right; /* ด้านขวา */
  background-size:
    24px 10px,
    24px 10px,
    10px 24px,
    10px 24px;
  background-repeat: repeat-x, repeat-x, repeat-y, repeat-y;
  background-position:
    0 0,
    0 100%,
    0 0,
    100% 0;
  /* เรืองแสง */
  filter: drop-shadow(0 0 6px #ffe082) drop-shadow(0 0 14px #ffca28);
  animation:
    bulbs-move 6s linear infinite,
    bulbs-pulse 2.2s ease-in-out infinite;
  opacity: 0.75; /* ไม่เด่นเกินไป */
}

/* แสงนุ่มรอบกรอบ */
.invite-card::after {
  content: '';
  position: absolute;
  inset: -14px;
  border-radius: 22px;
  pointer-events: none;
  background: radial-gradient(closest-side, rgba(255, 202, 40, 0.35), rgba(255, 202, 40, 0) 70%);
  filter: blur(12px);
  opacity: 0.35;
}

/* หลอดไฟวิ่งรอบกรอบ */
@keyframes bulbs-move {
  to {
    background-position:
      -24px 0,
      /* top เลื่อนซ้าย */ 24px 100%,
      /* bottom เลื่อนขวา */ 0 -24px,
      /* left เลื่อนขึ้น */ 100% 24px; /* right เลื่อนลง */
  }
}

/* ชีพจรเรืองแสงเบาๆ */
@keyframes bulbs-pulse {
  0%,
  100% {
    filter: drop-shadow(0 0 5px #ffe082) drop-shadow(0 0 12px #ffca28);
    opacity: 0.7;
  }
  50% {
    filter: drop-shadow(0 0 9px #fff59d) drop-shadow(0 0 18px #ffd54f);
    opacity: 0.9;
  }
}

/* จัดกึ่งกลางแบบไม่เบลอ */
:deep(.invite-dialog) {
  display: flex;
  align-items: center;
  justify-content: center;
}
:deep(.invite-dialog .v-overlay__scrim) {
  background-color: rgba(10, 12, 20, 0.6);
}

/* สไตล์การ์ดใน dialog */
.dialog-card {
  border-radius: 16px;
  overflow: hidden;
  background: linear-gradient(180deg, rgba(30, 30, 40, 0.95), rgba(18, 18, 28, 0.95));
  box-shadow: 0 16px 40px rgba(0, 0, 0, 0.5);
}

/* หัวการ์ดไล่สี */
.dialog-title {
  display: flex;
  align-items: center;
  gap: 8px;
  color: #fff;
  font-weight: 700;
  padding: 12px 16px;
  background: linear-gradient(90deg, #7c4dff, #ff4081);
}
.dialog-title.danger {
  background: linear-gradient(90deg, #ff5252, #ff4081);
}

.dialog-text {
  color: #e9e9f6;
}

.dialog-actions {
  padding: 12px 16px;
}

.v-btn {
  transition:
    background-color 0.3s,
    transform 0.3s;
}

.v-btn:hover {
  background-color: rgba(255, 255, 255, 0.1);
  transform: translateY(-2px);
}

/* กล่องที่ครอบการ์ดและม่าน */
.curtain-wrapper {
  position: relative;
  overflow: hidden;
  border-radius: 16px;
}

/* คานบน */
.curtain-wrapper::before {
  content: '';
  position: absolute;
  top: -6px;
  left: 0;
  right: 0;
  height: 12px;
  z-index: 4;
  pointer-events: none;
  background: linear-gradient(90deg, #5c4d2f, #caa96b 30%, #8d6b3f 50%, #caa96b 70%, #5c4d2f);
  box-shadow: 0 2px 6px rgba(0, 0, 0, 0.35);
}

/* ใช้ภาพลายม่านแบบคงที่ด้วย CSS */
.curtain {
  position: absolute;
  top: 0;
  bottom: 0;
  width: 50%;
  z-index: 3;
  pointer-events: none;
  transition: transform 500ms cubic-bezier(0.22, 0.61, 0.36, 1);

  /* ใส่ texture จาก scens.jpg แล้วซ้อนเงาเพิ่มมิติ */
  background-image:
    url('@/assets/image/scens.jpg'),
    radial-gradient(100% 100% at 0% 50%, rgba(0, 0, 0, 0.25) 0%, transparent 70%),
    radial-gradient(100% 100% at 100% 50%, rgba(0, 0, 0, 0.25) 0%, transparent 70%),
    repeating-linear-gradient(
      90deg,
      rgba(255, 255, 255, 0.12) 0 11px,
      rgba(0, 0, 0, 0.12) 11px 22px
    ),
    linear-gradient(180deg, #8f0f1d 0%, #b01226 40%, #7e0d1b 100%);
  background-size:
    200% 100%,
    100% 100%,
    100% 100%,
    100% 100%,
    100% 100%;
  background-position:
    center,
    left center,
    right center,
    center,
    center;
  background-blend-mode: normal, multiply, multiply, multiply, normal;
  box-shadow: inset 0 0 40px rgba(0, 0, 0, 0.35);
}

.curtain-left {
  left: 0;
  transform: translateX(0);
  background-position:
    0% 0,
    left,
    right,
    center,
    center;
}
.curtain-right {
  right: 0;
  transform: translateX(0);
  background-position:
    100% 0,
    left,
    right,
    center,
    center;
}

/* เส้นขอบทอง */
.curtain::before {
  content: '';
  position: absolute;
  top: 0;
  bottom: 0;
  width: 6px;
  pointer-events: none;
  background: linear-gradient(180deg, #f3d27a, #caa96b, #8d6b3f);
  box-shadow: 0 0 10px rgba(255, 220, 120, 0.45);
}
.curtain-left {
  left: 0;
  transform: translateX(0);
}
.curtain-left::before {
  right: 0;
}
.curtain-right {
  right: 0;
  transform: translateX(0);
}
.curtain-right::before {
  left: 0;
}

/* พู่เชือกแสดงตอนเปิด */
.curtain-left::after,
.curtain-right::after {
  content: '';
  position: absolute;
  top: 45%;
  width: 12px;
  height: 12px;
  border-radius: 50%;
  background: radial-gradient(circle, #f3d27a 0%, #caa96b 60%, #8d6b3f 100%);
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.4);
  opacity: 0;
  transition: opacity 300ms ease;
}
.curtain-left::after {
  right: 12px;
}
.curtain-right::after {
  left: 12px;
}

/* เปิดม่านด้วยคลาส .open (เอา hover ออก) */
.curtain-left {
  left: 0;
  transform: translateX(0);
}
.curtain-right {
  right: 0;
  transform: translateX(0);
}

.curtain-wrapper.open .curtain-left {
  transform: translateX(-100%);
}
.curtain-wrapper.open .curtain-right {
  transform: translateX(100%);
}
.curtain-wrapper.open .curtain-left::after,
.curtain-wrapper.open .curtain-right::after {
  opacity: 1;
}

/* celebration overlay */
.celebrate-overlay {
  position: fixed;
  inset: 0;
  z-index: 9999;
  pointer-events: none;
}
.fw-canvas {
  position: absolute;
  inset: 0;
}
.blush-gif {
  position: absolute;
  left: 50%;
  top: 50%;
  width: min(260px, 40vw);
  transform: translate(-50%, -50%);
}
</style>
