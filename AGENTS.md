# AGENTS.md

## Cursor Cloud specific instructions

### Project Overview

This is a monorepo containing an **AffordMed URL Shortener** — a React (CRA) frontend app with a companion logging middleware library. No backend; URL mappings are stored in browser `localStorage`.

### Services

| Service | Path | How to run |
|---------|------|------------|
| Frontend (React CRA) | `frontend-test-submission/` | `cd frontend-test-submission && npm start` (port 3000) |
| Logging Middleware | `logging-middleware/` | Library only — no start script |

### Key Gotchas

- **Dual React instance bug**: `react-router-dom` is declared in the **root** `package.json`, but `react` is only in `frontend-test-submission/package.json`. After running `npm install` at both levels, `react-router-dom` resolves from root `node_modules` and picks up a different (or missing) React instance, causing a runtime "Cannot read properties of null (reading 'useRef')" error. **Fix**: after installing, run `npm install react-router-dom --no-save` inside `frontend-test-submission/` so the package resolves alongside the correct React copy.
- **Tests are broken out of the box**: The single test (`App.test.tsx`) fails for two reasons: (1) Jest cannot parse ESM `import` in axios v1.x, and (2) the assertion looks for "learn react" text that no longer exists in `App.tsx`.
- **Lint**: `npx eslint src/` in the frontend directory. Produces only warnings (unused vars, missing hook deps); zero errors.
- **Build**: `npm run build` in `frontend-test-submission/`.
- **Dev server**: `npm start` in `frontend-test-submission/` runs on port 3000.
- **No database or external services required**: The app uses `localStorage` for all URL mappings. The external evaluation API at `http://20.244.56.144` is only used for logging and is not required for core functionality.
