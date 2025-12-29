# Avani Furniture Design

A beautiful, modern, and fast furniture design website built with Astro for deployment on Cloudflare Pages.

## Features

- ⚡ **Lightning Fast** - Static HTML generation with zero JavaScript by default
- 🎨 **Beautiful Design** - Elegant, warm aesthetic with smooth animations
- 📱 **Fully Responsive** - Looks great on all devices
- 🗺️ **Google Maps Integration** - Contact page with embedded map
- 🔍 **SEO Optimized** - Meta tags and semantic HTML

## Pages

- **Home** - Hero section, featured categories, and about section
- **Kitchens** - Kitchen design portfolio and services
- **Bedrooms** - Bedroom design portfolio and services
- **Living Rooms** - Living room design portfolio and services
- **Contact** - Contact form with Google Maps embed

## Getting Started

### Prerequisites

- Node.js 18+ 
- npm or yarn

### Installation

```bash
# Install dependencies
npm install

# Start development server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview
```

## Deploy to Cloudflare Pages

### Option 1: Git Integration (Recommended)

1. Push your code to GitHub, GitLab, or Bitbucket
2. Log in to [Cloudflare Dashboard](https://dash.cloudflare.com/)
3. Go to **Workers & Pages** → **Create application** → **Pages**
4. Connect your Git repository
5. Set the build configuration:
   - **Build command:** `npm run build`
   - **Build output directory:** `dist`
6. Deploy!

### Option 2: Direct Upload

1. Build your site locally:
   ```bash
   npm run build
   ```
2. Go to Cloudflare Dashboard → Workers & Pages
3. Create a new Pages project
4. Upload the `dist` folder

### Option 3: Wrangler CLI

```bash
# Install Wrangler
npm install -g wrangler

# Login to Cloudflare
wrangler login

# Deploy
npx wrangler pages deploy dist
```

## Project Structure

```
/
├── public/
│   └── favicon.svg
├── src/
│   ├── components/
│   │   ├── Header.astro
│   │   └── Footer.astro
│   ├── layouts/
│   │   └── Layout.astro
│   ├── pages/
│   │   ├── index.astro
│   │   ├── kitchens.astro
│   │   ├── bedrooms.astro
│   │   ├── living-rooms.astro
│   │   └── contact.astro
│   └── styles/
│       └── global.css
├── astro.config.mjs
└── package.json
```

## Customization

### Changing Content

Edit the data arrays in each page file (e.g., `projects`, `services`) to update:
- Project images and descriptions
- Service offerings
- Contact information

### Changing Colors

Update CSS variables in `src/styles/global.css`:

```css
:root {
  --color-charcoal: #2B2B2B;
  --color-terracotta: #C67D5E;
  --color-cream: #F5F1EB;
  /* ... */
}
```

### Updating Google Maps

Replace the iframe `src` in `src/pages/contact.astro` with your own Google Maps embed URL.

## Tech Stack

- [Astro](https://astro.build/) - Static site generator
- [Cloudflare Pages](https://pages.cloudflare.com/) - Hosting platform
- CSS Custom Properties for theming
- Google Fonts (Cormorant Garamond & Outfit)

## License

MIT

