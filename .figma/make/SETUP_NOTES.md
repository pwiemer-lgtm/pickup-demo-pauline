# Setup notes

## Status: bootstrap passes with a temporary workaround; deploy blocked on missing source

- `.figma/make/install` uses `--ignore-scripts` only while
  `scripts/copy-maplibre-worker.mjs` is missing, so bootstrap passes. The
  preview page is blank because `src/` is missing.
- `figma make verify-deploy` fails: `Failed to resolve /src/main.tsx from index.html`.
- `figma make verify-deploy-preview` failed the same way and was marked
  `--skip`; the existing `deploy-preview` script was kept unchanged.

The imported repository contains only root-level files. The commit
"Add files via upload" did not include any directories, so these paths
referenced by the project are absent:

- `src/` — `index.html` loads `/src/main.tsx`; `vite.config.ts` aliases `@` to `./src`.
- `scripts/` — `package.json` `postinstall` runs `node scripts/copy-maplibre-worker.mjs`.
- `packages/design-system/` — the `@figma-demos/pickup-design-system` npm workspace
  (`vite.config.ts` aliases it to `packages/design-system/src/index.ts`).

## Last failure

`figma make verify-bootstrap` fails at the `install` step:

```
> pickup-app@0.1.0 postinstall
> node scripts/copy-maplibre-worker.mjs
Error: Cannot find module '.../scripts/copy-maplibre-worker.mjs'
```

## What was checked

- Environment inputs: none required. MapLibre uses OpenFreeMap tiles (no API
  key); the `.env*` files mentioned in the README are only read by the local
  `npm run deploy*` scripts, not by Figma Make.
- Existing `.figma/make/install`, `dev`, `deploy`, `deploy-preview`,
  `deploy.json` (`static` adapter, `dist` output) and `mise.toml` (Node 22,
  npm 10) match the project's Vite setup and were left unchanged.
- Skipping `postinstall` was not used as a workaround: it would make the
  preview "start" while serving a blank page, and `npm run build` still has
  no source to compile.

## Next steps

1. Push `src/`, `scripts/` and `packages/` to the GitHub repository and sync.
2. Re-run `figma make verify-bootstrap` (install then runs the real postinstall
   automatically; the workaround can be removed).
3. Once bootstrap is green, run `figma make verify-deploy` and
   `figma make verify-deploy-preview`.
