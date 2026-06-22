<div align="center">
  <h1>GTA VI Landing Page</h1>
  <p>A cinematic GTA VI-inspired landing page recreation built to practice GSAP animations, ScrollTrigger, pinned sections, video scrubbing, and interactive frontend storytelling.</p>

[![React](https://img.shields.io/badge/React-19-61DAFB?logo=react)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite-7-646CFF?logo=vite)](https://vitejs.dev/)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?logo=javascript)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![GSAP](https://img.shields.io/badge/GSAP-ScrollTrigger-88CE02?logo=greensock)](https://gsap.com/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-38BDF8?logo=tailwindcss)](https://tailwindcss.com/)
[![Deployed on Vercel](https://img.shields.io/badge/Deployed%20on-Vercel-black?logo=vercel)](https://gta-vi-landing-page-gold-one.vercel.app/)

**[Live Demo](https://gta-vi-landing-page-gold-one.vercel.app/) · [GitHub Repository](https://github.com/theShihamAhamed/gta-vi-landing-page.git)**

</div>

---

## Table of Contents

* [Overview](#overview)
* [Features](#features)
* [Tech Stack](#tech-stack)
* [Project Structure](#project-structure)
* [Getting Started](#getting-started)

  * [Prerequisites](#prerequisites)
  * [Installation](#installation)
  * [Running the Development Server](#running-the-development-server)
  * [Available Scripts](#available-scripts)
* [Key Implementation Details](#key-implementation-details)
* [Production Build Note](#production-build-note)
* [Deployment](#deployment)
* [Screenshots](#screenshots)
* [Future Improvements](#future-improvements)
* [Disclaimer](#disclaimer)
* [Author](#author)

---

## Overview

GTA VI Landing Page is a cinematic frontend recreation inspired by the visual style and promotional feel of the GTA VI landing page.

This project was developed as a hands-on animation practice project after learning GSAP concepts. The main purpose was to understand how modern interactive landing pages use scroll-based animations, pinned sections, timeline sequencing, video scrubbing, masking effects, and responsive animation values to create an immersive storytelling experience.

The project is built with React, Vite, Tailwind CSS, GSAP, and ScrollTrigger. It includes a hero intro, animated reveal effects, multiple scroll-controlled video sections, character showcase sections, a postcard-style media section, and a final coming-soon outro.

> This is a fan-made educational recreation created only for learning and frontend animation practice.

---

## Features

### Cinematic Landing Page

* GTA VI-inspired visual design
* Full-screen animated sections
* Game-style promotional landing page layout
* Smooth transitions between content sections
* Media-heavy presentation using images, SVGs, WebP files, and MP4 videos

### GSAP Animations

* Scroll-based animation control with GSAP ScrollTrigger
* Timeline-based animation sequencing
* Smooth fade-in and fade-out effects
* Element scaling and movement animations
* Scroll-triggered image transitions
* Responsive animation behavior for different screen sizes

### ScrollTrigger Effects

* Pinned sections during scrolling
* Scrubbed animations based on scroll progress
* Scroll-controlled video playback
* Section-based animation triggers
* Long-scroll storytelling experience

### Video Scrubbing

* Videos progress based on the user's scroll position
* ScrollTrigger is used to control video playback timing
* Creates a cinematic trailer-style web experience
* Used across multiple video sections

### Hero Section

* Large cinematic intro layout
* GTA-style visual composition
* Animated reveal effect
* Trailer call-to-action area
* Play button design
* Scroll-driven transition into the next section

### Character Showcase Sections

* Dedicated showcase sections for Jason and Lucia
* Character images and supporting text content
* Scroll-triggered image movement
* Cinematic layout inspired by modern game landing pages

### Postcard Media Section

* Stylized postcard-style content card
* Embedded video area
* Overlay image composition
* Hover interaction
* Call-to-action button

### Responsive UI

* Responsive layout for desktop, tablet, and mobile screens
* Responsive GSAP animation values
* Tailwind CSS utility-based styling
* Optimized layout structure for different viewport sizes

---

## Tech Stack

| Category                | Technology                       |
| ----------------------- | -------------------------------- |
| **Frontend Library**    | React                            |
| **Build Tool**          | Vite                             |
| **Language**            | JavaScript                       |
| **Animation Library**   | GSAP                             |
| **Scroll Animations**   | GSAP ScrollTrigger               |
| **React GSAP Helper**   | `@gsap/react`                    |
| **Styling**             | Tailwind CSS v4                  |
| **Responsive Handling** | React Responsive                 |
| **Media**               | HTML5 Video, WebP, SVG, PNG, MP4 |
| **Deployment**          | Vercel                           |
| **Package Manager**     | npm                              |

---

## Project Structure

```txt
gta-vi-landing-page/
├── constants/
│   └── index.js                  # Shared constants and reusable data
│
├── public/
│   ├── fonts/                    # Custom local fonts
│   ├── images/                   # Image, SVG, PNG, and WebP assets
│   └── videos/                   # MP4 video assets used in scroll sections
│
├── src/
│   ├── sections/
│   │   ├── ComingSoon.jsx        # Coming soon / release information section
│   │   ├── Final.jsx             # Final scroll-controlled video section
│   │   ├── FirstVideo.jsx        # First pinned video scrub section
│   │   ├── Hero.jsx              # Main hero section
│   │   ├── Jason.jsx             # Jason character showcase section
│   │   ├── Lucia.jsx             # Lucia character showcase section
│   │   ├── NavBar.jsx            # Fixed navigation bar
│   │   ├── Outro.jsx             # Final outro section
│   │   ├── PostCard.jsx          # Postcard-style media card section
│   │   └── SecondVideo.jsx       # Second pinned video scrub section
│   │
│   ├── App.jsx                   # Main application composition
│   ├── index.css                 # Global styles, Tailwind imports, custom fonts
│   └── main.jsx                  # React application entry point
│
├── eslint.config.js              # ESLint configuration
├── index.html                    # Vite HTML entry file
├── package.json                  # Project dependencies and scripts
├── package-lock.json             # npm lock file
├── vite.config.js                # Vite configuration
└── README.md
```

---

## Getting Started

### Prerequisites

Make sure you have the following installed on your computer:

* **Node.js** 18 or later
* **npm**

Check your versions:

```bash
node -v
npm -v
```

---

### Installation

1. **Clone the repository**

   ```bash
   git clone git@github.com:theShihamAhamed/gta-vi-landing-page.git
   cd gta-vi-landing-page
   ```

2. **Install dependencies**

   ```bash
   npm install
   ```

---

### Running the Development Server

Start the Vite development server:

```bash
npm run dev
```

Open the local development URL shown in your terminal.

Usually it will be:

```txt
http://localhost:5173
```

---

### Available Scripts

```bash
npm run dev
```

Runs the app in development mode using Vite.

```bash
npm run build
```

Creates an optimized production build inside the `dist` folder.

```bash
npm run preview
```

Runs a local preview of the production build.

```bash
npm run lint
```

Runs ESLint to check code quality issues.

---

## Key Implementation Details

### React Component-Based Structure

The landing page is divided into multiple reusable section components. Each major visual section is separated into its own file inside the `src/sections/` folder. This keeps the project organized and makes each animation section easier to understand and maintain.

### GSAP ScrollTrigger Integration

GSAP ScrollTrigger is used to create scroll-based animations across the page. Sections are animated based on scroll position, allowing the page to behave like an interactive story rather than a static landing page.

### Pinned Video Sections

The video sections use ScrollTrigger pinning to keep a video fixed on screen while the user scrolls. During this pinned scroll period, the video playback is controlled using scroll progress, creating a trailer-like animation effect.

### Scroll-Based Video Scrubbing

Instead of playing some videos normally, the project connects video progress to the user's scroll position. As the user scrolls forward or backward, the video moves forward or backward accordingly.

This technique creates a cinematic experience commonly seen in premium product pages and interactive storytelling websites.

### GSAP Timeline Animations

GSAP timelines are used to sequence multiple animations in a controlled order. This helps create smooth transitions between opacity changes, movement, scaling, and reveal effects.

### CSS Mask Reveal Animation

The hero section uses a mask-style reveal effect to create a visually interesting transition. GSAP controls the animation values, while CSS handles the visual masking behavior.

### Responsive Animation Values

Some animation values are adjusted based on screen size. This helps keep the animation experience smooth and visually balanced across desktop, tablet, and mobile screens.

### Tailwind CSS Styling

Tailwind CSS is used for styling the layout, typography, spacing, positioning, and responsive design. This makes the UI easier to build and modify without writing large amounts of custom CSS.

### Media Asset Usage

The project uses multiple media assets, including images, SVGs, WebP files, and MP4 videos. These assets help recreate a cinematic game landing page atmosphere.

## Deployment

This project is deployed on Vercel.

**Live Demo:**

```txt
https://gta-vi-landing-page-gold-one.vercel.app/
```

For Vercel deployment, the project uses the standard Vite build output.

| Setting              | Value           |
| -------------------- | --------------- |
| **Framework Preset** | Vite            |
| **Install Command**  | `npm install`   |
| **Build Command**    | `npm run build` |
| **Output Directory** | `dist`          |

---

## Screenshots

Screenshots will be added soon.

Suggested screenshots to add:

```txt
public/screenshots/hero.png
public/screenshots/video-section.png
public/screenshots/jason-section.png
public/screenshots/lucia-section.png
public/screenshots/postcard-section.png
public/screenshots/outro-section.png
```

Example format:

```md
![Hero Section](public/screenshots/hero.png)
![Jason Section](public/screenshots/jason-section.png)
![Lucia Section](public/screenshots/lucia-section.png)
```

---

## Future Improvements

* Add screenshots and demo GIFs to the README
* Add a trailer modal when clicking the play button
* Improve accessibility with meaningful image `alt` text
* Add loading states for large video assets
* Optimize video sizes for faster loading
* Add mobile-specific animation refinements
* Improve SEO metadata
* Add Open Graph preview image
* Add a custom favicon
* Add smoother page transition effects
* Improve media loading performance
* Add fallback content for slow network connections

---

## Repository

```txt
git@github.com:theShihamAhamed/gta-vi-landing-page.git
```

GitHub Repository:

```txt
https://github.com/theShihamAhamed/gta-vi-landing-page.git
```

Live Demo:

```txt
https://gta-vi-landing-page-gold-one.vercel.app/
```

---

## Disclaimer

This project is a fan-made educational recreation inspired by the GTA VI landing page style.

All GTA VI-related names, logos, characters, videos, images, and visual assets belong to their respective owners, including Rockstar Games and Take-Two Interactive.

This project is not affiliated with, endorsed by, or sponsored by Rockstar Games. It was created only for learning, practice, and educational purposes.

---

## Author

Developed by **Shiham Ahamed**

```txt
GitHub: https://github.com/theShihamAhamed
Repository: https://github.com/theShihamAhamed/gta-vi-landing-page.git
Live Demo: https://gta-vi-landing-page-gold-one.vercel.app/
```
