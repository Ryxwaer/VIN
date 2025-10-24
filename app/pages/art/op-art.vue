<template>
  <div class="space-y-8">
    <!-- Header -->
    <div class="motion-preset-fade-lg">
      <h1 class="text-4xl md:text-5xl font-bold mb-4 bg-linear-to-r from-purple-400 to-pink-400 bg-clip-text text-transparent">
        Algorithmic Op-Art
      </h1>
      <p class="text-lg text-gray-300 max-w-3xl">
        Create mesmerizing optical illusions inspired by Victor Vasarely, Bridget Riley, and Yaacov Agam.
        Generate patterns that create the illusion of movement, depth, and vibration through algorithmic precision.
      </p>
    </div>

    <!-- Main Content Grid -->
    <div class="grid grid-cols-1 lg:grid-cols-3 gap-8">
      <!-- Canvas Area (2/3) -->
      <div class="lg:col-span-2">
        <div class="bg-gray-800/50 rounded-2xl p-6 border border-gray-700 motion-preset-slide-right">
          <ArtOpArtCanvas
            :pattern="PATTERN"
            :complexity="COMPLEXITY"
            :waveAmplitude="WAVE_AMPLITUDE"
            :scale="SCALE"
            :colorScheme="COLOR_SCHEME"
            :animate="ANIMATE"
            :animationSpeed="ANIMATION_SPEED"
          />
        </div>
      </div>

      <!-- Controls Panel (1/3) -->
      <div class="lg:col-span-1">
        <div class="bg-gray-800/50 rounded-2xl p-6 border border-gray-700 space-y-6 motion-preset-slide-left sticky top-24">
          <h2 class="text-2xl font-bold mb-4">Controls</h2>

          <!-- Pattern Select -->
          <div>
            <label class="block text-sm font-medium mb-2">Pattern Type</label>
            <USelect
              v-model="PATTERN"
              :options="patterns"
            />
          </div>

          <!-- Complexity Slider -->
          <div>
            <label class="block text-sm font-medium mb-2">
              Complexity: {{ COMPLEXITY }}
            </label>
            <input
              v-model.number="COMPLEXITY"
              type="range"
              min="5"
              max="50"
              class="w-full"
            />
          </div>

          <!-- Wave Amplitude -->
          <div>
            <label class="block text-sm font-medium mb-2">
              Wave Amplitude: {{ WAVE_AMPLITUDE }}
            </label>
            <input
              v-model.number="WAVE_AMPLITUDE"
              type="range"
              min="0"
              max="100"
              class="w-full"
            />
          </div>

          <!-- Scale Slider -->
          <div>
            <label class="block text-sm font-medium mb-2">
              Scale: {{ SCALE }}
            </label>
            <input
              v-model.number="SCALE"
              type="range"
              min="5"
              max="100"
              class="w-full"
            />
          </div>

          <!-- Color Scheme -->
          <div>
            <label class="block text-sm font-medium mb-2">Color Scheme</label>
            <USelect
              v-model="COLOR_SCHEME"
              :options="colorSchemes"
            />
          </div>

          <!-- Animation Toggle -->
          <div class="flex items-center justify-between">
            <label class="text-sm font-medium">Animate</label>
            <UToggle v-model="ANIMATE" />
          </div>

          <!-- Animation Speed (only if animate is on) -->
          <div v-if="ANIMATE">
            <label class="block text-sm font-medium mb-2">
              Animation Speed: {{ ANIMATION_SPEED }}
            </label>
            <input
              v-model.number="ANIMATION_SPEED"
              type="range"
              min="1"
              max="10"
              class="w-full"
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
      <h3 class="text-xl font-bold mb-3">About Op-Art</h3>
      <p class="text-gray-300 mb-4">
        Op Art (Optical Art) emerged in the 1960s, using precise geometric patterns and color contrasts
        to create optical illusions. Artists like Victor Vasarely, Bridget Riley, and Yaacov Agam pioneered
        techniques that made static images appear to move, vibrate, or warp through purely visual means.
      </p>
      <p class="text-gray-400 text-sm">
        <strong>Key Artists:</strong> Victor Vasarely (father of Op-Art), Bridget Riley, Yaacov Agam, Richard Anuszkiewicz
      </p>
    </div>
  </div>
</template>

<script setup lang="ts">
const PATTERN = ref('circles')
const COMPLEXITY = ref(20)
const WAVE_AMPLITUDE = ref(30)
const SCALE = ref(30)
const COLOR_SCHEME = ref('blackwhite')
const ANIMATE = ref(false)
const ANIMATION_SPEED = ref(3)

const patterns = [
  { value: 'circles', label: 'Concentric Circles' },
  { value: 'waves', label: 'Wave Patterns' },
  { value: 'squares', label: 'Square Grid' },
  { value: 'spiral', label: 'Spiral' },
  { value: 'checkerboard', label: 'Checkerboard Warp' }
]

const colorSchemes = [
  { value: 'blackwhite', label: 'Black & White' },
  { value: 'complementary', label: 'Complementary' },
  { value: 'triadic', label: 'Triadic' },
  { value: 'vibrant', label: 'Vibrant' },
  { value: 'psychedelic', label: 'Psychedelic' }
]

const randomize = () => {
  PATTERN.value = patterns[Math.floor(Math.random() * patterns.length)].value
  COMPLEXITY.value = Math.floor(Math.random() * 40) + 10
  WAVE_AMPLITUDE.value = Math.floor(Math.random() * 100)
  SCALE.value = Math.floor(Math.random() * 80) + 10
  COLOR_SCHEME.value = colorSchemes[Math.floor(Math.random() * colorSchemes.length)].value
  ANIMATE.value = Math.random() > 0.5
  if (ANIMATE.value) {
    ANIMATION_SPEED.value = Math.floor(Math.random() * 8) + 2
  }
}

const downloadArt = () => {
  const canvas = document.querySelector('canvas')
  if (canvas) {
    const link = document.createElement('a')
    link.download = `op-art-${Date.now()}.png`
    link.href = canvas.toDataURL()
    link.click()
  }
}

useHead({
  title: 'Op-Art - Modern Art Studio',
  meta: [
    { name: 'description', content: 'Create mesmerizing optical art with algorithmic patterns' }
  ]
})
</script>

