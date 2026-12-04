# Sloth Site (Vue)

A sloth fan site built as a Vue single-page app: a hero homepage with
responsive images and Japanese taglines, an about page with a card grid and
a zoo-sloth roster (`SlothList`), an artwork gallery, and a survey form.
Routing via Vue Router; roster data from local mock data
(`src/mock-data.js`).

Built for a university web development course (2022, as
"creative-project-3"); the Vue rebuild of an earlier static HTML/CSS version of the same site.
Migrated July 2026 from Vue 2 + Vue CLI (both EOL) to **Vue 3 + Vite**; the
misnamed stock `HelloWorld.vue` was renamed to `SlothHero.vue` and the
Vue 2 `$root.$data` pattern replaced with a direct data import.

## Stack

- Vue 3 + Vue Router 4
- Vite

## Running locally

Requires Node.js.

```bash
npm install
npm run dev      # dev server with hot reload
npm run build    # production build to dist/
```
