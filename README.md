# Aranza Mondragón - Women's Fitness Coaching

Single-page landing website for Aranza Mondragón, a fitness coach for women, presenting her coaching program "The Confidence Method" and letting visitors book an assessment session.

**Category:** Work · Client project built at Kodeo
**Status:** Completed
**Stack:** Angular 17 (NgModule) · TypeScript · Bootstrap 5 · SCSS

## Features

- Landing sections: banner, about, program features, video, results stats, testimonials and a quote
- Booking section with an embedded Calendly scheduler for the assessment session
- Responsive layout with dedicated mobile variants of key components
- Basic content protection: right-click, drag, text selection and common dev-tools shortcuts are disabled

## Getting started

```bash
npm install
npm start          # dev server at http://localhost:4200
npm run build      # build to dist/
```

## Project structure

```
src/app/components/
  common/    navbar, footer, preloader
  pages/     page.component (landing shell) and its sections: banner, about,
             features, video, funfacts, feedback, quote, contact
```
