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
  gridSize: number
  shapeType: string
  colorPalette: string
  density: number
  randomness: number
  lineWeight: number
  showGrid: boolean
}>()

const canvasRef = ref<HTMLCanvasElement | null>(null)
const CANVAS_WIDTH = 1200
const CANVAS_HEIGHT = 800

const COLOR_PALETTES = {
  primary: ['#FF0000', '#0000FF', '#FFFF00'],
  sykora: ['#E63946', '#F1FAEE', '#A8DADC', '#457B9D', '#1D3557'],
  pastel: ['#FFB3BA', '#FFDFBA', '#FFFFBA', '#BAFFC9', '#BAE1FF'],
  monochrome: ['#000000', '#404040', '#808080', '#C0C0C0', '#FFFFFF'],
  rainbow: ['#FF6B6B', '#FFA500', '#FFD700', '#4ECDC4', '#45B7D1', '#8338EC', '#FF006E'],
  earth: ['#8B4513', '#A0522D', '#D2691E', '#CD853F', '#DEB887', '#F5DEB3']
}

const getRandomColor = (): string => {
  const colors = COLOR_PALETTES[props.colorPalette as keyof typeof COLOR_PALETTES] || COLOR_PALETTES.primary
  return colors[Math.floor(Math.random() * colors.length)]
}

const shouldDrawShape = (): boolean => {
  return Math.random() * 100 < props.density
}

const getRandomOffset = (max: number): number => {
  return (Math.random() - 0.5) * max * (props.randomness / 100)
}

const drawCircle = (ctx: CanvasRenderingContext2D, x: number, y: number, size: number, color: string) => {
  ctx.beginPath()
  ctx.arc(x, y, size / 2, 0, Math.PI * 2)
  ctx.fillStyle = color
  ctx.fill()
  ctx.strokeStyle = '#000000'
  ctx.lineWidth = props.lineWeight
  ctx.stroke()
}

const drawSquare = (ctx: CanvasRenderingContext2D, x: number, y: number, size: number, color: string) => {
  ctx.fillStyle = color
  ctx.fillRect(x - size / 2, y - size / 2, size, size)
  ctx.strokeStyle = '#000000'
  ctx.lineWidth = props.lineWeight
  ctx.strokeRect(x - size / 2, y - size / 2, size, size)
}

const drawTriangle = (ctx: CanvasRenderingContext2D, x: number, y: number, size: number, color: string) => {
  ctx.beginPath()
  ctx.moveTo(x, y - size / 2)
  ctx.lineTo(x + size / 2, y + size / 2)
  ctx.lineTo(x - size / 2, y + size / 2)
  ctx.closePath()
  ctx.fillStyle = color
  ctx.fill()
  ctx.strokeStyle = '#000000'
  ctx.lineWidth = props.lineWeight
  ctx.stroke()
}

const drawLine = (ctx: CanvasRenderingContext2D, x: number, y: number, size: number, color: string) => {
  const angle = Math.random() * Math.PI
  const x1 = x - Math.cos(angle) * size / 2
  const y1 = y - Math.sin(angle) * size / 2
  const x2 = x + Math.cos(angle) * size / 2
  const y2 = y + Math.sin(angle) * size / 2
  
  ctx.beginPath()
  ctx.moveTo(x1, y1)
  ctx.lineTo(x2, y2)
  ctx.strokeStyle = color
  ctx.lineWidth = props.lineWeight * 2
  ctx.lineCap = 'round'
  ctx.stroke()
}

const drawRandomShape = (ctx: CanvasRenderingContext2D, x: number, y: number, size: number, color: string) => {
  const shapes = ['circle', 'square', 'triangle', 'line']
  const shape = shapes[Math.floor(Math.random() * shapes.length)]
  
  switch (shape) {
    case 'circle':
      drawCircle(ctx, x, y, size, color)
      break
    case 'square':
      drawSquare(ctx, x, y, size, color)
      break
    case 'triangle':
      drawTriangle(ctx, x, y, size, color)
      break
    case 'line':
      drawLine(ctx, x, y, size, color)
      break
  }
}

const drawGrid = (ctx: CanvasRenderingContext2D, cellWidth: number, cellHeight: number) => {
  ctx.strokeStyle = 'rgba(128, 128, 128, 0.3)'
  ctx.lineWidth = 1

  // Vertical lines
  for (let i = 0; i <= props.gridSize; i++) {
    const x = i * cellWidth
    ctx.beginPath()
    ctx.moveTo(x, 0)
    ctx.lineTo(x, CANVAS_HEIGHT)
    ctx.stroke()
  }

  // Horizontal lines
  for (let i = 0; i <= props.gridSize; i++) {
    const y = i * cellHeight
    ctx.beginPath()
    ctx.moveTo(0, y)
    ctx.lineTo(CANVAS_WIDTH, y)
    ctx.stroke()
  }
}

const generateArt = () => {
  if (!canvasRef.value) return
  const ctx = canvasRef.value.getContext('2d')
  if (!ctx) return

  // Clear canvas with white background
  ctx.fillStyle = '#FFFFFF'
  ctx.fillRect(0, 0, CANVAS_WIDTH, CANVAS_HEIGHT)

  const cellWidth = CANVAS_WIDTH / props.gridSize
  const cellHeight = CANVAS_HEIGHT / props.gridSize

  // Draw grid if enabled
  if (props.showGrid) {
    drawGrid(ctx, cellWidth, cellHeight)
  }

  // Draw shapes in grid
  for (let row = 0; row < props.gridSize; row++) {
    for (let col = 0; col < props.gridSize; col++) {
      if (!shouldDrawShape()) continue

      const baseX = col * cellWidth + cellWidth / 2
      const baseY = row * cellHeight + cellHeight / 2
      
      // Add random offset
      const x = baseX + getRandomOffset(cellWidth * 0.8)
      const y = baseY + getRandomOffset(cellHeight * 0.8)
      
      // Calculate size with random variation
      const baseSize = Math.min(cellWidth, cellHeight) * 0.7
      const size = baseSize * (0.5 + Math.random() * 0.5)
      
      const color = getRandomColor()

      // Draw shape based on type
      switch (props.shapeType) {
        case 'circles':
          drawCircle(ctx, x, y, size, color)
          break
        case 'squares':
          drawSquare(ctx, x, y, size, color)
          break
        case 'triangles':
          drawTriangle(ctx, x, y, size, color)
          break
        case 'lines':
          drawLine(ctx, x, y, size, color)
          break
        case 'mixed':
          drawRandomShape(ctx, x, y, size, color)
          break
      }
    }
  }
}

onMounted(() => {
  generateArt()
})

watch([
  () => props.gridSize,
  () => props.shapeType,
  () => props.colorPalette,
  () => props.density,
  () => props.randomness,
  () => props.lineWeight,
  () => props.showGrid
], () => {
  generateArt()
})
</script>

