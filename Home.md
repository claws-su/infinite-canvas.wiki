# 无限画布 Wiki

无限画布（infinite-canvas）是面向 AI 图片 / 视频创作的画布式工作台，把画布编排、图片生成、参考图编辑、对话助手、提示词库和素材沉淀放在同一个界面里。

本仓库（`claws-su/infinite-canvas`）是 [basketikun/infinite-canvas](https://github.com/basketikun/infinite-canvas) 的二次开发分支，当前开发分支为 `dev`。

## Wiki 导航

| 页面 | 内容 |
| --- | --- |
| [快速开始](快速开始) | 环境要求、安装、开发与构建命令 |
| [项目架构](项目架构) | 三端产品、packages 依赖、存储与 adapter 边界 |
| [插件开发](插件开发) | 插件 API v3、目录结构、入口写法与发布 |
| [开发规范](开发规范) | 代码风格、目录约定、画布 UI、文档与提交要求 |
| [发版流程](发版流程) | CHANGELOG、版本号、提交与打 tag |

## 运行方式

| 方式 | 说明 | 数据位置 |
| --- | --- | --- |
| CLI 本地版（推荐） | 功能最完整，支持插件命令行管理与 MCP 外部 Agent 连接 | 启动时指定的工作区目录 |
| 纯 Web 版 | 纯静态站点，适合部署与二次开发 | 当前浏览器 localforage |
| 桌面版 | Electron 窗口复用 CLI 界面与服务，需自行构建 | 与 CLI 相同的工作区 |

```bash
npx -y @basketikun/infinite-canvas@latest serve --open
```

默认访问地址 `http://localhost:17371`，默认工作区 `~/.infinite-canvas/workspace`。

## 核心能力

- 无限画布：多项目、节点拖拽缩放、连线、小地图、撤销重做、导入导出。
- AI 创作：文生图、图生图、参考图编辑、文本问答、音频与视频生成。
- 画布助手：围绕选中节点和上游节点对话、生图，并把结果插回画布。
- MCP 画布工具：向 Codex、Claude Code 等外部 Agent 开放画布操作。
- 插件系统：内置插件市场，可安装、更新、卸载，也支持本地开发与上传 `.tgz`。
- 自定义调用脚本：适配各类中转站与自建模型服务。

## 仓库入口

- [README](https://github.com/claws-su/infinite-canvas/blob/main/README.md)
- [功能介绍](https://github.com/claws-su/infinite-canvas/blob/main/apps/docs/content/docs/overview/features.mdx)
- [文档站源码](https://github.com/claws-su/infinite-canvas/tree/main/apps/docs/content/docs)
- [插件开发文档](https://github.com/claws-su/infinite-canvas/blob/main/apps/docs/content/docs/development/plugin-development.mdx)
- [插件模板](https://github.com/claws-su/infinite-canvas/tree/main/plugins/template)
- [CLI 说明](https://github.com/claws-su/infinite-canvas/blob/main/apps/cli/README.md)
- [待测试](https://github.com/claws-su/infinite-canvas/blob/main/apps/docs/content/docs/progress/pending-test.mdx)
- [TODO](https://github.com/claws-su/infinite-canvas/blob/main/apps/docs/content/docs/progress/todo.mdx)

## 注意

- CLI 本地版仅限个人本机使用，没有登录保护，不要部署到服务器或开放给他人。
- 项目仍处于开发阶段，不保证历史数据兼容；本地存储格式可能直接调整。
- 纯 Web 与本地模式都不提供云同步，跨设备可自行配置 WebDAV 同步插件。