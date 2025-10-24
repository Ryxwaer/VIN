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
  dripDensity: number
  lineThickness: number
  splashSize: number
  colorPalette: string
  layerCount: number
  chaos: number
}>()

const emit = defineEmits<{
  canvasReady: [regenerate: () => void]
}>()

const canvasRef = ref<HTMLCanvasElement | null>(null)
const CANVAS_WIDTH = 1200
const CANVAS_HEIGHT = 800

const COLOR_PALETTES = {
  classic: ['#000000', '#FFFFFF', '#8B4513', '#DAA520', '#4A4A4A'],
  vibrant: ['#FF006E', '#FB5607', '#FFBE0B', '#8338EC', '#3A86FF'],
  pastel: ['#FFB3BA', '#FFDFBA', '#FFFFBA', '#BAFFC9', '#BAE1FF'],
  monochrome: ['#000000', '#2C2C2C', '#4A4A4A', '#6B6B6B', '#8F8F8F'],
  earth: ['#8B4513', '#A0522D', '#D2691E', '#CD853F', '#DEB887']
}

const getRandomColor = (): string => {
  const colors = COLOR_PALETTES[props.colorPalette as keyof typeof COLOR_PALETTES] || COLOR_PALETTES.classic
  return colors[Math.floor(Math.random() * colors.length)]
}

const drawDrip = (ctx: CanvasRenderingContext2D, startX: number, startY: number, color: string) => {
  ctx.strokeStyle = color
  ctx.lineWidth = props.lineThickness * (0.5 + Math.random())
  ctx.lineCap = 'round'
  ctx.globalAlpha = 0.4 + Math.random() * 0.4

  ctx.beginPath()
  ctx.moveTo(startX, startY)

  let x = startX
  let y = startY
  const steps = 20 + Math.random() * 30
  const chaosMultiplier = props.chaos / 100

  for (let i = 0; i < steps; i++) {
    x += (Math.random() - 0.5) * 50 * chaosMultiplier
    y += (Math.random() - 0.5) * 50 * chaosMultiplier
    
    // Keep within bounds
    x = Math.max(0, Math.min(CANVAS_WIDTH, x))
    y = Math.max(0, Math.min(CANVAS_HEIGHT, y))

    if (Math.random() > 0.7) {
      ctx.quadraticCurveTo(
        x + (Math.random() - 0.5) * 100,
        y + (Math.random() - 0.5) * 100,
        x,
        y
      )
    } else {
      ctx.lineTo(x, y)
    }
  }

  ctx.stroke()
}

const drawSplash = (ctx: CanvasRenderingContext2D, x: number, y: number, color: string) => {
  ctx.fillStyle = color
  ctx.globalAlpha = 0.3 + Math.random() * 0.4

  const splashCount = 5 + Math.random() * 10
  for (let i = 0; i < splashCount; i++) {
    const angle = (Math.PI * 2 * i) / splashCount
    const distance = props.splashSize * (0.5 + Math.random() * 0.5)
    const splashX = x + Math.cos(angle) * distance
    const splashY = y + Math.sin(angle) * distance
    const size = 2 + Math.random() * 5

    ctx.beginPath()
    ctx.arc(splashX, splashY, size, 0, Math.PI * 2)
    ctx.fill()
  }
}

const generateArt = () => {
  if (!canvasRef.value) return
  const ctx = canvasRef.value.getContext('2d')
  if (!ctx) return

  // Clear canvas with light background
  ctx.fillStyle = '#F5F5DC'
  ctx.fillRect(0, 0, CANVAS_WIDTH, CANVAS_HEIGHT)

  // Create layers
  for (let layer = 0; layer < props.layerCount; layer++) {
    // Draw drips
    for (let i = 0; i < props.dripDensity / props.layerCount; i++) {
      const startX = Math.random() * CANVAS_WIDTH
      const startY = Math.random() * CANVAS_HEIGHT
      const color = getRandomColor()
      drawDrip(ctx, startX, startY, color)
    }

    // Draw splashes
    const splashCount = props.dripDensity / (props.layerCount * 2)
    for (let i = 0; i < splashCount; i++) {
      const x = Math.random() * CANVAS_WIDTH
      const y = Math.random() * CANVAS_HEIGHT
      const color = getRandomColor()
      drawSplash(ctx, x, y, color)
    }
  }

  ctx.globalAlpha = 1
}

onMounted(() => {
  generateArt()
  emit('canvasReady', generateArt)
})

// Watch for significant prop changes
watch([
  () => props.dripDensity,
  () => props.lineThickness,
  () => props.splashSize,
  () => props.colorPalette,
  () => props.layerCount,
  () => props.chaos
], () => {
  generateArt()
})
</script>

