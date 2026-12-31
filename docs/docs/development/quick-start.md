---
title: 本地开发
sidebar_position: 1
---

这个仓库是一个 pnpm workspace，三个包各管一件事：`packages/oop-react/` 是发布到 npm 的库，
`demo/` 是演示站点，`docs/` 是文档站（默认中文，英文在 `/en/`）。

```bash
pnpm install
pnpm build        # 只构建库
pnpm test         # 库的 vitest（jsdom）
pnpm typecheck    # 三个包并行 tsc
pnpm demo         # 演示站点（http://localhost:5173）
pnpm docs         # 文档站点（http://localhost:3000）
pnpm site         # 构建 Pages 产物：库 → 文档 → demo，输出到 docs/build
```

`pnpm site` 是 GitHub Pages 产物的唯一构建入口。`SITE_BASE` 决定部署子路径（本地默认 `/`，
Pages 上是 `/oop-react/`），`SITE_URL` 决定 sitemap 的站点地址。demo 必须在文档站之后构建，
因为 demo 会写进 `docs/build/demo/`，而文档站构建会先清空 `docs/build/`。

## 约束速查

- 装饰器使用旧版语义：`tsconfig.base.json` 里 `experimentalDecorators: true`。
- 依赖只跟当前大版本：`mobx ^7`、`mobx-react-lite ^5`、`react >=18.2`，不为旧大版本写兼容分支。
- `mobx` 必须是 peerDependency，不能在依赖里再放一份；`src/reactivity/duplicates.ts` 会在运行时告警。
- `future.v4: true` 需要 `@docusaurus/faster`，两者一起存在。
- 新增文档时，中文页放在 `docs/docs/`，英文镜像放在 `docs/i18n/en/docusaurus-plugin-content-docs/current/`，
  两边保持相同的 `id` / `slug` / `sidebar_position`。
