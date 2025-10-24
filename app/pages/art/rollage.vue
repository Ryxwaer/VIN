<template>
  <div class="space-y-8">
    <!-- Header -->
    <div class="motion-preset-fade-lg">
      <h1 class="text-4xl md:text-5xl font-bold mb-4 bg-linear-to-r from-green-400 to-emerald-400 bg-clip-text text-transparent">
        Rollage
      </h1>
      <p class="text-lg text-gray-300 max-w-3xl">
        Inspired by Jiří Kolář's unique collage technique. Create layered compositions with
        rolled, folded, and interwoven visual elements that transform familiar imagery into abstract forms.
      </p>
    </div>

    <!-- Main Content Grid -->
    <div class="grid grid-cols-1 lg:grid-cols-3 gap-8">
      <!-- Canvas Area (2/3) -->
      <div class="lg:col-span-2">
        <div class="bg-gray-800/50 rounded-2xl p-6 border border-gray-700 motion-preset-slide-right">
          <ArtRollageCanvas
            :stripCount="STRIP_COUNT"
            :stripWidth="STRIP_WIDTH"
            :rotationAngle="ROTATION_ANGLE"
            :overlap="OVERLAP"
            :colorMode="COLOR_MODE"
            :pattern="PATTERN"
          />
        </div>
      </div>

      <!-- Controls Panel (1/3) -->
      <div class="lg:col-span-1">
        <div class="bg-gray-800/50 rounded-2xl p-6 border border-gray-700 space-y-6 motion-preset-slide-left sticky top-24">
          <h2 class="text-2xl font-bold mb-4">Controls</h2>

          <!-- Strip Count -->
          <div>
            <label class="block text-sm font-medium mb-2">
              Strip Count: {{ STRIP_COUNT }}
            </label>
            <input
              v-model.number="STRIP_COUNT"
              type="range"
              min="5"
              max="50"
              class="w-full"
            />
          </div>

          <!-- Strip Width -->
          <div>
            <label class="block text-sm font-medium mb-2">
              Strip Width: {{ STRIP_WIDTH }}px
            </label>
            <input
              v-model.number="STRIP_WIDTH"
              type="range"
              min="10"
              max="100"
              class="w-full"
            />
          </div>

          <!-- Rotation Angle -->
          <div>
            <label class="block text-sm font-medium mb-2">
              Rotation: {{ ROTATION_ANGLE }}°
            </label>
            <input
              v-model.number="ROTATION_ANGLE"
              type="range"
              min="0"
              max="360"
              class="w-full"
            />
          </div>

          <!-- Overlap -->
          <div>
            <label class="block text-sm font-medium mb-2">
              Overlap: {{ OVERLAP }}%
            </label>
            <input
              v-model.number="OVERLAP"
              type="range"
              min="0"
              max="50"
              class="w-full"
            />
          </div>

          <!-- Pattern -->
          <div>
            <label class="block text-sm font-medium mb-2">Pattern</label>
            <USelect
              v-model="PATTERN"
              :options="patterns"
            />
          </div>

          <!-- Color Mode -->
          <div>
            <label class="block text-sm font-medium mb-2">Color Mode</label>
            <USelect
              v-model="COLOR_MODE"
              :options="colorModes"
            />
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
      <h3 class="text-xl font-bold mb-3">About Rollage</h3>
      <p class="text-gray-300 mb-4">
        Rollage (Roláž) is a unique collage technique invented by Czech artist Jiří Kolář in the 1960s.
        It involves cutting images into strips, rolling or folding them, and then reassembling them to create
        new layered compositions. This method transforms familiar visual elements into complex, multi-dimensional artworks.
      </p>
      <p class="text-gray-400 text-sm">
        <strong>Artist:</strong> Jiří Kolář (1914-2002) - Czech poet and visual artist
      </p>
    </div>
  </div>
</template>

<script setup lang="ts">
const STRIP_COUNT = ref(20)
const STRIP_WIDTH = ref(40)
const ROTATION_ANGLE = ref(45)
const OVERLAP = ref(10)
const COLOR_MODE = ref('gradient')
const PATTERN = ref('vertical')

const patterns = [
  { value: 'vertical', label: 'Vertical Strips' },
  { value: 'horizontal', label: 'Horizontal Strips' },
  { value: 'diagonal', label: 'Diagonal Strips' },
  { value: 'woven', label: 'Woven' },
  { value: 'concentric', label: 'Concentric' }
]

const colorModes = [
  { value: 'gradient', label: 'Gradient' },
  { value: 'rainbow', label: 'Rainbow' },
  { value: 'monochrome', label: 'Monochrome' },
  { value: 'complementary', label: 'Complementary' },
  { value: 'analogous', label: 'Analogous' }
]

const randomize = () => {
  STRIP_COUNT.value = Math.floor(Math.random() * 40) + 10
  STRIP_WIDTH.value = Math.floor(Math.random() * 80) + 15
  ROTATION_ANGLE.value = Math.floor(Math.random() * 360)
  OVERLAP.value = Math.floor(Math.random() * 50)
  COLOR_MODE.value = colorModes[Math.floor(Math.random() * colorModes.length)].value
  PATTERN.value = patterns[Math.floor(Math.random() * patterns.length)].value
}

const downloadArt = () => {
  const canvas = document.querySelector('canvas')
  if (canvas) {
    const link = document.createElement('a')
    link.download = `rollage-${Date.now()}.png`
    link.href = canvas.toDataURL()
    link.click()
  }
}

useHead({
  title: 'Rollage - Modern Art Studio',
  meta: [
    { name: 'description', content: 'Create Jiří Kolář-inspired collage art with rolling and layering techniques' }
  ]
})
</script>

