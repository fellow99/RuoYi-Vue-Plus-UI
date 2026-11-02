# AGENTS.md — RuoYi-Vue-Plus-UI（管理端前端上游参考）

> 本文件为本子工程（`RuoYi-Vue-Plus-UI/`）的 AI Agent 工作规范，是父工程 `tpl-workspace/AGENTS.md` 在本工程的具体化。
> 本工程为 **上游参考前端工程**，一般不直接修改；管理端前端业务演进在 `tpl-manage-ui/` 中进行。
> 所有规范均基于本工程实际存在的技能、README 与 specs 编写。

---

## 一、项目简介

RuoYi-Vue-Plus-UI 是 RuoYi-Vue-Plus 的配套前端，技术栈 **Vue3 + TypeScript + Element Plus + Vite**。
在 tpl-workspace 中作为**管理端前端上游参考**，业务定制在 `tpl-manage-ui/`（通过 Vite alias 继承约 85% 逻辑）。

前端运行：
```bash
pnpm install --registry=https://registry.npmmirror.com
pnpm dev          # 启动，默认 http://localhost:80
pnpm build:prod   # 构建生产
```

## 二、技术栈

| 层级 | 技术 |
|------|------|
| 框架 | Vue 3 + TypeScript |
| UI | Element Plus |
| 构建 | Vite + pnpm |
| 状态 | Pinia / Vuex |
| 网络 | Axios + 拦截器 |

## 三、代码结构

- `src/api/` — 接口封装
- `src/views/` — 页面级组件
- `src/router/` — 路由
- `src/plugins/` / `src/utils/` — 插件与工具

## 四、规格文档（specs）

`specs/` 下按编号存放模块规格（`002-user`、`003-role`、`004-dept`、`005-post`、
`006-menu`、`007-dict`、`008-config`、`009-notice`、`010-operlog`、`011-loginlog` 等）。

## 五、代码库探索规范（codegraph）

本工程已配置 codegraph 代码地图（`.codegraph/` 索引），并在 git `post-commit` 钩子中
自动增量更新（`codegraph sync`）。

- **提交后**无需手动操作，索引自动与 HEAD 保持同步。
- **探索代码**优先使用 codegraph，而非 grep/Read 循环：
  - `codegraph status` — 检查索引状态
  - `codegraph context "<任务>"` — 生成任务相关代码简报
  - `codegraph query <符号>` — 查找符号定义
  - `codegraph callers <符号>` / `codegraph callees <符号>` — 调用关系
  - `codegraph impact <符号>` — 变更影响范围
  - `codegraph files --filter <目录>` — 索引文件树
- 索引过期（切换分支/外部 pull）时手动 `codegraph sync` 增量更新。
- `codegraph` 查询不到时先 `sync` 再重查；确属 codegraph 不支持的语法才回退 grep（如 Vue SFC 的 `<script setup>` 未覆盖细节）。

> 索引目录 `.codegraph/` 已在 `.gitignore` 排除，不入库。

## 六、Git 提交规范

遵循父工程 `tpl-workspace/AGENTS.md` 的 Conventional Commits 规范，提交前加载 `git-commit` 技能。

> 本工程为上游参考，一般仅做版本跟踪（`git submodule update`），不直接改上游源码。

## 七、开发流程与技能

- Vue 前端开发遵循父工程开发流程（`specs-based-devflow`、`frontend-design`、`requesting-code-review` 等）。
- 代码库探索一律走 **codegraph**（见第五节）。

---

> 维护者：fellow99 · 属「tpl-workspace 多端业务应用框架」
