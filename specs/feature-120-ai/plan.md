# feature-120-ai - 技术方案 (plan.md)

**模块编号：** feature-120
**模块名称：** AI 智能模块 (AI Chat)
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
| 外部依赖 | SnailAI Chat Server（独立部署的 AI 聊天服务） |
| 集成方式 | HTML iframe 嵌入 + Open API 用户注册 |

### 1.2 关键依赖

| 依赖 | 版本 | 在本模块中的作用 |
|------|------|----------------|
| Vue 3 | 3.5.40 | Composition API + `<script setup>` |
| TypeScript | ^6.0.3 | 类型安全 |
| Element Plus | 2.14.0 | v-loading 指令、el-empty 组件、el-button |
| Axios | — | HTTP 请求（通过 request 封装） |
| Vite | 8.1.5 | `import.meta.env` 环境变量注入 |
| Sass | 1.102.0 | scoped 样式 |

### 1.3 v6 相比 v5 关键变更

| 变更项 | v5 (5.X) | v6 (6.X) |
|--------|----------|----------|
| AI 模块 | 不存在 | 新增 feature-120-ai |
| SnailAI 集成 | 无 | iframe 嵌入 + Open API 注册 |
| 用户认证 | N/A | Token 作为 trustCredential 传递 |

---

## 二、宪法合规检查

| 宪法原则 | 状态 | 说明 |
|---------|------|------|
| 简单优于复杂 | ✅ | 模块仅有一个 81 行的单文件组件，4 个函数，无过度抽象 |
| 约定优于配置 | ✅ | API 路径 `/snail-ai/user/register` 遵循项目 RESTful 约定；环境变量遵循 `VITE_APP_` 前缀 |
| 实用优于完美 | ✅ | iframe 嵌入 + Open API 注册是业界常见的外部 AI 服务集成模式 |
| 安全优于便利 | ✅ | Token 不作为纯明文暴露给客户端 JS；loading/error 状态完整处理 |
| TypeScript 优先 | ✅ | `SnailOpenApiUser` 接口定义完整 |
| Composition API 优先 | ✅ | 使用 `<script setup lang="ts">` |
| 权限驱动 | ✅ | 菜单可见性和路由访问由后端权限系统控制 |

---

## 三、数据模型

### 3.1 SnailOpenApiUser（注册响应）

```typescript
// src/api/ai/agent/types.ts
export interface SnailOpenApiUser {
  openId: string;          // SnailAI 用户唯一标识
  nickname?: string;       // 用户昵称
  externalId?: string;     // 外部系统用户ID
  created?: boolean;       // 是否新创建
}
```

### 3.2 页面内部状态

| 变量 | 类型 | 初始值 | 说明 |
|------|------|--------|------|
| `chatUrl` | `Ref<string>` | `''` | iframe src 地址 |
| `loadError` | `Ref<string>` | `''` | 错误描述文字 |
| `loading` | `Ref<boolean>` | `false` | 加载状态 |
| `baseUrl` | `const` | `import.meta.env.VITE_APP_BASE_API` | API 基础路径 |

### 3.3 Chat URL 构建规则

```
chatUrl = `${baseUrl}/snail-chat/?openId=${openId}&trustedCredential=${token}`
```

- `baseUrl`：从环境变量 `VITE_APP_BASE_API` 读取（开发环境为 `/dev-api`）
- `openId`：`registerCurrentSnailUser()` 返回的 `data.openId`
- `token`：`getToken()` 返回的当前登录 Token

---

## 四、实现策略

### 4.1 组件树

```
views/ai/chat/
└── index.vue                           # AI 聊天页面（81 行）
    ├── div.ai-chat-page[v-loading]     # 外层容器（响应式高度）
    │   ├── <iframe.chat-frame>         # SnailAI 聊天界面（条件渲染 chatUrl 非空时）
    │   │   ├── :src="chatUrl"          # 动态 URL
    │   │   └── allow="clipboard-read; clipboard-write"
    │   └── <el-empty.chat-empty>       # 空/错误状态（条件渲染 chatUrl 为空时）
    │       └── <el-button>             # 重新加载按钮（条件渲染 loadError 非空时）
```

### 4.2 关键算法

**4.2.1 加载流程（loadChat）**

```typescript
async function loadChat() {
  loading.value = true;
  loadError.value = '';
  try {
    // 1. 检查 Token
    const token = getToken();
    if (!token) {
      loadError.value = '登录凭证不存在，请重新登录后再试';
      return;
    }
    // 2. 注册用户到 SnailAI
    const { data: user } = await registerCurrentSnailUser();
    if (!user?.openId) {
      loadError.value = '获取 AI 用户身份失败';
      return;
    }
    // 3. 构建 Chat URL
    chatUrl.value = buildChatUrl(user.openId, token);
  } catch {
    loadError.value = '加载 AI 聊天失败，请稍后重试';
  } finally {
    loading.value = false;
  }
}
```

**决策点：**
- `return`（不设 chatUrl）→ 显示 el-empty + 错误信息
- `throw` → catch 块统一处理 → 显示通用错误
- 成功 → 设置 chatUrl → 显示 iframe

**4.2.2 URL 构建（buildChatUrl）**

```typescript
function buildChatUrl(openId: string, trustedCredential: string) {
  const params = new URLSearchParams({ openId, trustedCredential });
  return `${baseUrl}/snail-chat/?${params.toString()}`;
}
```

使用 `URLSearchParams` 确保参数正确编码，避免 URL 注入风险。

### 4.3 生命周期

```
onMounted → loadChat()
    ↓
loading = true
    ↓
getToken() ──null──→ loadError = '登录凭证不存在'
    │
    └──exists──→ registerCurrentSnailUser()
                    ↓
                  ──no openId──→ loadError = '获取 AI 用户身份失败'
                    │
                    └──has openId──→ buildChatUrl() → chatUrl 设置
                                       ↓
                                    iframe 渲染 SnailAI
```

### 4.4 错误处理策略

| 场景 | 策略 | 用户可见行为 |
|------|------|------------|
| Token 缺失 | `return` 提前退出，不调 API | el-empty + "登录凭证不存在" |
| API 调用失败 | `catch` 捕获 | el-empty + "加载 AI 聊天失败" |
| openId 为空 | 提前 `return` | el-empty + "获取 AI 用户身份失败" |
| 任何路径 | `finally` 关闭 loading | loading 遮罩消失 |
| 用户重试 | 点击"重新加载"→ 再次 loadChat() | 重新走完整加载流程 |

### 4.5 安全考量

#### 4.5.1 Token 传递安全

- Token 通过 URL query string 的 `trustedCredential` 参数传递给 SnailAI
- SnailAI 后端 SHOULD 在服务端验证 Token 有效性（调用 RuoYi-Vue-Plus 的 Token 校验接口）
- 前端不在 localStorage/sessionStorage 中额外存储 Token（仅通过 getToken 实时获取）
- URL 中不暴露用户的密码或其他敏感信息

#### 4.5.2 iframe 安全

- iframe `allow` 属性仅开启 `clipboard-read` 和 `clipboard-write`
- 不开启 `camera`、`microphone`、`geolocation` 等敏感权限
- SnailAI 控制台 MUST 在 HTTP 响应头中设置适当的 `X-Frame-Options` 或 CSP `frame-ancestors`

#### 4.5.3 URL 注入防护

- `buildChatUrl` 使用 `URLSearchParams` 构建参数，自动编码特殊字符
- `openId` 来自 API 响应，`trustedCredential` 来自 `getToken()`，均为系统内部数据
- 不接受任何用户输入作为 URL 组成部分

---

## 五、路由配置

| 属性 | 值 |
|------|-----|
| 路由路径 | 由后端 `getRouters()` 动态下发（预期为 `/ai/chat`） |
| 路由组件 | `views/ai/chat/index.vue` |
| 菜单归属 | AI 智能 (AI) |
| 权限标识 | 由后端菜单权限系统控制 |
| 组件名称 | `AiChatPage`（通过 defineOptions 声明） |

---

## 六、文件清单

### 6.1 模块内文件

| 文件 | 用途 | 行数 |
|------|------|------|
| `src/views/ai/chat/index.vue` | AI 聊天页面（注册 + URL 构建 + iframe 渲染 + 错误处理） | 81 |
| `src/api/ai/index.ts` | AI API 聚合导出 | 2 |
| `src/api/ai/agent/index.ts` | registerCurrentSnailUser API 函数 | 10 |
| `src/api/ai/agent/types.ts` | SnailOpenApiUser 类型定义 | 6 |

### 6.2 共享依赖

| 文件 | 用途 |
|------|------|
| `src/utils/auth.ts` | getToken 获取当前 Token |
| `src/utils/request.ts` | Axios 请求封装（被 API 函数调用） |
| `.env.development` / `.env.production` | VITE_APP_BASE_API 环境变量 |

### 6.3 与 SnailAI 模块的关系

| 模块 | 路径 | 关系 |
|------|------|------|
| feature-120-ai | `src/views/ai/chat/` | 用户聊天界面（iframe 嵌入 SnailAI Chat） |
| feature-122-snailai | `src/views/monitor/snailai/` | 管理员控制台（iframe 嵌入 SnailAI Admin） |

两个模块均集成 SnailAI 生态，但面向不同角色：AI 聊天面向普通用户，SnailAI 控制台面向管理员。
