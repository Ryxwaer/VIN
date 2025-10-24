<template>
  <div class="space-y-8">
    <!-- Header -->
    <div class="motion-preset-fade-lg">
      <h1 class="text-4xl md:text-5xl font-bold mb-4 bg-linear-to-r from-yellow-400 to-amber-400 bg-clip-text text-transparent">
        Geometric Graphics
      </h1>
      <p class="text-lg text-gray-300 max-w-3xl">
        Inspired by Zdenek Sýkora's systematic approach to geometric art. Create structured compositions
        using algorithmic patterns, mathematical precision, and harmonious color relationships.
      </p>
    </div>

    <!-- Main Content Grid -->
    <div class="grid grid-cols-1 lg:grid-cols-3 gap-8">
      <!-- Canvas Area (2/3) -->
      <div class="lg:col-span-2">
        <div class="bg-gray-800/50 rounded-2xl p-6 border border-gray-700 motion-preset-slide-right">
          <ArtGeometricCanvas
            :gridSize="GRID_SIZE"
            :shapeType="SHAPE_TYPE"
            :colorPalette="COLOR_PALETTE"
            :density="DENSITY"
            :randomness="RANDOMNESS"
            :lineWeight="LINE_WEIGHT"
            :showGrid="SHOW_GRID"
          />
        </div>
      </div>

      <!-- Controls Panel (1/3) -->
      <div class="lg:col-span-1">
        <div class="bg-gray-800/50 rounded-2xl p-6 border border-gray-700 space-y-6 motion-preset-slide-left sticky top-24">
          <h2 class="text-2xl font-bold mb-4">Controls</h2>

          <!-- Grid Size -->
          <div>
            <label class="block text-sm font-medium mb-2">
              Grid Size: {{ GRID_SIZE }}x{{ GRID_SIZE }}
            </label>
            <input
              v-model.number="GRID_SIZE"
              type="range"
              min="5"
              max="50"
              class="w-full"
            />
          </div>

          <!-- Shape Type -->
          <div>
            <label class="block text-sm font-medium mb-2">Shape Type</label>
            <USelect
              v-model="SHAPE_TYPE"
              :options="shapeTypes"
            />
          </div>

          <!-- Density -->
          <div>
            <label class="block text-sm font-medium mb-2">
              Density: {{ DENSITY }}%
            </label>
            <input
              v-model.number="DENSITY"
              type="range"
              min="10"
              max="100"
              class="w-full"
            />
          </div>

          <!-- Randomness -->
          <div>
            <label class="block text-sm font-medium mb-2">
              Randomness: {{ RANDOMNESS }}%
            </label>
            <input
              v-model.number="RANDOMNESS"
              type="range"
              min="0"
              max="100"
              class="w-full"
            />
          </div>

          <!-- Line Weight -->
          <div>
            <label class="block text-sm font-medium mb-2">
              Line Weight: {{ LINE_WEIGHT }}px
            </label>
            <input
              v-model.number="LINE_WEIGHT"
              type="range"
              min="1"
              max="10"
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

          <!-- Show Grid Toggle -->
          <div class="flex items-center justify-between">
            <label class="text-sm font-medium">Show Grid</label>
            <UToggle v-model="SHOW_GRID" />
          </div>

          <!-- Action Buttons -->
          <div class="space-y-2 pt-4">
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
      <h3 class="text-xl font-bold mb-3">About Zdenek Sýkora</h3>
      <p class="text-gray-300 mb-4">
        Zdenek Sýkora (1920-2011) was a Czech painter who pioneered computer-assisted art in the 1960s.
        He developed systematic methods for creating geometric compositions, combining mathematical precision
        with artistic intuition. His "Structure" series used algorithms to generate complex patterns while
        maintaining visual harmony.
      </p>
      <p class="text-gray-400 text-sm">
        <strong>Key Series:</strong> "Lines" (1970s-80s) and "Structure" (1960s-90s)
      </p>
    </div>
  </div>
</template>

<script setup lang="ts">
const GRID_SIZE = ref(20)
const SHAPE_TYPE = ref('mixed')
const COLOR_PALETTE = ref('primary')
const DENSITY = ref(70)
const RANDOMNESS = ref(40)
const LINE_WEIGHT = ref(2)
const SHOW_GRID = ref(false)

const shapeTypes = [
  { value: 'circles', label: 'Circles' },
  { value: 'squares', label: 'Squares' },
  { value: 'triangles', label: 'Triangles' },
  { value: 'lines', label: 'Lines' },
  { value: 'mixed', label: 'Mixed' }
]

const colorPalettes = [
  { value: 'primary', label: 'Primary Colors' },
  { value: 'sykora', label: 'Sýkora Classic' },
  { value: 'pastel', label: 'Pastel' },
  { value: 'monochrome', label: 'Monochrome' },
  { value: 'rainbow', label: 'Rainbow' },
  { value: 'earth', label: 'Earth Tones' }
]

const randomize = () => {
  GRID_SIZE.value = Math.floor(Math.random() * 40) + 10
  SHAPE_TYPE.value = shapeTypes[Math.floor(Math.random() * shapeTypes.length)].value
  COLOR_PALETTE.value = colorPalettes[Math.floor(Math.random() * colorPalettes.length)].value
  DENSITY.value = Math.floor(Math.random() * 80) + 20
  RANDOMNESS.value = Math.floor(Math.random() * 100)
  LINE_WEIGHT.value = Math.floor(Math.random() * 8) + 1
  SHOW_GRID.value = Math.random() > 0.7
}

const downloadArt = () => {
  const canvas = document.querySelector('canvas')
  if (canvas) {
    const link = document.createElement('a')
    link.download = `geometric-${Date.now()}.png`
    link.href = canvas.toDataURL()
    link.click()
  }
}

useHead({
  title: 'Geometric Graphics - Modern Art Studio',
  meta: [
    { name: 'description', content: 'Create systematic geometric patterns inspired by Zdenek Sýkora' }
  ]
})
</script>

