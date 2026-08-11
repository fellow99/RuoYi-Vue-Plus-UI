# 013-定时任务 - 功能规格 (spec.md)

**模块编号：** 013
**模块名称：** 定时任务 (Job / SnailJob)
**所属模块：** 系统监控 (Monitor)
**版本：** 6.0.0 (plus-ui)
**最后更新：** 2026-08-10

---

## 一、模块概述

### 1.1 定位

定时任务模块为 RuoYi-Vue-Plus v6 系统提供分布式任务调度管理能力。v6 版本用 SnailJob 替代了 v5 中的 Quartz 调度框架，前端不再维护独立的定时任务 CRUD 页面，而是通过 iframe 嵌入 SnailJob 管理控制台（SnailJob Admin Console），将任务管理、日志查看、执行器管理等功能完全委托给 SnailJob 自身的 Web UI。

前端仅负责提供一个干净的 iframe 容器和正确的控制台地址。

### 1.2 解决的问题

- 管理员需要一个入口来管理分布式定时任务（CRUD、启停、手动触发）
- 运维人员需要查看任务执行日志、追踪执行历史
- 开发人员需要管理执行器注册信息和工作流 DAG 编排
- 与 v5 的 Quartz 页面相比，SnailJob 内建更丰富的分布式特性（分片、重试、失败告警）

### 1.3 范围

**包含：**
- iframe 嵌入 SnailJob 管理控制台，全屏可用区域渲染
- 通过环境变量 `VITE_APP_SNAILJOB_ADMIN` 动态配置控制台地址
- iframe 加载过程中的 loading 状态指示
- 浏览器窗口 resize 时自动适配 iframe 高度
- 多标签页（tagsView）中作为独立的 iframe 视图管理

**不包含：**
- SnailJob 控制台内部的任何 UI 逻辑、API 调用、数据模型
- 定时任务的后端调度逻辑、执行器通信、数据库表设计
- SnailJob 控制台的开发、维护或二次开发

---

## 二、用户故事

### US-013-01：管理员访问 SnailJob 控制台
作为**管理员**，我可以通过左侧菜单"系统监控"下的"定时任务"入口，在系统内嵌页面中直接使用 SnailJob 管理控制台完成定时任务的增删改查、启停、手动触发和工作流编排，无需离开当前系统或记忆额外的 URL。

### US-013-02：管理员在不同环境切换 SnailJob 地址
作为**运维人员**，我可以在部署时通过环境变量配置 SnailJob 控制台地址，开发环境指向本地 SnailJob，生产环境指向内网地址，无需修改前端源代码。

### US-013-03：管理员在全屏 iframe 中操作 SnailJob
作为**管理员**，当我进入定时任务页面时，SnailJob 控制台以全屏 iframe 形式展示，自动适配浏览器窗口高度，提供与独立打开 SnailJob 一致的操作体验。

---

## 三、功能需求

### 3.1 iframe 嵌入与渲染

| 编号 | 需求描述 | 来源文件 |
|------|---------|---------|
| FR-013-001 | 系统 MUST 通过 `<i-frame>` 全局组件以 iframe 方式嵌入 SnailJob 管理控制台 | `index.vue` 4 行 |
| FR-013-002 | 系统 MUST 在 iframe 加载期间显示 v-loading 遮罩层，加载完成后（300ms 延迟）自动关闭 loading | `iFrame/index.vue` 2, 18-20 行 |
| FR-013-003 | 系统 MUST 在浏览器窗口 resize 时自动重新计算 iframe 高度（`clientHeight - 94.5px`），确保全屏可用 | `iFrame/index.vue` 14, 22-24 行 |
| FR-013-004 | 系统 MUST 在外层容器使用 `iframe-page` 样式类，内层使用 `iframe-page__inner` 类包裹 i-frame 组件，提供圆角边框（14px）、表面背景色和阴影视觉效果 | `index.vue` 2-5, 14-19 行 |
| FR-013-005 | 系统 MUST 在 tagsView store 中将此 iframe 页面作为独立 iframe 视图管理（addIframeView/delIframeView/getIframeViews） | `store/modules/tagsView.ts` 71-96 行 |

### 3.2 环境配置

| 编号 | 需求描述 | 来源文件 |
|------|---------|---------|
| FR-013-006 | 系统 MUST 通过 `import.meta.env.VITE_APP_SNAILJOB_ADMIN` 读取 SnailJob 控制台地址 | `index.vue` 10 行 |
| FR-013-007 | 系统 MUST 在 `ImportMetaEnv` 类型接口中声明 `VITE_APP_SNAILJOB_ADMIN: string` | `src/types/env.d.ts` 18 行 |
| FR-013-008 | 系统 SHOULD 在各环境配置文件（.env.development, .env.production）中配置对应的 SnailJob 地址 | `.env.*` 文件 |

### 3.3 安全性

| 编号 | 需求描述 |
|------|---------|
| FR-013-009 | SnailJob 控制台 MUST 独立处理自身的认证与授权，前端不做 token 透传或 SSO 集成，仅通过 HTTP Referer 机制由 SnailJob 后端自行校验请求来源 |
| FR-013-010 | 部署环境中 MUST 确保 SnailJob 控制台服务与 RuoYi-Vue-Plus 后端部署在同一内网或可控网络，避免跨域和非受信来源访问 |
| FR-013-011 | iframe 内容的安全策略 MUST 由 SnailJob 控制台自行配置响应头（X-Frame-Options、CSP），前端 iframe 组件不做额外限制（`frameborder="no"`, `scrolling="auto"`） |

---

## 四、关键实体

| 实体 | 说明 | 所属系统 | 备注 |
|------|------|---------|------|
| JobInfo | 任务配置信息 | SnailJob 后端 | 任务名称、任务分组、Cron 表达式、任务类型、任务参数、状态等 |
| JobLog | 任务执行日志 | SnailJob 后端 | 日志 ID、任务 ID、执行时间、执行耗时、执行状态、执行结果、错误信息 |
| JobExecutor | 执行器信息 | SnailJob 后端 | 执行器名称、地址、注册方式、在线状态、客户端版本 |
| DAG Workflow | DAG 工作流定义 | SnailJob 后端 | 节点编排、依赖关系、并发控制、失败重试策略 |

> 前端不持有以上实体的 TypeScript 类型定义，数据模型完全由 SnailJob 控制台管理。

---

## 五、验收场景

### 场景 5.1：iframe 加载 SnailJob 控制台
- **Given** SnailJob 后端服务正常运行，`VITE_APP_SNAILJOB_ADMIN` 配置了正确的地址
- **When** 管理员点击左侧菜单"系统监控" → "定时任务"
- **Then** 页面加载，首先显示 v-loading 遮罩层
- **And** 约 300ms 后 loading 消失
- **And** iframe 内完整显示 SnailJob 管理控制台的登录页或首页（取决于会话状态）
- **And** iframe 高度自动填充浏览器可用区域

### 场景 5.2：SnailJob 控制台不可用
- **Given** SnailJob 后端服务未启动或地址配置错误
- **When** 管理员进入定时任务页面
- **Then** loading 遮罩层在 300ms 后自动关闭
- **And** iframe 内显示浏览器默认的"无法访问此页面"或连接错误提示
- **And** 不会影响 RuoYi-Vue-Plus-UI 主应用的正常运行

### 场景 5.3：浏览器窗口 resize
- **Given** 定时任务页面已加载，SnailJob 控制台正常显示
- **When** 管理员缩放浏览器窗口或切换显示器分辨率
- **Then** iframe 高度自动适配新的窗口高度（`clientHeight - 94.5px`）
- **And** iframe 内的 SnailJob 控制台布局正常，无多余滚动条或空白

### 场景 5.4：环境 URL 切换
- **Given** 开发环境 `.env.development` 中 `VITE_APP_SNAILJOB_ADMIN` 设为 `http://localhost:9000/admin`
- **And** 生产环境 `.env.production` 中 `VITE_APP_SNAILJOB_ADMIN` 设为 `http://192.168.1.100:9000/admin`
- **When** 分别在对应环境构建并运行
- **Then** iframe 加载对应环境的 SnailJob 控制台地址

### 场景 5.5：多标签页切换
- **Given** 管理员已在"定时任务"标签页中打开了 SnailJob 控制台
- **When** 管理员切换到其他标签页（如"用户管理"），然后再切换回"定时任务"
- **Then** iframe 内 SnailJob 控制台保持之前的操作状态（由浏览器缓存 iframe 会话）
- **And** 不会触发重新加载或丢失会话

---

## 六、非功能需求

| 编号 | 需求描述 |
|------|---------|
| NFR-013-001 | iframe 内 SnailJob 控制台的首次加载时间 SHOULD 在 5 秒内完成（取决于 SnailJob 服务的性能和网络状况） |
| NFR-013-002 | iframe 组件 MUST 不阻塞主应用的渲染，loading 过渡 MUST 平滑（300ms 防闪烁延迟） |
| NFR-013-003 | 窗口 resize 事件处理 SHOULD 使用防抖机制（当前实现每次 resize 都更新），避免性能问题 |
| NFR-013-004 | SnailJob 控制台的认证 Session SHOULD 与主应用的 Token 独立管理，互不影响 |
| NFR-013-005 | iframe 嵌入 SHOULD 不引入 XSS 风险。前端仅设置 `src` 属性为环境变量配置的值，不做任何动态拼接或用户输入注入 |

---

## 七、依赖

| 依赖项 | 编号 | 类型 | 说明 |
|--------|------|------|------|
| iFrame 全局组件 | `src/components/iFrame/index.vue` | 组件依赖 | 提供 iframe 渲染、loading 状态、自适应高度的通用封装 |
| Vite 环境变量 | `VITE_APP_SNAILJOB_ADMIN` | 配置依赖 | 在 `.env.*` 文件中定义，构建时注入 `import.meta.env` |
| TypeScript 类型声明 | `src/types/env.d.ts` | 类型依赖 | `ImportMetaEnv` 接口声明确保 TypeScript 类型安全 |
| tagsView Store | `src/store/modules/tagsView.ts` | 状态依赖 | iframe 视图的添加、删除、查询管理 |
| SnailJob 后端服务 | SnailJob Admin Server | 运行时依赖 | 提供定时任务管理的 Web 控制台，前端通过 iframe 嵌入 |
| 菜单/路由系统 | 后端动态路由 | 路由依赖 | "定时任务"菜单项通过后端 `getRouters()` 接口返回，前端动态注册路由 |

---

## 八、待澄清事项

- [NEEDS CLARIFICATION] FR-013-009: SnailJob 与 RuoYi-Vue-Plus 之间是否需要统一的 SSO 单点登录？当前 iframe 嵌入方案导致用户需要分别登录两个系统，如果后续需要统一认证体验，需评估 OAuth2/OIDC 集成方案。
- [NEEDS CLARIFICATION] FR-013-003: iframe 高度计算中的 `94.5px` 偏移值是否在所有布局场景下都准确（顶部导航栏高度变化、标签页显隐、侧边栏折叠等）？
- [NEEDS CLARIFICATION] FR-013-002: 300ms 固定延迟可能在某些网络条件下（SnailJob 响应极快或极慢）体验不佳，是否考虑通过 iframe `onload` 事件精确控制 loading 关闭时机？
