# Task 13 – Set Up React Environment

## What I did
I set up a React development environment with **Node.js, npm and Vite**, created a small **college canteen menu** app, wrote tests with **Vitest and React Testing Library**, and made a production build with `npm run build`.

## Versions
- Node.js: `WRITE VERSION (node -v)`
- npm: `WRITE VERSION (npm -v)`
- React / Vite: `CHECK package.json` (React 19, Vite 8 when I set this up)
- OS: `WRITE YOUR OS`
- Editor: `e.g. VS Code`

## Project structure (organised by feature)
```
src/
  components/   MenuCard.jsx      small reusable UI piece
  pages/        Home.jsx          the screen
  hooks/        useMenu.js        filter logic (category, veg only)
  services/     menuService.js    data layer (can call an API later)
  test/         Home.test.jsx     3 tests, setup.js
```

## Steps
1. Installed Node.js (LTS) from https://nodejs.org and checked `node -v` and `npm -v`.
2. Created the Vite + React project (`npm create vite@latest`, template **React**). Or used the files in this repo.
3. Installed packages: `npm install`.
4. Ran the dev server: `npm run dev` and opened the local URL in the browser.
5. Organised the code into `components`, `pages`, `hooks` and `services`.
6. Added an environment variable: `VITE_APP_TITLE` in `.env` (see `.env.example`). Variables must start with `VITE_`, and **no secrets** go in front-end code.
7. Added tests and ran `npm test`. All 3 tests passed.
8. Made the production build: `npm run build`. It created optimised files in `dist/`.
9. Checked `.gitignore` so `node_modules/`, `dist/` and `.env` are not pushed.

## What the app does
- Shows 5 menu items from `menuService.js`
- Filter by category (All, Meals, Tiffin, Beverages)
- "Veg only" checkbox
- Shows "No items match your filter." if nothing matches

## Tests
| Test | What it checks |
|---|---|
| shows all 5 menu items at start | the list renders |
| veg only hides non-veg items | the checkbox filter works |
| category filter shows only that category | the dropdown works |

## Screenshots
| What it proves | Screenshot |
|---|---|
| `node -v` and `npm -v` | ![versions](screenshots/1-node-npm-version.png) |
| Dev server running (`npm run dev`) | ![dev](screenshots/2-dev-server.png) |
| App open in the browser | ![app](screenshots/3-app-browser.png) |
| Filter working (veg only / category) | ![filter](screenshots/4-filter.png) |
| `npm test` passing | ![tests](screenshots/5-tests-pass.png) |
| `npm run build` output in `dist/` | ![build](screenshots/6-build.png) |

## How to run
```bash
npm install
cp .env.example .env
npm run dev      # development
npm test         # tests
npm run build    # production files in dist/
npm run preview  # try the build locally
```

## Problems I faced
`WRITE ONE REAL PROBLEM AND HOW YOU FIXED IT, e.g. "npm is not recognized" -> I opened a new terminal after installing Node. Or "env variable is undefined" -> the name did not start with VITE_ and I had not restarted the dev server.`

## What I would add next
- Fetch the menu from a real API using `VITE_API_URL`
- Deploy the `dist/` folder to Vercel or Netlify
- Add a cart and an order button

## What I learned
- `npm run build` creates optimised static files in `dist/`.
- Organising by feature (components, pages, hooks, services) keeps code easy to find.
- Environment variables configure the build, but secrets never belong in front-end code.
- React Testing Library tests the app the way a user uses it.

## Security note
No passwords or API keys are committed. `.env` is in `.gitignore`.
