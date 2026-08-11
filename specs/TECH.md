# 技术选型文档 (TECH.md)

**项目名称：** RuoYi-Vue-Plus-UI (plus-ui)  
**版本：** 6.0.0  
**最后更新：** 2026-08-10  
**参考工程：** RuoYi-Vue-Plus v6.0.0 后端

---

## 一、技术栈概览

RuoYi-Vue-Plus-UI v6.0.0 是 RuoYi-Vue-Plus 分布式集群框架的官方前端项目，采用 **Vue 3 + TypeScript + Element Plus + Vite** 现代技术栈构建。相比 v5，v6 升级了所有核心依赖至最新稳定版本，引入 UnoCSS 替代 Tailwind CSS，采用 oxlint/oxfmt 替代 ESLint/Prettier，并新增 AI、消息推送、SnailAI 等功能模块。

### 技术架构
- **架构风格：** SPA 单页应用 + 组件化设计
- **前端框架：** Vue 3.5 (Composition API + `<script setup>`)
- **编程语言：** TypeScript 6.0
- **UI 组件库：** Element Plus 2.14
- **构建工具：** Vite 8.1 + Rolldown
- **状态管理：** Pinia 4.0
- **路由管理：** Vue Router 5.2
- **HTTP 客户端：** Axios 1.18

---

## 二、核心框架与运行时

| 技术 | 版本 | 用途 | 说明 |
|------|------|------|------|
| Vue | 3.5.40 | 前端框架 | Composition API + `<script setup>` 语法 |
| TypeScript | 6.0.3 | 类型系统 | strict 模式（noImplicitAny/StrictNullChecks 放松） |
| Vite | 8.1.5 | 构建工具 | Rolldown 打包器，快速 HMR 热更新 |
| Node.js | >=20.19.0 | 运行时 | 开发与构建环境要求 |
| pnpm | >=10.0.0 | 包管理器 | 快速、节省磁盘空间 |

---

## 三、UI 与样式

| 技术 | 版本 | 用途 | 说明 |
|------|------|------|------|
| Element Plus | 2.14.3 | UI 组件库 | 企业级 Vue 3 组件，主题定制 |
| @element-plus/icons-vue | 2.3.2 | 图标库 | Element Plus 官方图标集 |
| @iconify/vue | 5.0.1 | 图标框架 | 统一图标解决方案 |
| UnoCSS | 66.7.5 | 原子化 CSS | 替代 Tailwind，Wind3 预设，按需生成 |
| @unocss/preset-wind3 | 66.7.5 | UnoCSS 预设 | Tailwind CSS 兼容的原子化工具类 |
| @unocss/preset-attributify | 66.7.5 | UnoCSS 预设 | 属性化模式（`<div text="red">`） |
| Sass | 1.102.0 | CSS 预处理器 | 模块化样式编写 |
| Autoprefixer | 10.5.4 | CSS 兼容 | 自动添加浏览器前缀 |
| Animate.css | 4.1.1 | CSS 动画 | 预置动画效果库 |

---

## 四、状态管理与路由

| 技术 | 版本 | 用途 | 说明 |
|------|------|------|------|
| Pinia | 4.0.2 | 状态管理 | Vue 3 官方推荐，类型安全 |
| Vue Router | 5.2.0 | 路由管理 | 动态路由、权限路由、路由守卫 |
| @vueuse/core | 14.3.0 | 组合式工具 | 常用 Composition API 工具集 |

### Store 模块架构

```
store/
├── modules/
│   ├── app.ts          # 应用全局状态（侧边栏、设备类型）
│   ├── dict.ts         # 字典数据缓存
│   ├── notice.ts       # SSE/WebSocket 消息推送
│   ├── permission.ts   # 动态路由与菜单权限
│   ├── settings.ts     # 系统设置（主题、布局）
│   ├── tagsView.ts     # 多标签页导航
│   └── user.ts         # 用户信息、Token、权限
```

---

## 五、HTTP 与数据交互

| 技术 | 版本 | 用途 | 说明 |
|------|------|------|------|
| Axios | 1.18.1 | HTTP 客户端 | 请求/响应拦截、Token 自动注入 |
| crypto-js | 4.2.0 | 加密库 | 前端 AES 加密/解密 |
| jsencrypt | 3.5.4 | RSA 加密 | 接口传输加密（RSA 公钥加密） |
| await-to-js | 3.0.0 | 异步错误处理 | async/await 错误捕获封装 |

### API 接口加密机制
- **请求加密：** 动态 AES 密钥 + RSA 公钥加密请求体
- **响应解密：** RSA 私钥解密 + AES 解密响应体
- **开关控制：** `VITE_APP_ENCRYPT` 环境变量控制

---

## 六、数据可视化

| 技术 | 版本 | 用途 | 说明 |
|------|------|------|------|
| ECharts | 6.1.0 | 图表可视化 | 服务监控仪表盘、数据图表 |

---

## 七、富文本与编辑器

| 技术 | 版本 | 用途 | 说明 |
|------|------|------|------|
| @wangeditor-next/editor | 5.7.16 | 富文本编辑器 | 通知公告编辑、内容编辑 |
| @wangeditor-next/editor-for-vue | 5.1.14 | Vue 适配 | WangEditor Vue 3 组件封装 |
| highlight.js | 11.11.1 | 代码高亮 | 代码生成预览、日志展示 |
| @highlightjs/vue-plugin | 2.1.2 | Vue 适配 | highlight.js Vue 3 组件 |

---

## 八、表格与表单增强

| 技术 | 版本 | 用途 | 说明 |
|------|------|------|------|
| vxe-table | 4.20.8 | 增强表格 | 虚拟滚动、可编辑表格、树形表格 |
| vxe-pc-ui | 4.16.22 | 增强 UI | VXE 配套 UI 组件 |

---

## 九、文件处理

| 技术 | 版本 | 用途 | 说明 |
|------|------|------|------|
| vue-cropper | 1.1.4 | 图片裁剪 | 头像上传裁剪 |
| image-conversion | 2.1.1 | 图片压缩 | 上传前图片压缩处理 |
| vue-json-pretty | 2.6.0 | JSON 展示 | JSON 数据美化展示 |

---

## 十、国际化

| 技术 | 版本 | 用途 | 说明 |
|------|------|------|------|
| vue-i18n | 11.4.8 | 国际化 | 支持中/英文切换，基于请求头动态切换 |

---

## 十一、开发工具与质量保障

| 技术 | 版本 | 用途 | 说明 |
|------|------|------|------|
| oxlint | 1.75.0 | 代码检查 | 替代 ESLint，Rust 实现，极速检查 |
| oxfmt | 0.60.0 | 代码格式化 | 替代 Prettier，Rust 实现，统一风格 |
| Vue TSC | 3.3.8 | 类型检查 | Vue 组件 TypeScript 类型检查 |
| Vitest | 4.1.10 | 单元测试 | Vite 原生测试框架 |

---

## 十二、构建插件

| 技术 | 版本 | 用途 | 说明 |
|------|------|------|------|
| @vitejs/plugin-vue | 6.0.8 | Vue SFC 编译 | Vite Vue 3 官方插件 |
| @vue/compiler-sfc | 3.5.40 | SFC 编译器 | Vue 单文件组件编译 |
| unplugin-auto-import | 21.0.0 | 自动导入 | Vue/Element Plus API 自动导入 |
| unplugin-vue-components | 32.1.0 | 组件按需导入 | Element Plus 组件自动按需引入 |
| unplugin-vue-setup-extend-plus | 1.0.1 | name 扩展 | `<script setup>` 组件 name 属性支持 |
| vite-plugin-svg-icons-ng | 1.9.2 | SVG 雪碧图 | SVG 图标自动生成雪碧图 |

---

## 十三、v6 相比 v5 技术变更

| 类别 | v5 (5.X) | v6 (6.X) | 变更原因 |
|------|----------|----------|----------|
| 包管理器 | npm | pnpm | 更快、更省磁盘 |
| 构建工具 | Vite 4.x | Vite 8.x + Rolldown | 性能大幅提升 |
| TypeScript | 5.x | 6.0 | 语言特性升级 |
| Vue | 3.3 | 3.5.40 | Bug 修复 + 性能 |
| Pinia | 2.x | 4.0.2 | API 升级 |
| Vue Router | 4.x | 5.2.0 | 新特性 |
| Element Plus | 2.3 | 2.14.3 | 组件增加、Bug 修复 |
| 样式方案 | Tailwind CSS | UnoCSS (Wind3) | 更轻量、更灵活 |
| 代码检查 | ESLint + Prettier | oxlint + oxfmt | Rust 实现，速度提升 50-100x |
| 消息推送 | — | SSE / WebSocket (统一) | 新增统一消息推送 |
| AI 模块 | — | Chat 页面 | 新增 AI 智能聊天 |
| SnailAI | — | 控制台页面 | 新增 AI 管理控制台 |

---

## 十四、浏览器兼容性

| 浏览器 | 最低版本 |
|--------|----------|
| Chrome | >= 87 |
| Edge | >= 88 |
| Safari | >= 14 |
| Firefox | >= 78 |
