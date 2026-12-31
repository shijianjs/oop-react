---
title: Layout and object graph
sidebar_position: 2
---

| Path | Purpose |
| --- | --- |
| `packages/oop-react/src/render/` | Render methods and functional entry points; each `@OopReactRender()` method is an island |
| `packages/oop-react/src/component/` | The `OopReactComponent` factory, a thin React bridge |
| `packages/oop-react/src/error/` | Error boundaries and the default fallback |
| `packages/oop-react/src/reactivity/` | Default observability (MobX) and duplicate-instance detection |
| `packages/oop-react/src/config/` | Replaceable global configuration |
| `demo/src/<capability>/` | Demo capabilities: `counter`, `todos`, `invite`, `failure`, etc. |
| `demo/src/app/` | Demo shell, routing, theme and shared styles |
| `docs/` | The Docusaurus site with the user guide and development guide |

## Code map

The library's main path is an object graph plus islands: state classes are plain objects and
`@OopReactRender()` methods return React elements. `OopReactComponent` is only for incremental adoption
or cases that must be a React component. Before changing the library, read [`AGENTS.md`](https://github.com/shijianjs/oop-react/blob/main/AGENTS.md)
at the repository root — it records the contracts that must hold.

## Naming conventions

- Public APIs always carry the `OopReact` prefix.
- State classes declare observability with `@OopReactState`; excluded fields use `@OopReactIgnore`.
- One render method is one island: subscriptions and error boundaries are per island, never hoisted to
  the whole component tree.
- Default to `async/await`; only doc sections that explicitly explain `yield` show generators.
