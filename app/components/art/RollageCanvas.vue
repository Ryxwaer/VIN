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
  stripCount: number
  stripWidth: number
  rotationAngle: number
  overlap: number
  colorMode: string
  pattern: string
}>()

const canvasRef = ref<HTMLCanvasElement | null>(null)
const CANVAS_WIDTH = 1200
const CANVAS_HEIGHT = 800

const COLOR_MODES = {
  gradient: (index: number, total: number) => {
    const hue = (index / total) * 360
    return `hsl(${hue}, 70%, 60%)`
  },
  rainbow: (index: number, total: number) => {
    const colors = ['#FF6B6B', '#FFA500', '#FFD700', '#4ECDC4', '#45B7D1', '#8338EC']
    return colors[index % colors.length]
  },
  monochrome: (index: number, total: number) => {
    const brightness = 30 + (index / total) * 50
    return `hsl(0, 0%, ${brightness}%)`
  },
  complementary: (index: number, total: number) => {
    const hue = index % 2 === 0 ? 200 : 20
    return `hsl(${hue}, 70%, ${50 + (index / total) * 20}%)`
  },
  analogous: (index: number, total: number) => {
    const baseHue = 200
    const hue = baseHue + (index / total) * 60
    return `hsl(${hue}, 70%, 60%)`
  }
}

const getColor = (index: number, total: number): string => {
  const colorFn = COLOR_MODES[props.colorMode as keyof typeof COLOR_MODES] || COLOR_MODES.gradient
  return colorFn(index, total)
}

const drawVerticalStrips = (ctx: CanvasRenderingContext2D) => {
  const effectiveWidth = props.stripWidth * (1 - props.overlap / 100)
  
  for (let i = 0; i < props.stripCount; i++) {
    const x = (i * effectiveWidth) % CANVAS_WIDTH
    const color = getColor(i, props.stripCount)
    
    ctx.fillStyle = color
    ctx.globalAlpha = 0.8
    
    ctx.save()
    ctx.translate(x + props.stripWidth / 2, CANVAS_HEIGHT / 2)
    ctx.rotate((props.rotationAngle * Math.PI) / 180)
    
    // Add 3D effect with shadows
    ctx.shadowColor = 'rgba(0, 0, 0, 0.3)'
    ctx.shadowBlur = 10
    ctx.shadowOffsetX = 5
    ctx.shadowOffsetY = 5
    
    ctx.fillRect(-props.stripWidth / 2, -CANVAS_HEIGHT, props.stripWidth, CANVAS_HEIGHT * 2)
    ctx.restore()
  }
}

const drawHorizontalStrips = (ctx: CanvasRenderingContext2D) => {
  const effectiveHeight = props.stripWidth * (1 - props.overlap / 100)
  
  for (let i = 0; i < props.stripCount; i++) {
    const y = (i * effectiveHeight) % CANVAS_HEIGHT
    const color = getColor(i, props.stripCount)
    
    ctx.fillStyle = color
    ctx.globalAlpha = 0.8
    
    ctx.save()
    ctx.translate(CANVAS_WIDTH / 2, y + props.stripWidth / 2)
    ctx.rotate((props.rotationAngle * Math.PI) / 180)
    
    ctx.shadowColor = 'rgba(0, 0, 0, 0.3)'
    ctx.shadowBlur = 10
    ctx.shadowOffsetX = 5
    ctx.shadowOffsetY = 5
    
    ctx.fillRect(-CANVAS_WIDTH, -props.stripWidth / 2, CANVAS_WIDTH * 2, props.stripWidth)
    ctx.restore()
  }
}

const drawDiagonalStrips = (ctx: CanvasRenderingContext2D) => {
  const effectiveWidth = props.stripWidth * (1 - props.overlap / 100)
  const diagonal = Math.sqrt(CANVAS_WIDTH ** 2 + CANVAS_HEIGHT ** 2)
  
  for (let i = 0; i < props.stripCount; i++) {
    const offset = (i * effectiveWidth) - diagonal / 2
    const color = getColor(i, props.stripCount)
    
    ctx.fillStyle = color
    ctx.globalAlpha = 0.8
    
    ctx.save()
    ctx.translate(CANVAS_WIDTH / 2, CANVAS_HEIGHT / 2)
    ctx.rotate((45 + props.rotationAngle) * Math.PI / 180)
    
    ctx.shadowColor = 'rgba(0, 0, 0, 0.3)'
    ctx.shadowBlur = 10
    ctx.shadowOffsetX = 5
    ctx.shadowOffsetY = 5
    
    ctx.fillRect(offset, -diagonal, props.stripWidth, diagonal * 2)
    ctx.restore()
  }
}

const drawWovenPattern = (ctx: CanvasRenderingContext2D) => {
  const effectiveWidth = props.stripWidth * (1 - props.overlap / 100)
  
  // Vertical strips
  for (let i = 0; i < props.stripCount / 2; i++) {
    const x = (i * effectiveWidth * 2) % CANVAS_WIDTH
    const color = getColor(i * 2, props.stripCount)
    
    ctx.fillStyle = color
    ctx.globalAlpha = 0.8
    ctx.fillRect(x, 0, props.stripWidth, CANVAS_HEIGHT)
  }
  
  // Horizontal strips
  for (let i = 0; i < props.stripCount / 2; i++) {
    const y = (i * effectiveWidth * 2) % CANVAS_HEIGHT
    const color = getColor(i * 2 + 1, props.stripCount)
    
    ctx.fillStyle = color
    ctx.globalAlpha = 0.7
    ctx.fillRect(0, y, CANVAS_WIDTH, props.stripWidth)
  }
}

const drawConcentricPattern = (ctx: CanvasRenderingContext2D) => {
  const centerX = CANVAS_WIDTH / 2
  const centerY = CANVAS_HEIGHT / 2
  const maxRadius = Math.min(CANVAS_WIDTH, CANVAS_HEIGHT) / 2
  
  for (let i = props.stripCount - 1; i >= 0; i--) {
    const radius = (i / props.stripCount) * maxRadius
    const color = getColor(i, props.stripCount)
    
    ctx.fillStyle = color
    ctx.globalAlpha = 0.8
    
    ctx.beginPath()
    ctx.arc(centerX, centerY, radius + props.stripWidth, 0, Math.PI * 2)
    ctx.arc(centerX, centerY, radius, 0, Math.PI * 2, true)
    ctx.fill()
  }
}

const generateArt = () => {
  if (!canvasRef.value) return
  const ctx = canvasRef.value.getContext('2d')
  if (!ctx) return

  // Clear canvas with base color
  ctx.fillStyle = '#2a2a2a'
  ctx.fillRect(0, 0, CANVAS_WIDTH, CANVAS_HEIGHT)

  // Reset transformations
  ctx.setTransform(1, 0, 0, 1, 0, 0)

  // Draw pattern based on selected type
  switch (props.pattern) {
    case 'vertical':
      drawVerticalStrips(ctx)
      break
    case 'horizontal':
      drawHorizontalStrips(ctx)
      break
    case 'diagonal':
      drawDiagonalStrips(ctx)
      break
    case 'woven':
      drawWovenPattern(ctx)
      break
    case 'concentric':
      drawConcentricPattern(ctx)
      break
  }

  ctx.globalAlpha = 1
}

onMounted(() => {
  generateArt()
})

watch([
  () => props.stripCount,
  () => props.stripWidth,
  () => props.rotationAngle,
  () => props.overlap,
  () => props.colorMode,
  () => props.pattern
], () => {
  generateArt()
})
</script>

