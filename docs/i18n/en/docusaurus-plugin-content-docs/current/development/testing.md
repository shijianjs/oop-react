---
title: Testing and type checking
sidebar_position: 3
---

Library unit tests live in `packages/oop-react/test/` and run with vitest + jsdom:

```bash
pnpm test
pnpm typecheck
```

The demo and docs sites also have their own `typecheck` scripts; `pnpm typecheck` runs all three
packages in parallel. After touching the library, demo or docs, run at least tests and type checking:

```bash
pnpm test
pnpm typecheck
```

CI additionally runs `pnpm build` on pull requests to prove the packaged form compiles. Before committing
docs changes locally, also run `pnpm --filter @oop-react/docs build` (this builds both locales).

## Where to add things

- New API: implement it under the matching capability folder in `packages/oop-react/src/`, export it from
  `src/index.ts`, add unit tests under `packages/oop-react/test/`, and update `docs/docs/api.md` plus its
  English mirror.
- New demo: create a folder under `demo/src/<capability>/`, export the class and `OopReactComponent(...)`,
  and add a route in `demo/src/app/App.tsx`; update the docs whenever it demonstrates a new usage.
