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
  text: string
  density: number
  fontSize: number
  rotation: number
  colorScheme: string
  animationSpeed: number
}>()

const canvasRef = ref<HTMLCanvasElement | null>(null)
const CANVAS_WIDTH = 1200
const CANVAS_HEIGHT = 800

interface Letter {
  char: string
  x: number
  y: number
  rotation: number
  size: number
  color: string
  velocity: { x: number; y: number }
}

const LETTERS = ref<Letter[]>([])

const COLOR_SCHEMES = {
  rainbow: ['#FF6B6B', '#4ECDC4', '#45B7D1', '#FFA07A', '#98D8C8', '#F7DC6F'],
  monochrome: ['#FFFFFF', '#E0E0E0', '#C0C0C0', '#A0A0A0', '#808080', '#606060'],
  warm: ['#FF6B6B', '#FFA07A', '#FFD93D', '#FF8E53', '#F95738', '#EE6055'],
  cool: ['#4ECDC4', '#45B7D1', '#5F9DF7', '#7E8CE0', '#A8DADC', '#457B9D'],
  neon: ['#FF006E', '#00F5FF', '#FFBE0B', '#8338EC', '#3A86FF', '#FB5607']
}

const getRandomColor = (scheme: string): string => {
  const colors = COLOR_SCHEMES[scheme as keyof typeof COLOR_SCHEMES] || COLOR_SCHEMES.rainbow
  return colors[Math.floor(Math.random() * colors.length)]
}

const generateLetters = () => {
  LETTERS.value = []
  const chars = props.text.split('')
  
  for (let i = 0; i < props.density; i++) {
    const char = chars[Math.floor(Math.random() * chars.length)]
    LETTERS.value.push({
      char,
      x: Math.random() * CANVAS_WIDTH,
      y: Math.random() * CANVAS_HEIGHT,
      rotation: Math.random() * 360,
      size: props.fontSize + (Math.random() - 0.5) * 20,
      color: getRandomColor(props.colorScheme),
      velocity: {
        x: (Math.random() - 0.5) * 0.5,
        y: (Math.random() - 0.5) * 0.5
      }
    })
  }
}

const draw = () => {
  if (!canvasRef.value) return
  const ctx = canvasRef.value.getContext('2d')
  if (!ctx) return

  // Clear canvas with dark background
  ctx.fillStyle = '#1a1a1a'
  ctx.fillRect(0, 0, CANVAS_WIDTH, CANVAS_HEIGHT)

  // Draw letters
  LETTERS.value.forEach(letter => {
    ctx.save()
    ctx.translate(letter.x, letter.y)
    ctx.rotate((letter.rotation + props.rotation) * Math.PI / 180)
    
    ctx.font = `${letter.size}px Arial, sans-serif`
    ctx.fillStyle = letter.color
    ctx.textAlign = 'center'
    ctx.textBaseline = 'middle'
    ctx.globalAlpha = 0.7
    
    ctx.fillText(letter.char, 0, 0)
    ctx.restore()

    // Animate if speed > 0
    if (props.animationSpeed > 0) {
      letter.x += letter.velocity.x * props.animationSpeed
      letter.y += letter.velocity.y * props.animationSpeed
      letter.rotation += 0.5

      // Wrap around edges
      if (letter.x < 0) letter.x = CANVAS_WIDTH
      if (letter.x > CANVAS_WIDTH) letter.x = 0
      if (letter.y < 0) letter.y = CANVAS_HEIGHT
      if (letter.y > CANVAS_HEIGHT) letter.y = 0
    }
  })
}

let animationFrame: number

const animate = () => {
  draw()
  animationFrame = requestAnimationFrame(animate)
}

onMounted(() => {
  generateLetters()
  animate()
})

onUnmounted(() => {
  if (animationFrame) {
    cancelAnimationFrame(animationFrame)
  }
})

// Watch for changes in props
watch([() => props.density, () => props.text, () => props.colorScheme], () => {
  generateLetters()
})

watch([() => props.fontSize, () => props.rotation, () => props.animationSpeed], () => {
  draw()
})
</script>

