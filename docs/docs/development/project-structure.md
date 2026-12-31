---
title: 目录与对象图
sidebar_position: 2
---

| 路径 | 作用 |
| --- | --- |
| `packages/oop-react/src/render/` | 渲染方法与函数式入口；每个 `@OopReactRender()` 方法是一个岛 |
| `packages/oop-react/src/component/` | `OopReactComponent` 组件工厂，薄薄一层 React 桥 |
| `packages/oop-react/src/error/` | 错误边界与默认 fallback |
| `packages/oop-react/src/reactivity/` | 默认可观察性实现（MobX）与重复实例检测 |
| `packages/oop-react/src/config/` | 可替换的全局配置 |
| `demo/src/<能力>/` | 演示站点里的能力示例：`counter`、`todos`、`invite`、`failure` 等 |
| `demo/src/app/` | 演示外壳、路由、主题与共享样式 |
| `docs/` | Docusaurus 文档站，包含用户指南与开发指南 |

## 代码地图

库的主路径是「对象图 + 岛」：状态类是普通对象，`@OopReactRender()` 方法返回 React 元素；
`OopReactComponent` 只用于渐进式采用或必须是一个组件的场合。改库前先读仓库根目录的
[`AGENTS.md`](https://github.com/shijianjs/oop-react/blob/main/AGENTS.md)，那里记录了必须守住的契约。

## 命名约定

- 公开 API 一律以 `OopReact` 为前缀。
- 状态类用 `@OopReactState` 声明，排除字段用 `@OopReactIgnore`。
- 一个渲染方法就是一个岛：订阅范围与错误边界都按岛独立，不能上提到整棵组件树。
- 异步代码默认写 `async/await`；只有明确演示 `yield` 的文档段落才展示 generator。
