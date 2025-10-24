<template>
  <div class="space-y-8">
    <!-- Header -->
    <div class="motion-preset-fade-lg">
      <h1 class="text-4xl md:text-5xl font-bold mb-4 bg-linear-to-r from-red-400 to-orange-400 bg-clip-text text-transparent">
        Digital Improvisation
      </h1>
      <p class="text-lg text-gray-300 max-w-3xl">
        Inspired by Jackson Pollock's revolutionary drip painting technique. Create spontaneous,
        energetic compositions with flowing lines and spontaneous splashes of color.
      </p>
    </div>

    <!-- Main Content Grid -->
    <div class="grid grid-cols-1 lg:grid-cols-3 gap-8">
      <!-- Canvas Area (2/3) -->
      <div class="lg:col-span-2">
        <div class="bg-gray-800/50 rounded-2xl p-6 border border-gray-700 motion-preset-slide-right">
          <ArtPollockCanvas
            :dripDensity="DRIP_DENSITY"
            :lineThickness="LINE_THICKNESS"
            :splashSize="SPLASH_SIZE"
            :colorPalette="COLOR_PALETTE"
            :layerCount="LAYER_COUNT"
            :chaos="CHAOS"
            @canvas-ready="handleCanvasReady"
          />
        </div>
      </div>

      <!-- Controls Panel (1/3) -->
      <div class="lg:col-span-1">
        <div class="bg-gray-800/50 rounded-2xl p-6 border border-gray-700 space-y-6 motion-preset-slide-left sticky top-24">
          <h2 class="text-2xl font-bold mb-4">Controls</h2>

          <!-- Drip Density -->
          <div>
            <label class="block text-sm font-medium mb-2">
              Drip Density: {{ DRIP_DENSITY }}
            </label>
            <input
              v-model.number="DRIP_DENSITY"
              type="range"
              min="50"
              max="500"
              class="w-full"
            />
          </div>

          <!-- Line Thickness -->
          <div>
            <label class="block text-sm font-medium mb-2">
              Line Thickness: {{ LINE_THICKNESS }}px
            </label>
            <input
              v-model.number="LINE_THICKNESS"
              type="range"
              min="1"
              max="20"
              class="w-full"
            />
          </div>

          <!-- Splash Size -->
          <div>
            <label class="block text-sm font-medium mb-2">
              Splash Size: {{ SPLASH_SIZE }}
            </label>
            <input
              v-model.number="SPLASH_SIZE"
              type="range"
              min="5"
              max="50"
              class="w-full"
            />
          </div>

          <!-- Layer Count -->
          <div>
            <label class="block text-sm font-medium mb-2">
              Layers: {{ LAYER_COUNT }}
            </label>
            <input
              v-model.number="LAYER_COUNT"
              type="range"
              min="1"
              max="10"
              class="w-full"
            />
          </div>

          <!-- Chaos -->
          <div>
            <label class="block text-sm font-medium mb-2">
              Chaos: {{ CHAOS }}%
            </label>
            <input
              v-model.number="CHAOS"
              type="range"
              min="0"
              max="100"
              class="w-full"
            />
          </div>

          <!-- Color Palette -->
          <div>
            <label class="block text-sm font-medium mb-2">Color Palette</label>
            <USelect
              v-model="COLOR_PALETTE"
              :options="colorPalettes"
            />
          </div>

          <!-- Action Buttons -->
          <div class="space-y-2 pt-4">
            <UButton
              @click="regenerate"
              block
              color="primary"
              variant="outline"
            >
              🎨 Regenerate
            </UButton>
            <UButton
              @click="randomize"
              block
              color="primary"
              variant="outline"
            >
              🎲 Randomize
            </UButton>
            <UButton
              @click="downloadArt"
              block
              color="primary"
            >
              💾 Download
            </UButton>
          </div>
        </div>
      </div>
    </div>

    <!-- Info Section -->
    <div class="bg-gray-800/30 rounded-2xl p-6 motion-preset-fade-lg">
      <h3 class="text-xl font-bold mb-3">About Pollock's Technique</h3>
      <p class="text-gray-300 mb-4">
        Jackson Pollock pioneered the "drip painting" technique in the 1940s, creating masterpieces
        by dripping, pouring, and splattering paint onto canvases laid on the floor. This method
        emphasized spontaneous, subconscious creation and physical engagement with the artwork.
      </p>
      <p class="text-gray-400 text-sm">
        <strong>Key Work:</strong> "No. 5, 1948" - One of the most expensive paintings ever sold
      </p>
    </div>
  </div>
</template>

<script setup lang="ts">
const DRIP_DENSITY = ref(200)
const LINE_THICKNESS = ref(3)
const SPLASH_SIZE = ref(15)
const COLOR_PALETTE = ref('classic')
const LAYER_COUNT = ref(5)
const CHAOS = ref(50)

const canvasReadyCallback = ref<(() => void) | null>(null)

const colorPalettes = [
  { value: 'classic', label: 'Pollock Classic' },
  { value: 'vibrant', label: 'Vibrant' },
  { value: 'pastel', label: 'Pastel' },
  { value: 'monochrome', label: 'Monochrome' },
  { value: 'earth', label: 'Earth Tones' }
]

const handleCanvasReady = (regenerateFn: () => void) => {
  canvasReadyCallback.value = regenerateFn
}

const regenerate = () => {
  if (canvasReadyCallback.value) {
    canvasReadyCallback.value()
  }
}

const randomize = () => {
  DRIP_DENSITY.value = Math.floor(Math.random() * 400) + 100
  LINE_THICKNESS.value = Math.floor(Math.random() * 15) + 2
  SPLASH_SIZE.value = Math.floor(Math.random() * 40) + 10
  LAYER_COUNT.value = Math.floor(Math.random() * 8) + 2
  CHAOS.value = Math.floor(Math.random() * 100)
  COLOR_PALETTE.value = colorPalettes[Math.floor(Math.random() * colorPalettes.length)].value
  
  nextTick(() => regenerate())
}

const downloadArt = () => {
  const canvas = document.querySelector('canvas')
  if (canvas) {
    const link = document.createElement('a')
    link.download = `pollock-${Date.now()}.png`
    link.href = canvas.toDataURL()
    link.click()
  }
}

useHead({
  title: 'Digital Improvisation - Modern Art Studio',
  meta: [
    { name: 'description', content: 'Create Pollock-inspired drip paintings with digital tools' }
  ]
})
</script>

