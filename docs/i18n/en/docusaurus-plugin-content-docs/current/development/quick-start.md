---
title: Local development
sidebar_position: 1
---

This repository is a pnpm workspace with three packages: `packages/oop-react/` is the library published to
npm, `demo/` is the demo site, and `docs/` is the documentation site (Chinese by default, English under
`/en/`).

```bash
pnpm install
pnpm build        # build the library only
pnpm test         # library vitest (jsdom)
pnpm typecheck    # tsc across all three packages
pnpm demo         # demo site (http://localhost:5173)
pnpm docs         # docs site (http://localhost:3000)
pnpm site         # build the Pages artifact: library -> docs -> demo, output docs/build
```

`pnpm site` is the only build entry for the GitHub Pages artifact. `SITE_BASE` controls the deployment
sub-path (`/` locally, `/oop-react/` on Pages) and `SITE_URL` the sitemap origin. The demo must build
after the docs site, because it writes into `docs/build/demo/` while the docs build empties `docs/build/`.

## Rules at a glance

- Decorators use the legacy semantics: `experimentalDecorators: true` in `tsconfig.base.json`.
- Dependencies only track the current major: `mobx ^7`, `mobx-react-lite ^5`, `react >=18.2`; no
  compatibility branches for older majors.
- `mobx` must stay a peerDependency; `src/reactivity/duplicates.ts` warns at runtime about duplicate copies.
- `future.v4: true` requires `@docusaurus/faster`; keep both.
- For new pages, put the Chinese page in `docs/docs/` and the English mirror in
  `docs/i18n/en/docusaurus-plugin-content-docs/current/` with identical `id` / `slug` / `sidebar_position`.
