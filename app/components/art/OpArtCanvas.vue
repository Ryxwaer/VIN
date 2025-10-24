<template>
  <div class="relative w-full">
    <canvas
      ref="canvasRef"
      class="w-full rounded-lg shadow-2xl"
      :width="CANVAS_WIDTH"
      :height="CANVAS_HEIGHT"
    />
  </div>
</template>

<script setup lang="ts">
const props = defineProps<{
  pattern: string
  complexity: number
  waveAmplitude: number
  scale: number
  colorScheme: string
  animate: boolean
  animationSpeed: number
}>()

const canvasRef = ref<HTMLCanvasElement | null>(null)
const CANVAS_WIDTH = 1200
const CANVAS_HEIGHT = 800
const animationFrame = ref<number | null>(null)
const animationOffset = ref(0)

const COLOR_SCHEMES = {
  blackwhite: ['#000000', '#FFFFFF'],
  complementary: ['#FF6B6B', '#4ECDC4'],
  triadic: ['#FF6B6B', '#4ECDC4', '#FFD93D'],
  vibrant: ['#FF006E', '#8338EC', '#3A86FF', '#FFBE0B'],
  psychedelic: ['#FF006E', '#00F5FF', '#FFBE0B', '#8338EC', '#FB5607', '#39FF14']
}

const getColors = () => {
  return COLOR_SCHEMES[props.colorScheme as keyof typeof COLOR_SCHEMES] || COLOR_SCHEMES.blackwhite
}

const drawCircles = (ctx: CanvasRenderingContext2D, offset: number = 0) => {
  const centerX = CANVAS_WIDTH / 2
  const centerY = CANVAS_HEIGHT / 2
  const maxRadius = Math.min(CANVAS_WIDTH, CANVAS_HEIGHT) / 2
  const colors = getColors()

  for (let i = 0; i < props.complexity; i++) {
    const radius = ((i + offset) / props.complexity) * maxRadius
    const waveOffset = Math.sin((i + offset) * 0.3) * props.waveAmplitude
    
    ctx.beginPath()
    ctx.arc(centerX, centerY, radius + waveOffset, 0, Math.PI * 2)
    ctx.strokeStyle = colors[i % colors.length]
    ctx.lineWidth = props.scale / 5
    ctx.stroke()
  }
}

const drawWaves = (ctx: CanvasRenderingContext2D, offset: number = 0) => {
  const colors = getColors()
  const spacing = CANVAS_HEIGHT / props.complexity

  for (let i = 0; i < props.complexity; i++) {
    ctx.beginPath()
    ctx.strokeStyle = colors[i % colors.length]
    ctx.lineWidth = props.scale / 5

    for (let x = 0; x <= CANVAS_WIDTH; x += 5) {
      const y = i * spacing + 
                Math.sin((x + offset * props.animationSpeed) * 0.02 + i * 0.5) * props.waveAmplitude +
                Math.sin((x + offset * props.animationSpeed) * 0.01) * (props.waveAmplitude / 2)
      
      if (x === 0) {
        ctx.moveTo(x, y)
      } else {
        ctx.lineTo(x, y)
      }
    }
    ctx.stroke()
  }
}

const drawSquares = (ctx: CanvasRenderingContext2D, offset: number = 0) => {
  const colors = getColors()
  const gridSize = Math.floor(Math.sqrt(props.complexity))
  const cellWidth = CANVAS_WIDTH / gridSize
  const cellHeight = CANVAS_HEIGHT / gridSize

  for (let row = 0; row < gridSize; row++) {
    for (let col = 0; col < gridSize; col++) {
      const x = col * cellWidth
      const y = row * cellHeight
      const distFromCenter = Math.sqrt(
        Math.pow(col - gridSize / 2, 2) + Math.pow(row - gridSize / 2, 2)
      )
      
      const waveOffset = Math.sin(distFromCenter * 0.5 + offset * 0.1) * props.waveAmplitude
      const size = (props.scale / 100) * Math.min(cellWidth, cellHeight) + waveOffset
      
      ctx.fillStyle = colors[(row + col + Math.floor(offset)) % colors.length]
      ctx.fillRect(
        x + (cellWidth - size) / 2,
        y + (cellHeight - size) / 2,
        size,
        size
      )
    }
  }
}

const drawSpiral = (ctx: CanvasRenderingContext2D, offset: number = 0) => {
  const centerX = CANVAS_WIDTH / 2
  const centerY = CANVAS_HEIGHT / 2
  const colors = getColors()

  ctx.strokeStyle = colors[0]
  ctx.lineWidth = props.scale / 5

  for (let i = 0; i < props.complexity * 50; i++) {
    const angle = i * 0.1 + offset * 0.05
    const radius = (i / 10) * (props.scale / 10) + 
                   Math.sin(angle * 0.5) * props.waveAmplitude
    
    const x = centerX + Math.cos(angle) * radius
    const y = centerY + Math.sin(angle) * radius

    if (i === 0) {
      ctx.beginPath()
      ctx.moveTo(x, y)
    } else {
      ctx.strokeStyle = colors[Math.floor(i / 50) % colors.length]
      ctx.lineTo(x, y)
      if (i % 50 === 0) {
        ctx.stroke()
        ctx.beginPath()
        ctx.moveTo(x, y)
      }
    }
  }
  ctx.stroke()
}

const drawCheckerboard = (ctx: CanvasRenderingContext2D, offset: number = 0) => {
  const colors = getColors()
  const cellSize = props.scale
  const cols = Math.ceil(CANVAS_WIDTH / cellSize)
  const rows = Math.ceil(CANVAS_HEIGHT / cellSize)

  for (let row = 0; row < rows; row++) {
    for (let col = 0; col < cols; col++) {
      const x = col * cellSize
      const y = row * cellSize
      
      // Calculate distortion
      const distFromCenter = Math.sqrt(
        Math.pow(x + cellSize / 2 - CANVAS_WIDTH / 2, 2) +
        Math.pow(y + cellSize / 2 - CANVAS_HEIGHT / 2, 2)
      )
      
      const warp = Math.sin((distFromCenter / 50) + offset * 0.1) * props.waveAmplitude
      
      const isEven = (row + col) % 2 === 0
      ctx.fillStyle = colors[isEven ? 0 : 1]
      
      ctx.save()
      ctx.translate(x + cellSize / 2, y + cellSize / 2)
      ctx.rotate(warp * 0.02)
      ctx.fillRect(-cellSize / 2, -cellSize / 2, cellSize, cellSize)
      ctx.restore()
    }
  }
}

const draw = () => {
  if (!canvasRef.value) return
  const ctx = canvasRef.value.getContext('2d')
  if (!ctx) return

  // Clear canvas
  ctx.fillStyle = '#FFFFFF'
  ctx.fillRect(0, 0, CANVAS_WIDTH, CANVAS_HEIGHT)

  const offset = props.animate ? animationOffset.value : 0

  switch (props.pattern) {
    case 'circles':
      drawCircles(ctx, offset)
      break
    case 'waves':
      drawWaves(ctx, offset)
      break
    case 'squares':
      drawSquares(ctx, offset)
      break
    case 'spiral':
      drawSpiral(ctx, offset)
      break
    case 'checkerboard':
      drawCheckerboard(ctx, offset)
      break
  }
}

const animate = () => {
  if (props.animate) {
    animationOffset.value += props.animationSpeed * 0.1
    draw()
    animationFrame.value = requestAnimationFrame(animate)
  }
}

onMounted(() => {
  draw()
  if (props.animate) {
    animate()
  }
})

onUnmounted(() => {
  if (animationFrame.value) {
    cancelAnimationFrame(animationFrame.value)
  }
})

watch([
  () => props.pattern,
  () => props.complexity,
  () => props.waveAmplitude,
  () => props.scale,
  () => props.colorScheme
], () => {
  animationOffset.value = 0
  draw()
})

watch(() => props.animate, (newVal) => {
  if (newVal) {
    animate()
  } else {
    if (animationFrame.value) {
      cancelAnimationFrame(animationFrame.value)
      animationFrame.value = null
    }
    draw()
  }
})

watch(() => props.animationSpeed, () => {
  if (props.animate) {
    draw()
  }
})
</script>

