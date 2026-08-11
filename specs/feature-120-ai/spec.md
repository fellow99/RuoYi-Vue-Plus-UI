# feature-120-ai - 功能规格 (spec.md)

**模块编号：** feature-120
**模块名称：** AI 智能模块 (AI Chat)
**所属模块：** AI 智能 (AI)
**版本：** 6.0.0 (plus-ui)
**最后更新：** 2026-08-10

---

## 一、模块概述

### 1.1 定位

AI 智能模块是 RuoYi-Vue-Plus v6 版本新增的核心模块，为系统提供 AI 智能对话能力。前端通过 iframe 嵌入 Snail AI（SnailAI 的聊天界面），后端负责当前用户的身份注册和凭证生成，通过 Open API 方式将 RuoYi-Vue-Plus 的用户体系与 SnailAI 的用户体系打通。

前端职责聚焦于：获取当前登录 Token → 调用后端注册接口获取 SnailAI Open ID → 构建带认证参数的聊天 URL → 通过 iframe 加载 SnailAI 聊天界面。

### 1.2 解决的问题

- 管理员和业务用户需要一个 AI 智能助手来辅助日常工作（如数据分析、代码生成、业务咨询等）
- 需要一个统一的 AI 入口，整合在系统左侧菜单中，无需打开独立的 AI 应用
- 用户的身份需要在 SnailAI 中正确识别，以便 AI 可以获取用户上下文信息
- 需要安全的认证机制：当前登录 Token 作为可信凭证传递给 SnailAI，避免重复登录

### 1.3 范围

**包含：**
- AI 聊天页面（iframe 嵌入 SnailAI 聊天界面）
- 当前用户自动注册到 SnailAI Open API（registerCurrentSnailUser）
- 基于 Token 的可信凭证构建聊天 URL（openId + trustedCredential）
- 加载状态（v-loading）和错误状态（el-empty）展示
- 错误重试机制（"重新加载"按钮）
- iframe 权限配置（clipboard-read, clipboard-write）

**不包含：**
- SnailAI 聊天界面内部的任何 UI 逻辑（对话、Agent 选择、流式响应等）
- AI 模型的管理、训练、配置
- SnailAI 后端的开发、维护或二次开发
- 聊天记录在后端的存储和查询（由 SnailAI 自身管理）

---

## 二、用户故事

### US-AI-01：管理员使用 AI 智能助手
作为**管理员**，我可以通过左侧菜单"AI 智能"下的"AI 聊天"入口，在系统内嵌页面中与 AI 进行对话，获取业务咨询、数据分析、代码生成等帮助，无需切换到其他 AI 工具或平台。

### US-AI-02：用户身份自动注册
作为**已登录用户**，当我首次进入 AI 聊天页面时，系统自动将我的用户信息注册到 SnailAI（通过 Open API），生成唯一的 Open ID，后续对话可以基于此 ID 关联我的用户身份。

### US-AI-03：认证安全传递
作为**已登录用户**，我的 Token 不应直接暴露在 URL 或日志中。系统通过构建带参数的 chat URL 将认证信息传递给 SnailAI 的 iframe，确保安全性。

### US-AI-04：加载失败的优雅降级
作为**用户**，当 AI 聊天服务不可用或网络异常时，页面应显示友好的错误提示，并允许我点击"重新加载"按钮重试，而非显示空白页或崩溃。

---

## 三、功能需求

### 3.1 用户注册与认证

| 编号 | 需求描述 | 来源文件 |
|------|---------|---------|
| FR-AI-001 | 系统 MUST 在加载 AI 聊天页面前，调用 `POST /snail-ai/user/register` 接口将当前用户注册到 SnailAI Open API | `ai/chat/index.vue` 27-31 行 |
| FR-AI-002 | 系统 MUST 在注册成功后，从响应中获取 `openId` 字段作为 SnailAI 用户标识 | `ai/chat/index.vue` 28-31 行 |
| FR-AI-003 | 系统 MUST 在注册前检查当前登录 Token 是否存在（`getToken()`），不存在时显示"登录凭证不存在，请重新登录后再试" | `ai/chat/index.vue` 22-26 行 |
| FR-AI-004 | 系统 MUST 将 Token 作为 `trustedCredential` 参数传递给 SnailAI，与 `openId` 一同构建 chat URL | `ai/chat/index.vue` 13-16 行 |

### 3.2 iframe 聊天界面嵌入

| 编号 | 需求描述 | 来源文件 |
|------|---------|---------|
| FR-AI-005 | 系统 MUST 通过原生 iframe 嵌入 SnailAI 聊天界面，URL 格式为 `{baseUrl}/snail-chat/?openId={openId}&trustedCredential={token}` | `ai/chat/index.vue` 13-16, 47 行 |
| FR-AI-006 | 系统 MUST 在 iframe 加载过程中显示 v-loading 遮罩层 | `ai/chat/index.vue` 46 行 |
| FR-AI-007 | 系统 MUST 在加载失败或 URL 未构建完成时，显示 el-empty 空状态组件和错误描述文字，并提供"重新加载"按钮 | `ai/chat/index.vue` 48-50 行 |
| FR-AI-008 | 系统 MUST 为 iframe 设置 `allow="clipboard-read; clipboard-write"` 属性，允许 AI 聊天界面使用剪贴板功能 | `ai/chat/index.vue` 47 行 |

### 3.3 样式与布局

| 编号 | 需求描述 | 来源文件 |
|------|---------|---------|
| FR-AI-009 | 系统 MUST 将页面容器高度设置为 `calc(100vh - 123px)`，填满可用垂直空间 | `ai/chat/index.vue` 56 行 |
| FR-AI-010 | 系统 MUST 在小屏设备（≤768px）时将高度调整为 `calc(100vh - 88px)` | `ai/chat/index.vue` 77-79 行 |
| FR-AI-011 | 系统 MUST 使用圆角（`var(--app-radius-base)`）和页面背景色（`var(--el-bg-color-page)`）渲染容器 | `ai/chat/index.vue` 58-59 行 |
| FR-AI-012 | iframe MUST 为 100% 宽高，无边框（border: 0），背景色使用 `var(--app-surface-bg)` | `ai/chat/index.vue` 63-69 行 |

### 3.4 错误处理

| 编号 | 需求描述 | 来源文件 |
|------|---------|---------|
| FR-AI-013 | 系统 MUST 在 `registerCurrentSnailUser()` API 调用失败时，显示"加载 AI 聊天失败，请稍后重试"错误提示 | `ai/chat/index.vue` 33-34 行 |
| FR-AI-014 | 系统 MUST 在 `openId` 为空或 API 返回数据不完整时，显示"获取 AI 用户身份失败"错误提示 | `ai/chat/index.vue` 28-31 行 |
| FR-AI-015 | 系统 MUST 提供"重新加载"按钮，点击后重新执行 `loadChat()` 流程 | `ai/chat/index.vue` 49 行 |
| FR-AI-016 | `loadChat()` 函数 MUST 在 finally 块中将 loading 状态设为 false，确保无论成功或失败都关闭 loading | `ai/chat/index.vue` 35-37 行 |

---

## 四、关键实体

### 4.1 SnailOpenApiUser

```typescript
// src/api/ai/agent/types.ts
export interface SnailOpenApiUser {
  openId: string;          // SnailAI 用户唯一标识
  nickname?: string;       // 用户昵称
  externalId?: string;     // 外部系统用户ID（RuoYi-Vue-Plus 的用户ID）
  created?: boolean;       // 是否为新注册用户
}
```

### 4.2 Chat URL 参数

| 参数 | 来源 | 说明 |
|------|------|------|
| `openId` | `registerCurrentSnailUser()` 返回 | SnailAI Open API 用户标识 |
| `trustedCredential` | `getToken()` 返回 | 当前登录 Token，作为可信凭证 |

### 4.3 API 端点

| 端点 | 方法 | 说明 | 返回类型 |
|------|------|------|---------|
| `/snail-ai/user/register` | POST | 注册/获取当前用户的 SnailAI Open ID | `AxiosPromise<SnailOpenApiUser>` |

---

## 五、验收场景

### 场景 5.1：正常加载 AI 聊天
- **Given** 用户已登录，Token 有效，SnailAI 后端服务正常
- **When** 点击左侧菜单"AI 智能" → "AI 聊天"
- **Then** 页面显示 v-loading 遮罩
- **And** 调用 POST /snail-ai/user/register
- **And** 获取 openId 后构建 chat URL
- **And** iframe 显示 SnailAI 聊天界面（可能是 SnailAI 的欢迎页或历史对话）
- **And** loading 遮罩消失

### 场景 5.2：Token 不存在
- **Given** 用户登录态过期或未登录
- **When** 进入 AI 聊天页面
- **Then** 不调用注册 API
- **And** 显示 el-empty 组件，描述文字为"登录凭证不存在，请重新登录后再试"
- **And** "重新加载"按钮可见

### 场景 5.3：注册 API 失败
- **Given** 用户已登录，但 SnailAI 后端不可用
- **When** 进入 AI 聊天页面
- **Then** registerCurrentSnailUser() 调用失败
- **And** 显示 el-empty 组件，描述文字为"加载 AI 聊天失败，请稍后重试"
- **When** 点击"重新加载"按钮
- **Then** 重新执行 loadChat() 流程

### 场景 5.4：openId 为空
- **Given** registerCurrentSnailUser() 返回成功但 openId 为空
- **When** 进入 AI 聊天页面
- **Then** 显示 el-empty 组件，描述文字为"获取 AI 用户身份失败"
- **And** "重新加载"按钮可见

### 场景 5.5：小屏设备响应式
- **Given** 用户使用移动设备（宽度 ≤ 768px）
- **When** 进入 AI 聊天页面
- **Then** 页面容器高度为 `calc(100vh - 88px)`
- **And** iframe 在移动视口内完整显示，无溢出

### 场景 5.6：重新加载重试
- **Given** 第一次加载失败，错误提示已显示
- **When** 点击"重新加载"按钮
- **Then** loading 状态重新启动
- **And** 重新调用 loadChat() → registerCurrentSnailUser()
- **When** 第二次加载成功
- **Then** iframe 正确显示 SnailAI 聊天界面

---

## 六、非功能需求

| 编号 | 需求描述 |
|------|---------|
| NFR-AI-001 | Token MUST 不通过 URL query string 明文字段传递到非受信域。当前设计通过 `trustedCredential` 参数传递，应由 SnailAI 后端在服务端进行验证，不在客户端侧暴露 |
| NFR-AI-002 | iframe 内的 SnailAI 聊天界面的性能（加载速度、流式响应延迟）取决于 SnailAI 后端服务，前端不应进行额外干预 |
| NFR-AI-003 | 页面组件的初始化和 API 调用 MUST 在 `onMounted` 生命周期中执行，避免阻塞路由跳转 |
| NFR-AI-004 | 错误处理 MUST 使用 try/catch/finally 模式，确保 loading 状态在所有路径（成功/失败）中都被正确清除 |

---

## 七、依赖

| 依赖项 | 编号 | 类型 | 说明 |
|--------|------|------|------|
| SnailAI Open API | `src/api/ai/agent/index.ts` | API 依赖 | registerCurrentSnailUser 注册接口 |
| SnailOpenApiUser 类型 | `src/api/ai/agent/types.ts` | 类型依赖 | 注册接口返回类型 |
| getToken 工具 | `src/utils/auth.ts` | 工具依赖 | 获取当前登录 Token |
| Vite 环境变量 | `VITE_APP_BASE_API` | 配置依赖 | API 基础路径（用于构建 chat URL） |
| SnailAI 后端服务 | SnailAI Chat Server | 运行时依赖 | 提供 AI 聊天界面，通过 `/snail-chat/` 路径访问 |
| 菜单/路由系统 | 后端动态路由 | 路由依赖 | "AI 聊天"菜单项通过后端 getRouters() 返回 |

---

## 八、待澄清事项

- [NEEDS CLARIFICATION] FR-AI-004: Token 通过 URL query string 的 `trustedCredential` 参数传递是否存在安全风险？是否应考虑使用 POST 消息或临时一次性 Token 替代？
- [NEEDS CLARIFICATION] FR-AI-001: `registerCurrentSnailUser()` 是否在每次进入页面时都调用？如果用户已在 SnailAI 注册过，是否存在缓存机制避免重复注册？
- [NEEDS CLARIFICATION] FR-AI-005: SnailAI 聊天界面是否支持深色模式？iframe 内的主题是否能与主应用主题同步？
