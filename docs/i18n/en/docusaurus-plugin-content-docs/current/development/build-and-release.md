---
title: Build and release
sidebar_position: 4
---

## Pages site

GitHub Pages uploads a single artifact, `docs/build`: `scripts/build-site.mjs` builds the library, the
docs site and then the demo, which lands in `docs/build/demo/`. The workflow is
`.github/workflows/pages.yml`, triggered manually:

```bash
pnpm site
gh workflow run pages.yml -R shijianjs/oop-react
```

Locally `SITE_BASE` defaults to `/`; CI passes `/oop-react/`. `SITE_URL` sets the sitemap origin. Demo
links in the navbar and footer must be absolute URLs (the demo has no `/en` variant and does not exist
yet when the docs site is built).

## npm release

Only `packages/oop-react/` is published; its version is written only in that `package.json` (the root,
`demo` and `docs` packages are private at `0.0.0`). Pushing a tag triggers
`.github/workflows/Publish.yml`, which uses npm trusted publishing (OIDC) to run `npm stage publish`;
maintainers then approve it on the npmjs.com Staged Packages page or with
`npm stage approve <stage-id>`.

1. Set `version` in `packages/oop-react/package.json` to a stable version (e.g. `0.1.0`).
2. Commit and tag: `git tag v0.1.0 && git push origin main --tags`.
3. Check whether CI staged it: `gh run list --workflow=Publish.yml --limit 5`.
4. Approve the release.

The tag must match the manifest version exactly (`v` + `version`); prerelease versions (`X.Y.Z-*`) are
rejected by CI. See `AGENTS.md` at the repository root for the full trusted-publishing setup and rollback
notes.
