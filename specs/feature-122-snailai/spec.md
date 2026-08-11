# feature-122-snailai - 功能规格 (spec.md)

**模块编号：** feature-122
**模块名称：** SnailAI 控制台 (SnailAI Admin Console)
**所属模块：** 系统监控 (Monitor)
**版本：** 6.0.0 (plus-ui)
**最后更新：** 2026-08-10

---

## 一、模块概述

### 1.1 定位

SnailAI 控制台模块是 RuoYi-Vue-Plus v6 系统中用于管理 AI 模型和配置的后台管理入口。前端通过 iframe 嵌入 SnailAI 自有的管理控制台（SnailAI Admin Console），与定时任务模块（SnailJob）采用完全一致的嵌入模式。前端仅提供一个干净的 iframe 容器，通过环境变量动态配置控制台地址。

SnailAI 控制台面向管理员角色，用于 AI 模型的管理（模型接入、参数配置、Prompt 管理）、用户权限管理和系统设置。

### 1.2 解决的问题

- 管理员需要一个入口来管理 AI 模型配置（模型注册、参数调优、Prompt 模板）
- 运维人员需要查看 AI 调用日志和统计信息
- 开发人员需要配置 AI 服务的接入参数
- 与 feature-120-ai（AI 聊天）配合，形成"管理端 + 用户端"的完整 AI 生态

### 1.3 范围

**包含：**
- iframe 嵌入 SnailAI 管理控制台，全屏可用区域渲染
- 通过环境变量 `VITE_APP_SNAILAI_ADMIN` 动态配置控制台地址
- 标准的 iframe 页面布局（iframe-page 样式）
- 复用 iFrame 通用组件提供的 loading 状态和 resize 自适应

**不包含：**
- SnailAI 控制台内部的任何 UI 逻辑、API 调用、数据模型
- AI 模型的后端管理逻辑
- SnailAI 控制台的开发、维护或二次开发

---

## 二、用户故事

### US-SNAILAI-01：管理员访问 SnailAI 控制台
作为**管理员**，我可以通过左侧菜单"系统监控"下的"SnailAI"入口，在系统内嵌页面中管理 AI 模型配置、查看调用统计、配置 Prompt 模板，无需离开当前系统或记忆额外的 URL。

### US-SNAILAI-02：运维人员在不同环境切换 SnailAI 地址
作为**运维人员**，我可以在部署时通过环境变量配置 SnailAI 控制台地址，开发环境指向本地 SnailAI，生产环境指向内网地址，无需修改前端源代码。

### US-SNAILAI-03：管理员在全屏 iframe 中操作 SnailAI
作为**管理员**，当我进入 SnailAI 页面时，控制台以全屏 iframe 形式展示，自动适配浏览器窗口高度，提供与独立打开 SnailAI 控制台一致的操作体验。

---

## 三、功能需求

### 3.1 iframe 嵌入与渲染

| 编号 | 需求描述 | 来源文件 |
|------|---------|---------|
| FR-SNAILAI-001 | 系统 MUST 通过 `<i-frame>` 全局组件以 iframe 方式嵌入 SnailAI 管理控制台 | `snailai/index.vue` 4 行 |
| FR-SNAILAI-002 | 系统 MUST 在 iframe 加载期间显示 v-loading 遮罩层，加载完成后自动关闭 loading（iFrame 组件内部处理，300ms 延迟） | `iFrame/index.vue` 15, 18-20 行 |
| FR-SNAILAI-003 | 系统 MUST 在浏览器窗口 resize 时自动重新计算 iframe 高度（`clientHeight - 94.5px`），确保全屏可用 | `iFrame/index.vue` 14, 22-24 行 |
| FR-SNAILAI-004 | 系统 MUST 在外层容器使用 `iframe-page` 和 `p-2 app-container` 样式类，内层使用 `iframe-page__inner` 类，提供圆角边框（14px）、表面背景色（`var(--app-surface-bg)`）和阴影效果 | `snailai/index.vue` 2-5, 14-19 行 |

### 3.2 环境配置

| 编号 | 需求描述 | 来源文件 |
|------|---------|---------|
| FR-SNAILAI-005 | 系统 MUST 通过 `import.meta.env.VITE_APP_SNAILAI_ADMIN` 读取 SnailAI 控制台地址 | `snailai/index.vue` 10 行 |
| FR-SNAILAI-006 | 系统 MUST 在 `ImportMetaEnv` 类型接口中声明 `VITE_APP_SNAILAI_ADMIN: string` | `src/types/env.d.ts` 19 行 |
| FR-SNAILAI-007 | 系统 SHOULD 在各环境配置文件（.env.development、.env.production）中配置对应的 SnailAI 地址 | `.env.*` 文件 |

### 3.3 安全性

| 编号 | 需求描述 |
|------|---------|
| FR-SNAILAI-008 | SnailAI 控制台 MUST 独立处理自身的认证与授权，前端不做 token 透传或 SSO 集成 |
| FR-SNAILAI-009 | 部署环境中 MUST 确保 SnailAI 控制台服务与 RuoYi-Vue-Plus 后端部署在同一内网或可控网络 |
| FR-SNAILAI-010 | iframe 内容的安全策略 MUST 由 SnailAI 控制台自行配置响应头（X-Frame-Options、CSP） |

---

## 四、关键实体

> 前端不持有 SnailAI 管理控制台的 TypeScript 类型定义。数据模型全部由 SnailAI 后端维护，前端仅通过 iframe 呈现 SnailAI 控制台的 Web UI。

### 环境配置

```bash
# .env.development
VITE_APP_SNAILAI_ADMIN = 'http://localhost:8900/snail-ai'
```

```bash
# .env.production
VITE_APP_SNAILAI_ADMIN = 'http://snailai.internal.company.com'
```

### URL 来源

```typescript
// src/views/monitor/snailai/index.vue
const url = ref(import.meta.env.VITE_APP_SNAILAI_ADMIN);
```

前端只存储一个 `Ref<string>` 类型的 url，通过 `v-model:src` 传递给 iFrame 组件。无参数拼接、无查询字符串处理、无运行时修改。

---

## 五、验收场景

### 场景 5.1：iframe 加载 SnailAI 控制台
- **Given** SnailAI 后端服务正常运行，`VITE_APP_SNAILAI_ADMIN` 配置了正确的地址
- **When** 管理员点击左侧菜单"系统监控" → "SnailAI"
- **Then** 页面加载，首先显示 v-loading 遮罩层
- **And** 约 300ms 后 loading 消失
- **And** iframe 内完整显示 SnailAI 管理控制台的登录页或首页（取决于会话状态）
- **And** iframe 高度自动填充浏览器可用区域

### 场景 5.2：SnailAI 控制台不可用
- **Given** SnailAI 后端服务未启动或地址配置错误
- **When** 管理员进入 SnailAI 页面
- **Then** loading 遮罩层在 300ms 后自动关闭
- **And** iframe 内显示浏览器默认的"无法访问此页面"或连接错误提示
- **And** 不会影响 RuoYi-Vue-Plus-UI 主应用正常运行

### 场景 5.3：浏览器窗口 resize
- **Given** SnailAI 页面已加载
- **When** 管理员缩放浏览器窗口
- **Then** iframe 高度自动适配新的窗口高度（`clientHeight - 94.5px`）
- **And** iframe 内 SnailAI 控制台布局正常

### 场景 5.4：多 iframe 页面共存
- **Given** 管理员同时打开"SnailAI"、"SnailJob"、"服务监控"三个 iframe 页面
- **When** 在不同标签页间切换
- **Then** 每个 iframe 独立运行，互不影响
- **And** 各 iframe 保持各自的 Session 状态

---

## 六、非功能需求

| 编号 | 需求描述 |
|------|---------|
| NFR-SNAILAI-001 | iframe 内 SnailAI 控制台的首次加载时间 SHOULD 在 5 秒内完成 |
| NFR-SNAILAI-002 | iframe 组件 MUST 不阻塞主应用的渲染 |
| NFR-SNAILAI-003 | SnailAI 控制台的认证 Session SHOULD 与主应用的 Token 独立管理 |
| NFR-SNAILAI-004 | iframe 嵌入 SHOULD 不引入 XSS 风险（URL 来自编译时注入的环境变量） |

---

## 七、依赖

| 依赖项 | 编号 | 类型 | 说明 |
|--------|------|------|------|
| iFrame 全局组件 | `src/components/iFrame/index.vue` | 组件依赖 | iframe 渲染、loading、resize 封装 |
| Vite 环境变量 | `VITE_APP_SNAILAI_ADMIN` | 配置依赖 | SnailAI 控制台地址 |
| TypeScript 类型声明 | `src/types/env.d.ts` | 类型依赖 | ImportMetaEnv 接口 |
| SnailAI Admin Server | SnailAI 后端 | 运行时依赖 | SnailAI 管理控制台 |
| 菜单/路由系统 | 后端动态路由 | 路由依赖 | "SnailAI"菜单项通过后端 getRouters() 返回 |

---

## 八、与同模式模块对比

| 模块 | 组件路径 | 环境变量 | 外部系统 |
|------|---------|---------|---------|
| SnailAI (feature-122) | `views/monitor/snailai/index.vue` | `VITE_APP_SNAILAI_ADMIN` | SnailAI Admin Console |
| SnailJob (013) | `views/monitor/snailjob/index.vue` | `VITE_APP_SNAILJOB_ADMIN` | SnailJob Admin Console |
| 服务监控 (012) | `views/monitor/admin/index.vue` | `VITE_APP_MONITOR_ADMIN` | Spring Boot Admin |

三个模块采用完全一致的 iframe 嵌入模式：仅 $~$20 行的 Vue SFC，复用同一个 iFrame 通用组件，通过不同环境变量注入外部系统地址。

---

## 九、待澄清事项

- [NEEDS CLARIFICATION] FR-SNAILAI-008: SnailAI 控制台是否需要与 RuoYi-Vue-Plus 统一登录（SSO）？当前 iframe 嵌入方案需要用户分别登录两个系统。
- [NEEDS CLARIFICATION] FR-SNAILAI-003: iframe 高度计算中 `94.5px` 偏移值是否在所有布局场景下准确？
