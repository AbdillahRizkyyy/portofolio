<script setup lang="ts">
import { ref, onMounted, onUnmounted, watch } from 'vue'

const props = defineProps({
  src: { type: String, required: true },
  isVisible: { type: Boolean, default: true }
})

const canvasRef = ref(null)
const isReady   = ref(false)

const W = 300, H = 380
const FRAG_SIZE   = 14
const REVEAL_DUR  = 1900
const RADIUS      = 70    // px - cursor influence radius
const MAX_PUSH    = 60    // px - max fragment displacement
const LERP_OUT    = 0.18  // speed fragments push away (responsive)
const LERP_BACK   = 0.10  // speed fragments return (slightly slower = satisfying snap)

let processedCanvas = null
let fragments  = []
let revealStart = null
let phase = 'loading'
let glitchActive = false
let animId = null
let glitchTimer = null
let glitchOff   = null
let mouseX = -9999
let mouseY = -9999
let isHovering = false

watch(() => props.isVisible, (newVal) => {
  if (newVal && processedCanvas && phase === 'hidden') {
    // Restart reveal
    buildFragments()
    phase = 'reveal'
    revealStart = null
    isReady.value = false
  } else if (!newVal) {
    phase = 'hidden'
    isReady.value = false
  }
})

const easeOutExpo = t => t === 1 ? 1 : 1 - Math.pow(2, -10 * t)

// ── Background removal ──────────────────────────────────────────────────
function removeBg(imgData, w, h) {
  const d = imgData.data
  let bR = 0, bG = 0, bB = 0, cnt = 0
  for (let sy = 0; sy < Math.min(5, h); sy++) {
    for (let sx = 0; sx < Math.min(5, w); sx++) {
      const i = (sy * w + sx) * 4
      bR += d[i]; bG += d[i+1]; bB += d[i+2]; cnt++
    }
  }
  bR /= cnt; bG /= cnt; bB /= cnt
  const TOL = 65
  const isBg = (i) =>
    Math.abs(d[i]-bR)<TOL && Math.abs(d[i+1]-bG)<TOL && Math.abs(d[i+2]-bB)<TOL

  const visited = new Uint8Array(w * h)
  const queue = []
  const enqueue = (x, y) => {
    if (x<0||x>=w||y<0||y>=h) return
    const idx=y*w+x; if(visited[idx]||!isBg(idx*4)) return
    visited[idx]=1; queue.push(idx)
  }
  for (let x=0;x<w;x++){enqueue(x,0);enqueue(x,h-1)}
  for (let y=0;y<h;y++){enqueue(0,y);enqueue(w-1,y)}
  while (queue.length>0) {
    const idx=queue.pop(); d[idx*4+3]=0
    const x=idx%w,y=Math.floor(idx/w)
    enqueue(x+1,y);enqueue(x-1,y);enqueue(x,y+1);enqueue(x,y-1)
  }
  for (let y=1;y<h-1;y++) for (let x=1;x<w-1;x++) {
    const idx=y*w+x; if(d[idx*4+3]===0) continue
    const nb=[((y-1)*w+x),((y+1)*w+x),(y*w+x-1),(y*w+x+1)]
    if(nb.some(n=>d[n*4+3]===0)&&isBg(idx*4)) d[idx*4+3]=90
  }
}

// ── Build fragments ─────────────────────────────────────────────────────
function buildFragments() {
  fragments = []
  const cols = Math.ceil(W / FRAG_SIZE)
  const rows = Math.ceil(H / FRAG_SIZE)
  for (let r=0;r<rows;r++) {
    for (let c=0;c<cols;c++) {
      const dX=c*FRAG_SIZE, dY=r*FRAG_SIZE
      const angle=Math.atan2(dY-H/2,dX-W/2)+(Math.random()-0.5)*2
      const dist=280+Math.random()*350
      fragments.push({
        sX:dX, sY:dY, dX, dY,
        // For reveal animation
        x0: W/2+Math.cos(angle)*dist - FRAG_SIZE/2,
        y0: H/2+Math.sin(angle)*dist - FRAG_SIZE/2,
        rot0: (Math.random()-0.5)*Math.PI*5,
        delay: Math.random()*0.55,
        size: FRAG_SIZE+(Math.random()>0.8?Math.random()*6:0),
        // Per-fragment push state
        offX: 0, offY: 0, offRot: 0,
        // Unique scatter angle bias for organic feel
        bias: (Math.random()-0.5)*0.8,
        maxRot: (Math.random()-0.5)*Math.PI*1.2
      })
    }
  }
  // Shuffle so reveal assembles in random order
  for (let i=fragments.length-1;i>0;i--) {
    const j=Math.floor(Math.random()*(i+1));
    [fragments[i],fragments[j]]=[fragments[j],fragments[i]]
  }
}

// ── Scanlines ───────────────────────────────────────────────────────────
function drawScanlines(ctx) {
  for (let y=0;y<H;y+=4) {
    ctx.fillStyle='rgba(0,0,0,0.10)'
    ctx.fillRect(0,y+2,W,2)
  }
}

// ── Auto-glitch ─────────────────────────────────────────────────────────
function drawGlitch(ctx) {
  const slices=3+Math.floor(Math.random()*4)
  for (let i=0;i<slices;i++) {
    const sy=Math.random()*H, sh=6+Math.random()*22, dx=(Math.random()-0.5)*28
    ctx.save(); ctx.globalAlpha=0.75
    ctx.drawImage(processedCanvas,0,sy,W,sh,dx,sy,W,sh)
    ctx.restore()
  }
  ctx.save()
  ctx.globalCompositeOperation='screen'
  ctx.globalAlpha=0.18; ctx.drawImage(processedCanvas,-9,0,W,H)
  ctx.globalAlpha=0.18; ctx.drawImage(processedCanvas,9,0,W,H)
  ctx.restore()
  for (let i=0;i<3;i++) {
    ctx.fillStyle=Math.random()>0.5
      ?`rgba(0,255,240,${0.12+Math.random()*0.15})`
      :`rgba(180,0,240,${0.10+Math.random()*0.12})`
    ctx.fillRect(0,Math.random()*H,W,2+Math.random()*10)
  }
}

// ── Update fragment offsets based on cursor ─────────────────────────────
function updateFragmentOffsets() {
  let anyDisplaced = false
  fragments.forEach(f => {
    // Fragment center coords
    const fCX = f.dX + FRAG_SIZE / 2
    const fCY = f.dY + FRAG_SIZE / 2
    const dx = fCX - mouseX
    const dy = fCY - mouseY
    const dist = Math.sqrt(dx * dx + dy * dy)

    let tgtX = 0, tgtY = 0, tgtRot = 0

    if (isHovering && dist < RADIUS) {
      // Strength: 1 at cursor center, 0 at RADIUS edge — use cubic falloff for sharper effect
      const norm = dist / RADIUS
      const strength = (1 - norm) * (1 - norm) * (1 - norm)  // cubic
      const pushDist = strength * MAX_PUSH
      // Push direction: away from cursor, with slight bias for organic look
      const angle = Math.atan2(dy, dx) + f.bias
      tgtX = Math.cos(angle) * pushDist
      tgtY = Math.sin(angle) * pushDist
      tgtRot = f.maxRot * strength
    }

    // Lerp current offset toward target
    const lerpFactor = (tgtX !== 0 || tgtY !== 0) ? LERP_OUT : LERP_BACK
    f.offX += (tgtX - f.offX) * lerpFactor
    f.offY += (tgtY - f.offY) * lerpFactor
    f.offRot += (tgtRot - f.offRot) * lerpFactor

    // Snap to zero when very close
    if (Math.abs(f.offX)<0.3&&Math.abs(f.offY)<0.3) { f.offX=0; f.offY=0; f.offRot=0 }
    else anyDisplaced = true
  })
  return anyDisplaced
}

// ── Main render loop ─────────────────────────────────────────────────────
function loop(ts) {
  const canvas = canvasRef.value
  if (!canvas) { animId=requestAnimationFrame(loop); return }
  const ctx = canvas.getContext('2d')
  ctx.clearRect(0, 0, W, H)

  if (phase === 'hidden') {
    animId = requestAnimationFrame(loop)
    return
  }

  // ─ Reveal phase ─
  if (phase === 'reveal' && processedCanvas) {
    if (!revealStart) revealStart = ts
    const elapsed = ts - revealStart
    let done = true
    fragments.forEach(f => {
      const t=Math.min(1,Math.max(0,(elapsed/REVEAL_DUR-f.delay)/(1-f.delay)))
      if (t<1) done=false
      const e=easeOutExpo(t)
      const x=f.x0+(f.dX-f.x0)*e, y=f.y0+(f.dY-f.y0)*e, rot=f.rot0*(1-e)
      ctx.save()
      ctx.globalAlpha=Math.min(1,t*2.5)
      ctx.translate(x+f.size/2,y+f.size/2); ctx.rotate(rot)
      ctx.drawImage(processedCanvas,f.sX,f.sY,FRAG_SIZE,FRAG_SIZE,-f.size/2,-f.size/2,f.size,f.size)
      ctx.restore()
    })
    if (done) { phase='settled'; isReady.value=true }

  // ─ Settled phase ─
  } else if (phase === 'settled' && processedCanvas) {
    const anyDisplaced = updateFragmentOffsets()

    if (!anyDisplaced) {
      // All assembled — draw full image for crispness + glitch
      ctx.drawImage(processedCanvas, 0, 0, W, H)
      drawScanlines(ctx)
      if (glitchActive) drawGlitch(ctx)
    } else {
      // Draw all fragments: assembled ones compose the image,
      // displaced ones appear at their pushed positions leaving gaps
      fragments.forEach(f => {
        const x = f.dX + f.offX
        const y = f.dY + f.offY
        const mag = Math.sqrt(f.offX*f.offX + f.offY*f.offY)
        const alpha = 1 - Math.min(0.55, mag / (MAX_PUSH * 1.5))

        ctx.save()
        ctx.globalAlpha = alpha
        if (Math.abs(f.offRot) > 0.001) {
          ctx.translate(x + FRAG_SIZE/2, y + FRAG_SIZE/2)
          ctx.rotate(f.offRot)
          ctx.drawImage(processedCanvas, f.sX, f.sY, FRAG_SIZE, FRAG_SIZE,
            -FRAG_SIZE/2, -FRAG_SIZE/2, FRAG_SIZE, FRAG_SIZE)
        } else {
          ctx.drawImage(processedCanvas, f.sX, f.sY, FRAG_SIZE, FRAG_SIZE,
            x, y, FRAG_SIZE, FRAG_SIZE)
        }
        ctx.restore()
      })
      drawScanlines(ctx)
    }
  }

  animId = requestAnimationFrame(loop)
}

// ── Mouse handlers ───────────────────────────────────────────────────────
function onMouseMove(e) {
  const canvas = canvasRef.value
  if (!canvas) return
  const rect = canvas.getBoundingClientRect()
  // Map CSS pixel coords → canvas logical coords
  mouseX = (e.clientX - rect.left) * (W / rect.width)
  mouseY = (e.clientY - rect.top)  * (H / rect.height)
}

function onMouseEnter(e) {
  isHovering = true
  glitchActive = false
  clearTimeout(glitchOff)
  onMouseMove(e)
}

function onMouseLeave() {
  isHovering = false
  mouseX = -9999
  mouseY = -9999
}

// ── Auto glitch ──────────────────────────────────────────────────────────
function triggerGlitch() {
  if (phase !== 'settled' || isHovering) return
  glitchActive = true
  clearTimeout(glitchOff)
  glitchOff = setTimeout(() => { glitchActive = false }, 280 + Math.random() * 420)
}

function scheduleGlitch() {
  glitchTimer = setTimeout(() => { triggerGlitch(); scheduleGlitch() },
    2200 + Math.random() * 3200)
}

// ── Lifecycle ─────────────────────────────────────────────────────────────
onMounted(() => {
  const canvas = canvasRef.value
  canvas.width = W; canvas.height = H

  const img = new Image()
  img.onload = () => {
    const off = document.createElement('canvas')
    off.width=W; off.height=H
    const octx=off.getContext('2d',{willReadFrequently:true})
    octx.drawImage(img,0,0,W,H)
    const id=octx.getImageData(0,0,W,H)
    removeBg(id,W,H); octx.putImageData(id,0,0)
    processedCanvas=off
    
    if (props.isVisible) {
      buildFragments()
      phase='reveal'
    } else {
      phase='hidden'
    }
  }
  img.src=props.src
  animId=requestAnimationFrame(loop)
  scheduleGlitch()
})

onUnmounted(() => {
  cancelAnimationFrame(animId)
  clearTimeout(glitchTimer)
  clearTimeout(glitchOff)
})
</script>

<template>
  <div
    class="glitch-wrap"
    @mousemove="onMouseMove"
    @mouseenter="onMouseEnter"
    @mouseleave="onMouseLeave"
  >
    <canvas ref="canvasRef" class="portrait-canvas"></canvas>

    <Transition name="badge">
      <div v-if="isReady" class="portrait-badge">
        <span class="badge-dot"></span>
        <span>IDENTITY_VERIFIED</span>
      </div>
    </Transition>
  </div>
</template>

<style scoped>
.glitch-wrap {
  position: relative;
  width: 300px;
  height: 380px;
  cursor: default;

  flex-shrink: 0;
}


.portrait-canvas {
  display: block;
  width: 300px;
  height: 380px;
  clip-path: polygon(0 0, 100% 0, 100% 90%, 85% 100%, 0 100%);
}

/* Gradient border */
.glitch-wrap::after {
  content: '';
  position: absolute;
  inset: -1px;
  border: 1px solid transparent;
  background:
    linear-gradient(135deg,
      var(--color-accent-cyan, #00fff0),
      transparent 50%,
      var(--color-accent-purple, #a020f0))
    border-box;
  -webkit-mask:
    linear-gradient(#fff 0 0) padding-box,
    linear-gradient(#fff 0 0);
  -webkit-mask-composite: destination-out;
  mask-composite: exclude;
  opacity: 0.35;
  pointer-events: none;
  clip-path: polygon(0 0, 100% 0, 100% 90%, 85% 100%, 0 100%);
  transition: opacity 0.4s;
  z-index: 2;
}
.glitch-wrap:hover::after { opacity: 0.8; }

/* Badge */
.portrait-badge {
  position: absolute;
  bottom: 0; left: 0; right: 15%;
  background: rgba(10,10,10,0.82);
  border: 1px solid var(--color-accent-cyan,#00fff0);
  border-top-color: transparent;
  padding: 0.35rem 0.75rem;
  font-family: var(--font-mono,monospace);
  font-size: 0.62rem;
  color: var(--color-accent-cyan,#00fff0);
  letter-spacing: 0.12em;
  display: flex; align-items: center; gap: 0.5rem;
  z-index: 6;
  backdrop-filter: blur(4px);
}

.badge-dot {
  width: 6px; height: 6px;
  border-radius: 50%;
  background: var(--color-accent-cyan,#00fff0);
  box-shadow: 0 0 6px var(--color-accent-cyan,#00fff0);
  animation: blink 1.5s infinite;
  flex-shrink: 0;
}

@keyframes blink {
  0%,100% { opacity:1; }
  50%      { opacity:0.15; }
}

.badge-enter-active { transition: opacity 0.8s ease, transform 0.8s ease; }
.badge-enter-from   { opacity:0; transform:translateY(6px); }
</style>