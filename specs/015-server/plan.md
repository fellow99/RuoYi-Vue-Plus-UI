# 015-服务监控 - 技术方案 (plan.md)

**模块编号：** 015
**模块名称：** 服务监控 (Server Monitor)
**版本：** 6.0.0 (plus-ui)
**最后更新：** 2026-08-10
**对应规格：** [spec.md](./spec.md)

---

## 一、技术上下文

### 1.1 运行时环境

| 项目 | 说明 |
|------|------|
| 运行平台 | 浏览器端 SPA（Vue 3 单页应用） |
| 构建工具 | Vite 8.1.5 + Rolldown |
| 开发环境 | Node.js >= 20.19.0, pnpm >= 10.0.0 |
| 外部服务 | Spring Boot Admin Server（独立部署） |
| 后端 API | 无直接调用（iframe 内 SBA 自行与后端通信） |

### 1.2 关键依赖

| 依赖 | 版本 | 在本模块中的作用 |
|------|------|----------------|
| Vue 3 | 3.5.40 | Composition API + `<script setup>` 语法 |
| TypeScript | ^6.0.3 | 编译期类型检查 |
| 项目封装 `i-frame` 组件 | - | iframe 容器组件（位于 `src/components/IFrame/`） |

### 1.3 v6 相比 v5 关键变更

| 变更项 | v5 | v6 | 影响 |
|--------|-----|-----|------|
| 实现状态 | 规划中，标注"尚未实现" | 已实现为极简 iframe 容器 | 从规划变为实现 |
| 样式方案 | Tailwind CSS | UnoCSS (Wind3) | 原子类名变化 |
| 组件名 | 待定 | `<i-frame>` | 项目封装的 iframe 组件 |
| 代码检查 | ESLint | oxlint | 无业务影响 |

---

## 二、宪法合规检查

| 宪法原则 | 状态 | 说明 |
|---------|------|------|
| 简单优于复杂 | ✅ | 页面仅 20 行，一个环境变量引用，零业务逻辑 |
| 约定优于配置 | ✅ | 遵循项目目录结构 `views/monitor/admin/` |
| TypeScript 优先 | ✅ | `ref()` 类型自动推导为 `string` |
| Composition API 优先 | ✅ | `<script setup lang="ts">` 语法 |
| 安全优于便利 | ✅ | 无用户输入，无 XSS 风险，iframe 隔离 |
| 权限驱动 | ✅ | 路由级 `monitor:server:list` 权限标识 |
| 组件化设计 | ✅ | 复用项目通用 `<i-frame>` 组件 |

---

## 三、项目结构

### 3.1 文档

```text
specs/015-server/
├── spec.md
├── plan.md
└── test-cases.md
```

### 3.2 源代码

```text
src/
└── views/monitor/admin/
    └── index.vue            # 20 行，仅 iframe 容器
```

注意：本模块无独立的 `api/monitor/server/` 目录，因为前端不直接调用后端 API。SBA 面板在 iframe 内部自行与服务实例通信。

---

## 四、数据模型

本模块无前端数据模型。所有数据在 iframe 内的 SBA 面板中管理。

唯一的状态变量：

```typescript
const url = ref(import.meta.env.VITE_APP_MONITOR_ADMIN);
```

环境变量在构建时由 Vite 静态替换为字符串字面量，`ref()` 包装使其成为响应式引用以传递给 `<i-frame>` 组件的 `v-model:src` 绑定。

---

## 五、接口契约

本模块无后端 API 调用。iframe 内的 SBA 面板通过以下端点自行与服务实例通信（不在本模块范围内）：

| SBA 功能 | SBA 内部端点（示例） |
|---------|---------------------|
| 应用列表 | `/applications` |
| 实例详情 | `/applications/{appId}` |
| 日志查看 | `/applications/{appId}/logfile` |
| 配置查看 | `/applications/{appId}/env` |
| JVM 指标 | `/applications/{appId}/metrics` |

---

## 六、环境变量配置

### 6.1 变量定义

```bash
# .env.development
VITE_APP_MONITOR_ADMIN = 'http://localhost:9090/wallboard'

# .env.production
VITE_APP_MONITOR_ADMIN = 'http://your-server:9090/wallboard'
```

### 6.2 变量使用

```typescript
// src/views/monitor/admin/index.vue
const url = ref(import.meta.env.VITE_APP_MONITOR_ADMIN);
```

Vite 在构建时将 `import.meta.env.VITE_APP_MONITOR_ADMIN` 替换为对应 `.env` 文件中的字符串字面量。

### 6.3 TypeScript 类型声明

环境变量类型在 `src/types/env.d.ts` 或 `env.d.ts` 中声明：

```typescript
/// <reference types="vite/client" />

interface ImportMetaEnv {
  readonly VITE_APP_MONITOR_ADMIN: string;
}

interface ImportMeta {
  readonly env: ImportMetaEnv;
}
```

---

## 七、组件架构

### 7.1 页面结构

```
┌──────────────────────────────────────────────┐
│  div.p-2.app-container.iframe-page            │
│  ┌──────────────────────────────────────────┐ │
│  │  div.iframe-page__inner                   │ │
│  │  border-radius: 14px                      │ │
│  │  background: var(--app-surface-bg)         │ │
│  │  box-shadow: var(--app-shadow-sm)          │ │
│  │  ┌──────────────────────────────────────┐ │ │
│  │  │  <i-frame v-model:src="url" />       │ │ │
│  │  │  (Spring Boot Admin 面板)             │ │ │
│  │  │                                      │ │ │
│  │  └──────────────────────────────────────┘ │ │
│  └──────────────────────────────────────────┘ │
└──────────────────────────────────────────────┘
```

### 7.2 数据流

```
Vite 构建时
  .env.production / .env.development
    └─→ import.meta.env.VITE_APP_MONITOR_ADMIN (静态字符串)

运行时
  index.vue onMounted()
    └─→ url = ref(VITE_APP_MONITOR_ADMIN)
          └─→ <i-frame v-model:src="url" />
                └─→ iframe 加载 SBA 面板 URL
                      └─→ SBA 自行与服务实例通信
```

### 7.3 i-frame 组件说明

`<i-frame>` 是项目封装的 iframe 容器组件，通常位于 `src/components/IFrame/`。它提供：

- `v-model:src` 双向绑定 iframe src 属性
- 自动计算 iframe 高度以填充可用空间
- 加载状态显示（可能包含 loading spinner）
- 跨域安全属性配置

---

## 八、样式方案

使用 **UnoCSS (Wind3)** 原子类 + **组件级 scoped SCSS**。

| 用途 | 方案 |
|------|------|
| 页面容器 | `p-2 app-container iframe-page` 原子类 |
| 内层包装 | `.iframe-page__inner` scoped 样式 |
| 圆角 | `border-radius: 14px` |
| 背景 | `var(--app-surface-bg)` CSS 变量 |
| 阴影 | `var(--app-shadow-sm)` CSS 变量 |
| 溢出处理 | `overflow: hidden`（裁剪圆角溢出内容） |

---

## 九、跨域注意事项

SBA 面板通常部署在与前端不同的域名/端口下。以下事项需在部署层面处理：

1. **SBA 服务端 CORS 配置**：确保 SBA 响应头允许被前端域名嵌入 iframe（`X-Frame-Options` 或 `Content-Security-Policy frame-ancestors`）
2. **反向代理方案**：推荐通过 Nginx 将 SBA 路径代理到前端同一域名下，彻底避免跨域问题
3. **认证 Token 传递**：如果 SBA 需要认证，需确认 Token 传递机制（URL 参数或 Cookie，需同域）

这些不在前端代码范围内，但应在部署文档中说明。

---

## 十、实施状态

### 已完成

- [x] `src/views/monitor/admin/index.vue` — iframe 容器页面
- [x] 环境变量 `VITE_APP_MONITOR_ADMIN` 配置
- [x] 路由注册（`monitor:server:list` 权限标识）

### 部署依赖

- [ ] SBA Server 部署并配置 CORS / 反向代理
- [ ] `.env.production` 中配置正确的 SBA URL
