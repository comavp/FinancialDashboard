# AGENTS.md — `financial-dashboard-frontend`

Vue 3 SPA via vue-cli-service 5, **Options API**. Talks to the sibling `financial-dashboard-backend`
API. This file covers only the frontend; see the repo-root `AGENTS.md` for backend/bot details.

## Commands (run from this directory)

```
npm install
npm run serve      # dev server (webpack-dev-server)
npm run build
npm run lint
npx jest                                        # run tests once (CI / non-interactive)
npx jest src/tests/TransactionRow.test.js       # single test file
npx jest -t "рендерит заголовок"                # single test by name
```

- `npm test` is `jest --watch` (interactive) — it does **not** run headlessly; use `npx jest` instead.

## Wiring / structure

- `@` alias → `src` (configured in `jsconfig.json` and mirrored in `jest.config.js`
  `moduleNameMapper`). Both must stay in sync for imports to resolve in app and tests alike.
- Entry: `src/main.js` mounts `App.vue` and installs `src/router/router.js` (vue-router,
  `createWebHistory(process.env.BASE_URL)`). Routes map `/...` paths to pages in `src/pages/`.
- Shared table/list components are registered **globally by their `name` option** through
  `src/components/ui/index.js`. A new shared component under `ui/` MUST be exported from that
  index array or it won't resolve in templates. Page-local components (e.g. `Navbar`) are
  imported directly in the using component instead.

## Gotchas

- Backend API URLs are **hardcoded** as `http://localhost:8081/api/...` in each page under
  `src/pages/*.vue`. No dev proxy, no env config — start the backend on port 8081 first.
- UI copy (headings, `columnNames` arrays) is in Russian — match the existing language.
- ESLint config lives inline in `package.json` (`plugin:vue/vue3-essential` + `eslint:recommended`);
  `vue/multi-word-component-names` is turned off.
- Tests use Jest + `@testing-library/vue`, jsdom env. They mock `axios` and stub the global
  components (`transactions-table`, `pages-list`) since those aren't auto-registered in Jest.
