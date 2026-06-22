# GTA VI Landing Page Recreation

A cinematic **GTA VI landing page recreation** built with **React, Vite, Tailwind CSS, GSAP, and ScrollTrigger**.
This project was created as a hands-on practice project to apply and improve GSAP animation concepts, especially scroll-based storytelling, pinned sections, video scrubbing, masking effects, and smooth timeline-based transitions.

> This is an educational frontend recreation inspired by the GTA VI landing page style. It is not an official Rockstar Games project.

---

## Preview

Add your live demo link here after deployment:

```txt
Live Demo: https://your-demo-link.com
```

---

## About The Project

This project recreates a visually rich GTA VI-style promotional landing page using modern frontend tools and animation techniques. The main focus of the project is not only the UI design, but also the implementation of cinematic scroll interactions using GSAP.

The landing page includes a hero intro, animated GTA-style logo reveal, scroll-controlled video sections, character showcase sections for Jason and Lucia, a postcard-style video card, final trailer-style outro, and responsive layout adjustments for different screen sizes.

The project helped me practice how GSAP can be used to create smooth, scroll-driven web experiences similar to modern product launch pages, game landing pages, and interactive storytelling websites.

---

## Built With

* React
* Vite
* GSAP
* GSAP ScrollTrigger
* `@gsap/react`
* Tailwind CSS v4
* React Responsive
* JavaScript
* HTML5 Video
* CSS Masking
* Custom Fonts
* WebP, SVG, PNG, and MP4 assets

---

## Key Features

* GTA VI-inspired landing page recreation
* Cinematic hero section
* Scroll-based logo reveal animation
* GSAP ScrollTrigger animations
* Pinned scroll sections
* Scrubbed video playback based on scroll position
* Character sections for Jason and Lucia
* Smooth image parallax-style movement
* Scroll-triggered fade transitions
* Responsive mask animation settings
* Custom font setup
* Tailwind CSS utility-based styling
* Gradient text effects
* Full-screen video sections
* Postcard-style animated video card
* Final coming-soon outro section
* Responsive layout for desktop, tablet, and mobile screens

---

## GSAP Concepts Practiced

This project was mainly developed to practice GSAP animation concepts, including:

* `gsap.set()`
* `gsap.to()`
* `gsap.timeline()`
* `ScrollTrigger`
* Scroll pinning
* Scrub animations
* Timeline sequencing
* Scroll-based opacity transitions
* Scroll-controlled video playback
* CSS mask animation with GSAP
* Element scaling and fading
* Scroll-triggered image movement
* Responsive animation values

---

## Project Sections

### Navbar

A fixed navigation bar with a logo and menu icon placed above the animated landing page content.

### Hero Section

The hero section introduces the page with GTA-style visuals, background imagery, trailer prompt, play button, and a scroll-based mask reveal animation.

### First Video Section

A pinned video section where the video progresses based on the user’s scroll position.

### Jason Section

A character showcase section for Jason Duval with text content, images, and scroll-based image movement.

### Second Video Section

Another pinned video section that transitions into the Lucia character section.

### Lucia Section

A character showcase section for Lucia Caminos with multiple images, text content, and scroll animation effects.

### Postcard Section

A stylized postcard/video card section with an overlay image, video background, hover interaction, and call-to-action button.

### Final Section

A final full-screen video section with scroll-controlled playback.

### Outro Section

A final coming-soon message section with logo, release date text, and platform logos.

---

## Folder Structure

```txt
gta-vi-landing-page-main/
├── constants/
│   └── index.js
├── public/
│   ├── fonts/
│   ├── images/
│   └── videos/
├── src/
│   ├── sections/
│   │   ├── ComingSoon.jsx
│   │   ├── Final.jsx
│   │   ├── FirstVideo.jsx
│   │   ├── Hero.jsx
│   │   ├── Jason.jsx
│   │   ├── Lucia.jsx
│   │   ├── NavBar.jsx
│   │   ├── Outro.jsx
│   │   ├── PostCard.jsx
│   │   └── SecondVideo.jsx
│   ├── App.jsx
│   ├── index.css
│   └── main.jsx
├── eslint.config.js
├── index.html
├── package.json
├── package-lock.json
└── vite.config.js
```

---

## Getting Started

Follow these steps to run the project locally.

### Prerequisites

Make sure you have Node.js and npm installed.

```bash
node -v
npm -v
```

### Installation

Clone the repository:

```bash
git clone https://github.com/your-username/gta-vi-landing-page.git
```

Move into the project folder:

```bash
cd gta-vi-landing-page
```

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

Open the local development URL shown in the terminal.

Usually it will be:

```txt
http://localhost:5173
```

---

## Available Scripts

### Run Development Server

```bash
npm run dev
```

Starts the Vite development server.

### Build For Production

```bash
npm run build
```

Creates an optimized production build inside the `dist` folder.

### Preview Production Build

```bash
npm run preview
```

Runs a local preview of the production build.

### Run ESLint

```bash
npm run lint
```

Checks the project for linting issues.

---

## Important Build Note

If the production build fails on Linux, GitHub Actions, Vercel, Netlify, or other deployment platforms, check the file import casing.

The file is named:

```txt
Hero.jsx
```

So the import should be:

```js
import Hero from "./sections/Hero";
```

Not:

```js
import Hero from "./sections/hero";
```

File paths are case-sensitive on many production environments.

---

## What I Learned

Through this project, I practiced:

* Creating scroll-based animations with GSAP
* Registering and using ScrollTrigger in React
* Building timeline-based animation sequences
* Pinning sections during scroll
* Scrubbing animations based on scroll progress
* Controlling video playback through scroll position
* Using CSS masks for creative reveal effects
* Creating responsive animation values with media queries
* Organizing a React landing page into reusable sections
* Styling a modern landing page with Tailwind CSS
* Working with large visual assets such as WebP images, SVGs, and MP4 videos

---

## Future Improvements

* Add a real trailer modal when clicking the play button
* Improve accessibility with better `alt` text for all images
* Add loading state for heavy video assets
* Optimize videos for faster loading
* Add mobile-specific animation refinements
* Add page transition effects
* Add sound toggle or trailer audio option
* Deploy the project using Vercel or Netlify
* Add screenshots and demo GIFs to the README

---

## Disclaimer

This project is a fan-made educational recreation inspired by the GTA VI landing page style.
All GTA VI-related names, logos, characters, and visual assets belong to their respective owners, including Rockstar Games and Take-Two Interactive.

This project is not affiliated with, endorsed by, or sponsored by Rockstar Games.

---

