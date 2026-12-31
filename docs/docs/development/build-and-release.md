---
title: 构建与发布
sidebar_position: 4
---

## Pages 站点

GitHub Pages 只上传一个产物 `docs/build`：`scripts/build-site.mjs` 依次构建库、文档站、demo，
demo 落在 `docs/build/demo/`。工作流是 `.github/workflows/pages.yml`，手动触发：

```bash
pnpm site
gh workflow run pages.yml -R shijianjs/oop-react
```

本地构建时 `SITE_BASE` 默认 `/`，CI 传入 `/oop-react/`；`SITE_URL` 决定 sitemap 的站点地址。
导航和页脚里的 demo 链接必须是绝对 URL（demo 没有 `/en` 版本，构建文档站时 demo 还没生成）。

## npm 发布

只发布 `packages/oop-react/` 一个包，版本号只写在那份 `package.json` 里（根、`demo`、`docs` 的
`0.0.0` 是私有包，与发布无关）。推 tag 触发 `.github/workflows/Publish.yml`，用 npm 可信发布
（OIDC）跑 `npm stage publish`，之后由维护者在 npmjs.com 的 Staged Packages 页或
`npm stage approve <stage-id>` 批准上线。

1. 修改 `packages/oop-react/package.json` 的 `version` 为正式版（如 `0.1.0`）。
2. 提交后打 tag：`git tag v0.1.0 && git push origin main --tags`。
3. 查看 CI 是否进入暂存区：`gh run list --workflow=Publish.yml --limit 5`。
4. 批准上线。

tag 必须与清单版本逐字一致（`v` + `version`），预发布版本（`X.Y.Z-*`）会被 CI 直接拒绝。
完整的可信发布配置与回滚注意事项见仓库根目录的 `AGENTS.md`。
