---
title: 测试与类型检查
sidebar_position: 3
---

库的单元测试在 `packages/oop-react/test/`，用 vitest + jsdom 运行：

```bash
pnpm test
pnpm typecheck
```

演示站点和文档站也有各自的 `typecheck` 脚本，`pnpm typecheck` 会用 pnpm 的递归并行模式把三个包
一起检查。改完库、demo 或文档页后，至少跑一遍测试和类型检查：

```bash
pnpm test
pnpm typecheck
```

CI 在 PR 上还会额外跑 `pnpm build`，验证打包形态能编译通过；本地提交文档站改动前建议再跑
`pnpm --filter @oop-react/docs build`（需要英文站点一并通过时也会一起构建）。

## 写测试的落点

- 新增 API：在 `packages/oop-react/src/` 的对应能力目录实现，从 `src/index.ts` 导出，在
  `packages/oop-react/test/` 补单元测试，并更新 `docs/docs/api.md` 与英文镜像。
- 新增演示：在 `demo/src/<能力>/` 建一个文件夹，把类与 `OopReactComponent(...)` 导出，在
  `demo/src/app/App.tsx` 的路由表里加一条；演示新用法时同步补文档。
