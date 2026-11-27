# Elijah Zacarias — Portfolio

My personal portfolio site: a single-page site built with Vue 3 and Vite. It covers my background, skills, projects, work experience and education, and has a contact form.

**Live site:** https://elijahzacarias.netlify.app/

## Features

- Light and dark themes that follow the visitor's device setting, with a manual toggle that is remembered
- Responsive layout with a mobile navigation menu
- Scroll-reveal animations and section parallax, turned off when the visitor's device asks for reduced motion
- Navigation that highlights the section currently on screen
- Contact form that sends messages through [Formspree](https://formspree.io/)
- Downloadable resume (PDF)

## Tech stack

- [Vue 3](https://vuejs.org/) (Composition API, `<script setup>`)
- [Vite](https://vite.dev/)
- [Simple Icons](https://simpleicons.org/) for the tech-stack logos
- Plain CSS with custom properties for theming

## Project structure

```
src/
  App.vue                       Page layout, content data (projects, experience, skills) and behaviour
  components/
    SectionParallaxDecor.vue    Decorative parallax shapes behind sections
  skillIconData.js              Maps skill names to icons and links
  assets/
    css/style.css               All site styles
    img/                        Avatar and project screenshots
    file/                       Resume PDF
```

Most content updates (new job, project or skill) are edits to the data arrays near the top of `src/App.vue`.

## Getting started

Requires Node.js `^20.19.0` or `>=22.12.0`.

```sh
npm install
npm run dev       # start the dev server with hot reload
npm run build     # build for production into dist/
npm run preview   # preview the production build locally
```

## Formatting

```sh
npm run format        # format with Prettier
npm run format:check  # check formatting without writing
```
