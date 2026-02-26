# Caleb Jesusegun — Portfolio

A modern, performant portfolio website built with [Astro](https://astro.build), showcasing mobile development projects and technical writing.

## ✨ Live Site

> **Coming soon** — Deploying to Netlify

## 🛠 Tech Stack

- **Framework:** [Astro](https://astro.build) (Static Site Generator)
- **Styling:** Vanilla CSS with custom design system
- **Fonts:** [Outfit](https://fonts.google.com/specimen/Outfit) + [Inter](https://fonts.google.com/specimen/Inter)
- **Forms:** [Netlify Forms](https://docs.netlify.com/forms/setup/) (with honeypot spam protection)
- **Hosting:** [Netlify](https://netlify.com)

## 📁 Project Structure

```
portfolio_website/
├── public/              # Static assets (images, favicon)
├── src/
│   ├── components/      # Astro components
│   │   ├── Navbar.astro
│   │   ├── Hero.astro
│   │   ├── About.astro
│   │   ├── Projects.astro
│   │   ├── Articles.astro
│   │   ├── Contact.astro
│   │   └── Footer.astro
│   ├── layouts/
│   │   └── Layout.astro # Base HTML layout
│   ├── pages/
│   │   └── index.astro  # Main page
│   └── styles/
│       └── global.css   # Design system & global styles
├── astro.config.mjs
├── package.json
└── tsconfig.json
```

## 🚀 Getting Started

### Prerequisites

- [Node.js](https://nodejs.org) (v18 or higher)
- npm

### Installation

```bash
# Clone the repository
git clone https://github.com/calebjesusegun/portfolio_website.git
cd portfolio_website

# Install dependencies
npm install

# Start the dev server
npm run dev
```

The site will be available at `http://localhost:4321`.

### Build

```bash
# Build for production
npm run build

# Preview the production build
npm run preview
```

## 📬 Contact Form

The contact form is powered by Netlify Forms. When deployed to Netlify, form submissions are automatically collected and can trigger email notifications.

## 📄 License

© 2026 Caleb Jesusegun. All rights reserved.
