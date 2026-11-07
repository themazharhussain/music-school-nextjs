# Harmony Music Academy: music school website

A dark, animated marketing site for a music school. It covers featured courses, a full course catalogue, learning guides for music theory, production and songwriting, upcoming webinars, instructors, testimonials and a contact page. It is built with Next.js 15, React 18, Tailwind CSS and Framer Motion, using Aceternity-style animated UI components.

**Live demo:** https://music-school-nextjs-sooty.vercel.app

## Screenshots

![Home](docs/screenshots/home-desktop.png)

| Featured courses and academy | All courses |
| --- | --- |
| ![Home sections](docs/screenshots/home-courses-desktop.png) | ![Courses](docs/screenshots/courses-desktop.png) |
| **Music theory** | **Music production** |
| ![Music theory](docs/screenshots/music-theory-desktop.png) | ![Music production](docs/screenshots/music-production-desktop.png) |
| **Songwriting** | **Contact** |
| ![Songwriting](docs/screenshots/songwriting-desktop.png) | ![Contact](docs/screenshots/contact-desktop.png) |

<p align="center">
  <img src="docs/screenshots/home-mobile.png" width="260" alt="Home on mobile" />
  <img src="docs/screenshots/courses-mobile.png" width="260" alt="Courses on mobile" />
</p>

## Features

- **Home page:** a spotlight hero, featured course cards with gradient borders, a "Why choose us" sticky-scroll section, an infinite-scrolling testimonials carousel, upcoming webinars with hover cards, and instructors with animated tooltips over a wavy background.
- **Course catalogue:** 10 courses as interactive 3D tilt cards, loaded from JSON data.
- **Learning guides:** Basic Music Theory (scales and chords), Music Production (recording, mixing, mastering) and Songwriting.
- **Contact page:** a form over an animated background-beams effect. It is front-end only, with no backend wired up yet.
- **Navigation:** a floating navbar with a hover menu for the course pages.
- Content lives in `src/data` (courses, instructors, webinars, testimonials), so it is easy to edit without touching components.

## Tech stack

Next.js 15 (App Router) · React 18 · TypeScript · Tailwind CSS · Framer Motion · simplex-noise · deployed on Vercel

## Project structure

```
src/
  app/            routes: /, /courses, /music-theory, /music-production, /songwriting, /contact
  components/     page sections (HeroSection, FeaturedCourses, WhyChooseUs, …)
  components/ui/  animated UI primitives (spotlight, 3d-card, sticky-scroll-reveal, …)
  data/           courses, instructors, webinars, testimonials
```

## Run locally

```bash
npm install
npm run dev       # http://localhost:3000
npm run build && npm start
```
