<template>
  <div class="space-y-8">
    <!-- Header -->
    <div class="motion-preset-fade-lg">
      <h1 class="text-4xl md:text-5xl font-bold mb-4 bg-linear-to-r from-blue-400 to-cyan-400 bg-clip-text text-transparent">
        Letterism
      </h1>
      <p class="text-lg text-gray-300 max-w-3xl">
        Explore text as visual art. Letterism transforms typography into abstract compositions,
        where letters and symbols become pure visual elements beyond their linguistic meaning.
      </p>
    </div>

    <!-- Main Content Grid -->
    <div class="grid grid-cols-1 lg:grid-cols-3 gap-8">
      <!-- Canvas Area (2/3) -->
      <div class="lg:col-span-2">
        <div class="bg-gray-800/50 rounded-2xl p-6 border border-gray-700 motion-preset-slide-right">
          <ArtLetterismCanvas
            :text="TEXT"
            :density="DENSITY"
            :fontSize="FONT_SIZE"
            :rotation="ROTATION"
            :colorScheme="COLOR_SCHEME"
            :animationSpeed="ANIMATION_SPEED"
          />
        </div>
      </div>

      <!-- Controls Panel (1/3) -->
      <div class="lg:col-span-1">
        <div class="bg-gray-800/50 rounded-2xl p-6 border border-gray-700 space-y-6 motion-preset-slide-left sticky top-24">
          <h2 class="text-2xl font-bold mb-4">Controls</h2>

          <!-- Text Input -->
          <div>
            <label class="block text-sm font-medium mb-2">Text</label>
            <UTextarea
              v-model="TEXT"
              placeholder="Enter text or symbols..."
              :rows="3"
            />
          </div>

          <!-- Density Slider -->
          <div>
            <label class="block text-sm font-medium mb-2">
              Density: {{ DENSITY }}
            </label>
            <input
              v-model.number="DENSITY"
              type="range"
              min="10"
              max="200"
              class="w-full"
            />
          </div>

          <!-- Font Size Slider -->
          <div>
            <label class="block text-sm font-medium mb-2">
              Font Size: {{ FONT_SIZE }}px
            </label>
            <input
              v-model.number="FONT_SIZE"
              type="range"
              min="12"
              max="120"
              class="w-full"
            />
          </div>

          <!-- Rotation Slider -->
          <div>
            <label class="block text-sm font-medium mb-2">
              Rotation: {{ ROTATION }}°
            </label>
            <input
              v-model.number="ROTATION"
              type="range"
              min="0"
              max="360"
              class="w-full"
            />
          </div>

          <!-- Color Scheme Select -->
          <div>
            <label class="block text-sm font-medium mb-2">Color Scheme</label>
            <USelect
              v-model="COLOR_SCHEME"
              :options="colorSchemes"
            />
          </div>

          <!-- Animation Speed -->
          <div>
            <label class="block text-sm font-medium mb-2">
              Animation: {{ ANIMATION_SPEED }}s
            </label>
            <input
              v-model.number="ANIMATION_SPEED"
              type="range"
              min="0"
              max="10"
              step="0.5"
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
      <h3 class="text-xl font-bold mb-3">About Letterism</h3>
      <p class="text-gray-300 mb-4">
        Letterism (Lettrisme) was a French avant-garde movement founded in the 1940s by Isidore Isou.
        It focused on breaking down language into its basic components - letters and sounds - and
        reassembling them as pure aesthetic elements.
      </p>
      <p class="text-gray-400 text-sm">
        <strong>Key Artists:</strong> Isidore Isou, Maurice Lemaître, Gabriel Pomerand
      </p>
    </div>
  </div>
</template>

<script setup lang="ts">
const TEXT = ref('ABCDEFGHIJKLMNOPQRSTUVWXYZ')
const DENSITY = ref(50)
const FONT_SIZE = ref(36)
const ROTATION = ref(0)
const COLOR_SCHEME = ref('rainbow')
const ANIMATION_SPEED = ref(2)

const colorSchemes = [
  { value: 'rainbow', label: 'Rainbow' },
  { value: 'monochrome', label: 'Monochrome' },
  { value: 'warm', label: 'Warm' },
  { value: 'cool', label: 'Cool' },
  { value: 'neon', label: 'Neon' }
]

const randomize = () => {
  DENSITY.value = Math.floor(Math.random() * 150) + 30
  FONT_SIZE.value = Math.floor(Math.random() * 80) + 20
  ROTATION.value = Math.floor(Math.random() * 360)
  const randomScheme = colorSchemes[Math.floor(Math.random() * colorSchemes.length)]
  COLOR_SCHEME.value = randomScheme?.value || 'rainbow'
  ANIMATION_SPEED.value = Math.floor(Math.random() * 8) + 1
}

const downloadArt = () => {
  const canvas = document.querySelector('canvas')
  if (canvas) {
    const link = document.createElement('a')
    link.download = `letterism-${Date.now()}.png`
    link.href = canvas.toDataURL()
    link.click()
  }
}

useHead({
  title: 'Letterism - Modern Art Studio',
  meta: [
    { name: 'description', content: 'Create abstract art using text and typography as visual elements' }
  ]
})
</script>

