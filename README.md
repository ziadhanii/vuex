# Vuex Counter App

A minimal Vue 3 + Vuex 4 counter application demonstrating centralized state management with Vuex state, mutations, and asynchronous actions (dispatched with a delayed commit), bundled with Vite.

## Technologies Used

- **Vue 3** (`^3.5.38`) — Component-based UI framework
- **Vuex 4** (`^4.0.2`) — Centralized state management (`state`, `mutations`, `actions`)
- **Vite** (`^8.0.16`) & **@vitejs/plugin-vue** — Development server and production bundler
- **vite-plugin-vue-devtools** — Vue DevTools integration for Vite
- **JavaScript (ES Modules)**, HTML5, and CSS3

## Project Structure

```text
├── index.html
├── jsconfig.json
├── package.json
├── vite.config.js
└── src/
    ├── main.js                      # App entry point & Vuex store definition
    ├── App.vue                      # Root component dispatching store actions
    ├── assets/                      # Stylesheets and static SVG assets
    └── components/
        ├── BaseContainer.vue        # Reusable layout card container
        ├── TheCounter.vue           # Displays the current counter from Vuex state
        └── ChangeCounter.vue        # Counter button component
```

## Getting Started

**Prerequisites:** Node.js `^22.18.0` or `>=24.12.0`

1. Install dependencies:

   ```sh
   npm install
   ```

2. Start the development server with hot-reload:

   ```sh
   npm run dev
   ```

3. Build for production (or preview the production build):

   ```sh
   npm run build
   npm run preview
   ```
