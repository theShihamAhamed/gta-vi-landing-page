# GTA VI Landing Page Recreation

A cinematic **GTA VI landing page recreation** built with **React, Vite, Tailwind CSS, GSAP, and ScrollTrigger**.

This project was created as a hands-on frontend animation project to practice and apply the GSAP concepts I learned, including scroll-triggered animations, pinned sections, timeline-based transitions, video scrubbing, masking effects, and responsive interactive landing page design.

> This is a fan-made educational recreation inspired by the GTA VI landing page style. It is not an official Rockstar Games project.

## Preview

Live Demo: https://gta-vi-landing-page.vercel.app


## About The Project

This project recreates a visually rich **GTA VI-inspired landing page** using modern frontend technologies and cinematic animation techniques.

The main goal of this project was to improve my understanding of **GSAP** and learn how professional landing pages use scroll-based storytelling, smooth transitions, pinned sections, and animated media to create an engaging user experience.

The landing page includes a hero intro, animated GTA-style logo reveal, scroll-controlled video sections, character showcase sections, postcard-style media card, final trailer-style video section, and a coming-soon outro.

Through this project, I focused on creating a smooth and interactive user experience while practicing real-world animation techniques used in modern web design.

---

## Built With

* React
* Vite
* JavaScript
* GSAP
* GSAP ScrollTrigger
* `@gsap/react`
* Tailwind CSS v4
* React Responsive
* HTML5 Video
* CSS Masking
* Custom Fonts
* WebP, SVG, PNG, and MP4 assets

---

## Key Features

* GTA VI-inspired cinematic landing page
* Modern React + Vite project setup
* Smooth GSAP animations
* ScrollTrigger-based animation control
* Pinned scroll sections
* Scroll-scrubbed video playback
* Animated hero section
* GTA-style logo reveal animation
* Character showcase sections for Jason and Lucia
* Scroll-triggered image movement
* Fade-in and fade-out transitions
* Responsive animation values
* Custom font integration
* Full-screen media sections
* Postcard-style animated video card
* Coming-soon outro section
* Responsive layout for different screen sizes

---

## GSAP Concepts Practiced

This project was mainly developed to practice GSAP animation concepts, including:

* `gsap.set()`
* `gsap.to()`
* `gsap.timeline()`
* `ScrollTrigger`
* Scroll pinning
* Scroll scrubbing
* Timeline sequencing
* Scroll-based opacity changes
* Scroll-based video control
* CSS mask animation
* Image movement animations
* Element scaling
* Fade transitions
* Responsive animation values
* React integration with `@gsap/react`

---

## Project Sections

### Navbar

A fixed navigation bar placed above the animated landing page content.

### Hero Section

The hero section introduces the landing page with GTA-style visuals, a large cinematic layout, trailer prompt, play button, and a scroll-based reveal animation.

### First Video Section

A pinned video section where the video playback progresses based on the user's scroll position.

### Jason Section

A character showcase section focused on Jason Duval, including text content, images, and scroll-based visual movement.

### Second Video Section

Another scroll-controlled video section used as a transition into the next character section.

### Lucia Section

A character showcase section focused on Lucia Caminos, including multiple images, text content, and GSAP scroll animation effects.

### Postcard Section

A stylized postcard-style media section with video, overlay image, hover interaction, and call-to-action button.

### Final Section

A full-screen final video section controlled by scroll progress.

### Outro Section

A final coming-soon section with logo, release information, and platform logos.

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
├── vite.config.js
└── README.md
```

---

## Getting Started

Follow these steps to run the project locally.

### Prerequisites

Make sure you have **Node.js** and **npm** installed on your computer.

Check your versions:

```bash
node -v
npm -v
```

---

## Installation

Clone the repository:

```bash
git clone git@github.com:theShihamAhamed/gta-vi-landing-page.git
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

---

### Build For Production

```bash
npm run build
```

Creates an optimized production build inside the `dist` folder.

---

### Preview Production Build

```bash
npm run preview
```

Runs a local preview of the production build.

---

### Run ESLint

```bash
npm run lint
```

Checks the project for linting issues.

---

## Important Production Build Note

This project uses component imports, so file name casing must be correct.

The hero section file is named:

```txt
Hero.jsx
```

So the import in `src/App.jsx` should be:

```js
import Hero from "./sections/Hero";
```

Not:

```js
import Hero from "./sections/hero";
```

This is important because Windows may allow incorrect casing, but Linux-based deployment platforms like Vercel, Netlify, and GitHub Actions are case-sensitive.

---

## What I Learned

Through this project, I practiced:

* Building a modern animated landing page with React
* Setting up a Vite frontend project
* Using GSAP in a React project
* Registering and using ScrollTrigger
* Creating scroll-based animation timelines
* Pinning sections while scrolling
* Scrubbing animations based on scroll progress
* Controlling video playback through scroll position
* Creating cinematic reveal animations
* Using CSS masks for creative visual effects
* Creating responsive animation values
* Organizing a landing page into reusable React sections
* Styling a modern UI with Tailwind CSS
* Working with image, video, font, and SVG assets
* Understanding how professional landing pages use animation for storytelling

---

## Future Improvements

* Add a real trailer modal when clicking the play button
* Add screenshots and demo GIFs to the README
* Deploy the project using Vercel or Netlify
* Improve accessibility with better image `alt` text
* Add loading states for large video assets
* Optimize videos for faster page loading
* Add mobile-specific animation refinements
* Add page transition effects
* Add sound toggle or trailer audio option
* Improve SEO metadata
* Add a custom favicon
* Add performance optimization for media-heavy sections

---

## Repository

```txt
git@github.com:theShihamAhamed/gta-vi-landing-page.git
```

GitHub Profile:

```txt
https://github.com/theShihamAhamed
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
Repository: git@github.com:theShihamAhamed/gta-vi-landing-page.git
```
