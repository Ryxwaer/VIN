<template>
  <div class="space-y-16">
    <!-- Hero Section -->
    <section class="text-center py-12 motion-preset-fade-lg">
      <h1 class="text-5xl md:text-7xl font-bold mb-6 bg-linear-to-r from-purple-400 via-pink-400 to-blue-400 bg-clip-text text-transparent">
        Modern Art Studio
      </h1>
      <p class="text-xl md:text-2xl text-gray-300 max-w-3xl mx-auto mb-8">
        Explore and create stunning digital art inspired by legendary artists and movements
      </p>
      <div class="flex flex-wrap justify-center gap-4">
        <UButton
          to="/art/letterism"
          size="xl"
          color="primary"
          class="motion-preset-slide-up"
        >
          Start Creating
        </UButton>
        <UButton
          to="#styles"
          size="xl"
          variant="outline"
          class="motion-preset-slide-up motion-delay-100"
        >
          Explore Styles
        </UButton>
      </div>
    </section>

    <!-- Art Styles Grid -->
    <section id="styles" class="py-8">
      <h2 class="text-4xl font-bold text-center mb-12 motion-preset-fade-lg">
        Art Styles
      </h2>
      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
        <NuxtLink
          v-for="(style, index) in artStyles"
          :key="style.path"
          :to="style.path"
          class="group relative overflow-hidden rounded-2xl bg-linear-to-br from-gray-800 to-gray-900 p-6 hover:scale-105 transition-all duration-300 motion-preset-blur-right border border-gray-700 hover:border-purple-500"
          :style="{ animationDelay: `${index * 100}ms` }"
        >
          <!-- Icon/Preview -->
          <div 
            class="w-16 h-16 mb-4 rounded-xl flex items-center justify-center text-3xl"
            :class="style.gradient"
          >
            {{ style.icon }}
          </div>
          
          <!-- Content -->
          <h3 class="text-2xl font-bold mb-2 group-hover:text-purple-400 transition-colors">
            {{ style.name }}
          </h3>
          <p class="text-gray-400 mb-4">
            {{ style.description }}
          </p>
          
          <!-- Artists -->
          <div class="text-sm text-gray-500">
            <span class="font-semibold">Inspired by:</span> {{ style.artists }}
          </div>

          <!-- Hover Overlay -->
          <div class="absolute inset-0 bg-linear-to-t from-purple-900/20 to-transparent opacity-0 group-hover:opacity-100 transition-opacity duration-300"></div>
        </NuxtLink>
      </div>
    </section>

    <!-- Features Section -->
    <section class="py-12 bg-gray-800/30 rounded-3xl p-8">
      <h2 class="text-4xl font-bold text-center mb-12 motion-preset-fade-lg">
        Features
      </h2>
      <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
        <div 
          v-for="(feature, index) in features"
          :key="feature.title"
          class="text-center motion-preset-slide-up"
          :style="{ animationDelay: `${index * 100}ms` }"
        >
          <div class="text-5xl mb-4">{{ feature.icon }}</div>
          <h3 class="text-xl font-bold mb-2">{{ feature.title }}</h3>
          <p class="text-gray-400">{{ feature.description }}</p>
        </div>
      </div>
    </section>
  </div>
</template>

<script setup lang="ts">
const artStyles = [
  {
    name: 'Letterism',
    path: '/art/letterism',
    description: 'Create abstract art using text and typography as visual elements',
    artists: 'Isidore Isou, Maurice Lemaître',
    icon: '✍️',
    gradient: 'bg-gradient-to-br from-blue-500 to-cyan-500'
  },
  {
    name: 'Digital Improvisation',
    path: '/art/pollock',
    description: 'Pollock-inspired drip painting technique with digital tools',
    artists: 'Jackson Pollock',
    icon: '🎨',
    gradient: 'bg-gradient-to-br from-red-500 to-orange-500'
  },
  {
    name: 'Rollage',
    path: '/art/rollage',
    description: 'Jiří Kolář\'s unique collage technique with rolling and folding',
    artists: 'Jiří Kolář',
    icon: '📜',
    gradient: 'bg-gradient-to-br from-green-500 to-emerald-500'
  },
  {
    name: 'Op-Art',
    path: '/art/op-art',
    description: 'Algorithmic optical art creating mesmerizing visual effects',
    artists: 'Victor Vasarely, Bridget Riley, Yaacov Agam',
    icon: '👁️',
    gradient: 'bg-gradient-to-br from-purple-500 to-pink-500'
  },
  {
    name: 'Geometric Graphics',
    path: '/art/geometric',
    description: 'Systematic geometric patterns and structured compositions',
    artists: 'Zdenek Sýkora',
    icon: '⬛',
    gradient: 'bg-gradient-to-br from-yellow-500 to-amber-500'
  }
]

const features = [
  {
    icon: '⚡',
    title: 'Real-time Generation',
    description: 'See your art come to life instantly as you adjust parameters'
  },
  {
    icon: '🎯',
    title: 'Easy Configuration',
    description: 'User-friendly controls to customize every aspect of your creation'
  },
  {
    icon: '💾',
    title: 'Export & Save',
    description: 'Download your artwork in high quality for any use'
  }
]

useHead({
  title: 'Modern Art Studio - Create Digital Art',
  meta: [
    { name: 'description', content: 'Create stunning digital art inspired by legendary artists. Explore Letterism, Pollock, Kolář, Op-Art, and Geometric styles.' }
  ]
})
</script>

