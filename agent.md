# Modern Art app

## Goal
SPA App that lets you create static images in diferent art styles based on user friendly configuration. Each art style should be clearly separated in the app structure but share the similar layout. The app should have clear and modern design. Make use of most modern functionalities, you can use tailwindcss-motion for app elements animations. Make use of tailwind to have it highly responsive.

## App layout
Landing page should have list of all art styles. They should be placed from top to bottom and show random art setup (defined by seed for each artstyle and rendered on server). After clicking it should enlarge to the art specific page where I could change parameters and generate new static images (also be able to randomise it)

## Core Tech
- Nuxt v4
- bun
- Tailwind v4 (https://ui.nuxt.com/docs/getting-started/installation/nuxt)

## Art styles
- Letterism
- Digital improvisation (Pollock) - do not implement just yet!
- Rollage (Jiří Kolář) - do not implement just yet!
- Algorithmic op-art (Victorem Vasarelym, Bridget Riley, Yaacovem Agamem)
- Geometric graphics (Zdenek Sýkora)

## Guidelines
- do not create any documentation or .md files!
- do not start the app (I will be running it in `bun run dev`)