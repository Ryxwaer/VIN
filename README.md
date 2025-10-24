# Modern Art Studio

A modern SPA application that lets you create different art styles based on user-friendly configurations. Each art style is clearly separated with interactive canvases and real-time customization options.

## Features

- **Letterism**: Text-based abstract art
- **Digital Improvisation**: Pollock-inspired drip painting
- **Rollage**: Jiří Kolář-inspired collage technique
- **Algorithmic Op-Art**: Vasarely, Riley, and Agam-inspired optical art
- **Geometric Graphics**: Zdenek Sýkora-inspired geometric patterns

## Tech Stack

- **Nuxt v4**: Modern Vue framework
- **Tailwind CSS v4**: Utility-first CSS framework
- **Nuxt UI**: Beautiful UI components
- **tailwindcss-motion**: Smooth animations
- **TypeScript**: Type-safe development

## Setup

Make sure to install dependencies:

```bash
npm install
```

## Development Server

Start the development server on `http://localhost:3000`:

```bash
npm run dev
```

## Production

Build the application for production:

```bash
npm run build
```

Locally preview production build:

```bash
npm run preview
```

## Project Structure

```
app/
├── layouts/         # Shared layouts
├── pages/          # Page routes
│   ├── index.vue   # Home page
│   └── art/        # Art style pages
└── components/     # Reusable components
    └── art/        # Art generators
```

## Art Styles

Each art style has its own dedicated page with:
- Interactive canvas
- Real-time configuration panel
- Export functionality
- Responsive design

Check out the [Nuxt documentation](https://nuxt.com/docs) for more information.
