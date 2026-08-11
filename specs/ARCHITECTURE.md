# 整体架构文档 (ARCHITECTURE.md)

**版本：** 6.0.0
**最后更新：** 2026-08-10
**项目：** plus-ui（RuoYi-Vue-Plus 官方前端）

---

## 一、系统架构概述

### 1.1 架构风格

plus-ui v6.0.0 采用**前后端分离的分层架构 + 组件化模块设计**，基于 Vue 3 Composition API + TypeScript + Element Plus 构建的单页应用（SPA）：

```
┌─────────────────────────────────────────────────────────────┐
│                      用户浏览器                              │
│            (Vue 3.5 + TS 6.0 + Element Plus 2.14)           │
│  ┌─────────────┬─────────────┬─────────────┬─────────────┐  │
│  │   Views     │    Pinia    │  Vue Router │    Axios    │  │
│  │   页面层     │   状态层     │   路由层     │    API层    │  │
│  └─────────────┴─────────────┴─────────────┴─────────────┘  │
└─────────────────────────────────────────────────────────────┘
                               │
                               │ HTTP/HTTPS + JSON（可选 RSA+AES 加密）
                               ▼
┌─────────────────────────────────────────────────────────────┐
│                      Nginx 网关                              │
│             (反向代理 / 静态资源 / 负载均衡)                   │
└─────────────────────────────────────────────────────────────┘
                               │
          ┌────────────────────┼────────────────────┐
          ▼                    ▼                    ▼
┌──────────────────┐ ┌──────────────────┐ ┌──────────────────┐
│  /dev-api        │ │  /resource/      │ │  /snail-job      │
│  业务 REST API    │ │  message (SSE)   │ │  SnailJob 控制台  │
│  ruoyi-admin     │ │  消息推送         │ │  :8800           │
│  :8080           │ │                  │ │                  │
└──────────────────┘ └──────────────────┘ └──────────────────┘
                               │
          ┌────────────────────┼────────────────────┐
          ▼                    ▼                    ▼
┌──────────────────┐ ┌──────────────────┐ ┌──────────────────┐
│  MySQL           │ │  Redis           │ │  MinIO / RustFS  │
│  数据库           │ │  缓存 / 分布式锁  │ │  文件存储         │
└──────────────────┘ └──────────────────┘ └──────────────────┘
                               │
          ┌────────────────────┼────────────────────┐
          ▼                    ▼
┌──────────────────┐ ┌──────────────────┐
│  monitor-admin   │ │  snailai-srv     │
│  SBA 服务监控     │ │  AI 服务         │
│  :9090           │ │  :8900           │
└──────────────────┘ └──────────────────┘
```

### 1.2 架构特点

- **前后端分离：** 前端独立项目（plus-ui），通过 HTTP REST API 与后端通信
- **组件化设计：** Vue 单文件组件（SFC），`<script setup>` 语法，TypeScript 类型安全
- **无状态认证：** JWT Bearer Token，存储在 `localStorage`（`@vueuse/useStorage`），通过 Axios 拦截器自动携带
- **动态路由：** 菜单权限从后端获取，前端根据权限标识动态生成路由表
- **接口加密：** 可选的 RSA + AES 动态密钥混合加密，环境变量 `VITE_APP_ENCRYPT` 控制
- **统一消息推送：** 支持 SSE（默认）和 WebSocket，通过 `notice` store 统一管理
- **响应式布局：** 支持桌面/移动端自适应，侧边栏可折叠

### 1.3 v6 vs v5 架构变化

| 变化项 | v5 (5.X) | v6 (6.X) |
|--------|----------|----------|
| 包管理器 | npm | pnpm |
| 构建工具 | Vite 4.x + esbuild | Vite 8.x + Rolldown |
| TypeScript | 5.x | 6.0.3 |
| Vue | 3.3 | 3.5.40 |
| Pinia | 2.x | 4.0.2 |
| Vue Router | 4.x | 5.2.0 |
| Element Plus | 2.3 | 2.14.3 |
| 样式方案 | Tailwind CSS | UnoCSS (Wind3 preset) |
| 代码检查 | ESLint + Prettier | oxlint + oxfmt (Rust 实现) |
| 状态管理 | 7 个 Store（含 notice） | 7 个 Store（notice 改为 SSE/WebSocket 消息推送） |
| 多租户 | 前端有租户切换 | 移除多租户 |
| 消息推送 | 分散的通知组件 | 统一 notice store + SSE/WebSocket |
| AI 模块 | 无 | AI Chat 页面 + SnailAI 控制台 |
| 工作流 | bpmn-js 流程设计器 | 流程设计器 + 任务管理增强 |

---

## 二、前端分层架构

### 2.1 五层架构模型

plus-ui 遵循清晰的分层架构，从上到下依次为：

```
┌────────────────────────────────────────────────────────────┐
│                    Views 层 (页面层)                        │
│  src/views/ — 页面级组件                                     │
│  • 业务页面组件                                              │
│  • 用户交互处理                                              │
│  • 数据组装与展示                                            │
└────────────────────────────────────────────────────────────┘
                               │
                               ▼
┌────────────────────────────────────────────────────────────┐
│                 Components 层 (组件层)                       │
│  src/components/ — 公共/业务组件                              │
│  • 公共组件（Breadcrumb、Pagination、RightToolbar 等）       │
│  • 业务组件（Editor、FileUpload、DictTag 等）                │
│  • 流程组件（Process 流程设计器）                             │
│  • Layout 布局组件（Navbar、Sidebar、TagsView）              │
└────────────────────────────────────────────────────────────┘
                               │
                               ▼
┌────────────────────────────────────────────────────────────┐
│                  Composables 层 (组合函数)                   │
│  src/hooks/ — 可复用逻辑封装                                  │
│  • 表格操作（useTable）                                      │
│  • 表单操作（useForm）                                       │
│  • 弹窗操作（useDialog）                                     │
│  • 异步操作（useAsync）                                      │
│  • 树操作（useTree）                                         │
└────────────────────────────────────────────────────────────┘
                               │
                               ▼
┌────────────────────────────────────────────────────────────┐
│                     API 层 (接口层)                          │
│  src/api/ — HTTP 请求封装 + 接口定义                          │
│  src/utils/request.ts — Axios 实例 + 拦截器                 │
│  • 请求/响应加密/解密                                        │
│  • Token 自动注入                                           │
│  • 重复提交防护                                             │
│  • 错误统一处理                                             │
└────────────────────────────────────────────────────────────┘
                               │
                               ▼
┌────────────────────────────────────────────────────────────┐
│                   Store 层 (状态层)                          │
│  src/store/modules/ — Pinia 全局状态管理                     │
│  • user — 用户信息、Token、权限                              │
│  • permission — 动态路由、菜单                               │
│  • app — 侧边栏、设备类型、语言                               │
│  • settings — 主题、布局配置                                 │
│  • tagsView — 标签页导航                                     │
│  • dict — 字典数据缓存                                       │
│  • notice — SSE/WebSocket 消息推送                          │
└────────────────────────────────────────────────────────────┘
```

### 2.2 各层职责详解

#### Views 层 (页面层)
- **位置：** `src/views/`
- **职责：**
  - 页面级组件，按功能模块组织（`system/`、`monitor/`、`tool/`、`workflow/`、`ai/`、`demo/`）
  - 业务逻辑组装，调用 API 和 Store
  - 用户交互处理（表单提交、列表查询、批量操作）
  - 权限控制（通过 `v-hasPermi`、`v-hasRole` 指令）

#### Components 层 (组件层)
- **位置：** `src/components/` + `src/layout/`
- **职责：**
  - **公共组件：** Breadcrumb（面包屑）、Pagination（分页）、RightToolbar（表格工具栏）、SvgIcon（SVG 图标）、Hamburger（侧边栏折叠）、Screenfull（全屏）等
  - **业务组件：** Editor（WangEditor 富文本）、FileUpload（文件上传）、ImageUpload（图片上传含裁剪）、DictTag（字典标签）、IconSelect（图标选择）、UserSelect（用户选择）、RoleSelect（角色选择）等
  - **布局组件：** `layout/index.vue`（根布局）→ `Navbar.vue`（顶部导航）+ `Sidebar/`（侧边栏菜单）+ `TagsView/`（标签页导航）+ `AppMain.vue`（主内容区）+ `Settings/`（布局设置面板）
  - **流程组件：** Process（流程设计器）
  - **特殊组件：** iFrame（内嵌外部页面）、ParentView（父级路由容器）、InnerLink（内部链接）

#### Composables 层 (组合函数)
- **位置：** `src/hooks/`
- **职责：**
  - 可复用逻辑封装，替代 Vue 2 的 Mixins
  - 按功能域分类：`async/`（异步操作）、`dialog/`（弹窗管理）、`form/`（表单状态）、`table/`（表格状态）、`tree/`（树操作）
  - 生命周期管理（`onMounted`、`onUnmounted` 等）
  - 与 Store 和 API 层交互

#### API 层 (接口层)
- **位置：** `src/api/` + `src/utils/request.ts`
- **核心：** Axios 实例 `service`，配置了完整的请求/响应拦截器链
- **职责：**
  - HTTP 请求封装（GET/POST/PUT/DELETE）
  - 接口定义按模块组织：`system/`、`monitor/`、`tool/`、`workflow/`、`ai/`、`demo/`
  - 请求参数加密（RSA 公钥加密 AES 密钥 + AES 加密请求体）
  - 响应数据解密（RSA 私钥解密 AES 密钥 + AES 解密响应体）
  - Token 自动注入（`Authorization: Bearer <token>`）
  - 多语言请求头（`Content-Language`）
  - 客户端标识（`clientid`）
  - 重复提交防护（session 级别的请求去重）
  - 统一错误处理（401 登录过期弹窗、500 错误提示）

#### Store 层 (状态层)
- **位置：** `src/store/modules/`
- **职责：**
  - 全局状态管理（Pinia，Composition API 风格）
  - 用户信息状态（`user` store：Token、角色、权限）
  - 权限路由状态（`permission` store：动态路由生成、菜单管理）
  - 应用全局状态（`app` store：侧边栏折叠、设备类型、Element Plus 国际化语言包）
  - 系统设置状态（`settings` store：主题色、布局方式、标签页配置）
  - 标签页视图状态（`tagsView` store：已访问页面、缓存页面、iframe 页面）
  - 字典数据缓存（`dict` store）
  - 消息通知（`notice` store：SSE/WebSocket 实时消息）

---

## 三、模块划分

### 3.1 功能模块结构

```
plus-ui/
├── 系统管理模块 (system/)             ── 002~009（001 预留）
│   ├── 用户管理 (user/)               ── 002
│   ├── 角色管理 (role/)               ── 003
│   ├── 部门管理 (dept/)               ── 004
│   ├── 岗位管理 (post/)               ── 005
│   ├── 菜单管理 (menu/)               ── 006
│   ├── 字典管理 (dict/)               ── 007
│   ├── 参数配置 (config/)            ── 008
│   ├── 通知公告 (notice/)            ── 009
│   ├── 客户端管理 (client/)          ── 101
│   ├── 文件管理 (oss/)               ── 103
│   │   └── 文件配置管理 (ossConfig/)
│   └── 社交登录 (social/)            ── 109
├── 系统监控模块 (monitor/)            ── 010~102
│   ├── 操作日志 (operlog/)           ── 010
│   ├── 登录日志 (logininfo/)         ── 011
│   ├── 在线用户 (online/)            ── 012
│   ├── 定时任务 (snailjob/)          ── 111（SnailJob 外部跳转）
│   ├── 缓存监控 (cache/)             ── 014
│   ├── 服务监控 (admin/)             ── 015（SpringBootAdmin iframe 内嵌）
│   └── SnailAI 控制台 (snailai/)     ── 114
├── 系统工具模块 (tool/)               ── 017
│   └── 代码生成 (gen/)               ── 017
├── 工作流模块 (workflow/)             ── 101
│   ├── 流程分类 (category/)
│   ├── 流程定义 (processDefinition/) ── 含流程设计器
│   ├── 流程实例 (processInstance/)
│   ├── 任务管理 (task/)              ── 待办/已办/抄送/我的单据
│   ├── SpEL 表达式 (spel/)
│   └── 请假示例 (leave/)
├── AI 模块 (ai/)                      ── 114 (feature-120)
│   └── AI 聊天 (chat/)
├── 演示案例模块 (demo/)               ── 102
│   ├── 功能演示 (demo/)              ── 含缓存/锁/限流/加密等示例
│   └── 树形演示 (tree/)
└── 通用模块 (公共)
    ├── 登录/注册页 (login.vue / register.vue)
    ├── 首页/工作台 (index.vue)
    ├── 个人中心 (user/profile/)
    ├── 错误页面 (error/401.vue / error/404.vue)
    ├── 重定向 (redirect/)
    └── 社交登录回调 (SocialCallback/)
```

### 3.2 模块统计

| 模块分类 | 子模块数 | 页面路由数 | API 文件数 | 新增于 |
|---------|---------|-----------|-----------|--------|
| 系统管理 | 12 | 16 | 14 | — |
| 系统监控 | 7 | 7 | 4 | SnailAI 为 v6 新增 |
| 系统工具 | 1 | 3 | 1 | — |
| 工作流 | 6 | 10 | 7 | — |
| AI 模块 | 1 | 1 | 2 | v6 新增 |
| 演示案例 | 2 | 2 | 2 | — |
| **总计** | **29** | **39** | **30** | |

---

## 四、数据流向

### 4.1 标准请求-响应流程

```
用户操作（点击/输入）
       │
       ▼
Vue 组件（views/） ──调用──▶ Composables（hooks/）──调用──▶ API 函数（api/）
                                                                  │
                                                                  ▼
                                                         Axios 实例（utils/request.ts）
                                                         ┌──────────────────────────┐
                                                         │ 请求拦截器链：             │
                                                         │ 1. 注入 Content-Language  │
                                                         │ 2. 注入 Authorization     │
                                                         │ 3. GET 参数拼接            │
                                                         │ 4. 重复提交检测            │
                                                         │ 5. 请求体加密（可选）       │
                                                         │    RSA 公钥加密 AES 密钥   │
                                                         │    AES 加密 JSON 请求体    │
                                                         └──────────────────────────┘
                                                                  │
                                                                  ▼
                                                         HTTP 请求 → 后端服务
                                                                  │
                                                                  ▼
                                                         HTTP 响应 ← 后端服务
                                                         ┌──────────────────────────┐
                                                         │ 响应拦截器链：             │
                                                         │ 1. 响应体解密（可选）       │
                                                         │    RSA 私钥解密 AES 密钥   │
                                                         │    AES 解密响应体          │
                                                         │ 2. 业务状态码判断          │
                                                         │    200 → 返回 data         │
                                                         │    401 → 登录过期弹窗      │
                                                         │    500 → 错误提示          │
                                                         │ 3. Blob 文件下载处理       │
                                                         └──────────────────────────┘
                                                                  │
                                                                  ▼
                                                         返回结果（data）
                                                                  │
                                                                  ▼
                                              ┌──────────────────────────────┐
                                              │ Store 更新（Pinia）           │
                                              │ • user store: 权限/角色       │
                                              │ • dict store: 字典缓存        │
                                              │ • notice store: 消息通知      │
                                              └──────────────────────────────┘
                                                                  │
                                                                  ▼
                                              Vue 响应式系统 → 组件重新渲染 → 用户界面更新
```

### 4.2 认证授权流程

```
┌──────────────────────────────────────────────────────────────────┐
│                      用户访问系统                                 │
└──────────────────────────────────────────────────────────────────┘
                               │
                               ▼
              ┌────────────────────────────┐
              │ 是否有 Token？              │
              │ (localStorage: Admin-Token) │
              └────────────────────────────┘
                    │                  │
                   有                  无
                    │                  │
                    ▼                  ▼
          ┌──────────────────┐  ┌──────────────────────┐
          │ 是否访问 /login？  │  │ 是否在白名单？        │
          └──────────────────┘  │ /login, /register,    │
            │            │      │ /social-callback      │
           是           否      └──────────────────────┘
            │            │            │           │
            ▼            ▼           是          否
    ┌──────────────┐ ┌──────────────┐ │           │
    │ 重定向到 /    │ │ 是否已有权限？ │ ▼           ▼
    └──────────────┘ └──────────────┘ ┌──────┐ ┌──────────────┐
                       │         │    │ 放行  │ │ 重定向到     │
                      有        无    └──────┘ │ /login?      │
                       │         │             │ redirect=... │
                       ▼         ▼             └──────────────┘
               ┌──────────┐ ┌──────────────────────┐
               │ 直接放行  │ │ 1. 调用 getInfo()    │
               └──────────┘ │    获取用户信息+角色+权限│
                            │ 2. 调用 generateRoutes()│
                            │    后端返回菜单 JSON   │
                            │ 3. filterAsyncRouter() │
                            │    转换菜单→Vue路由组件 │
                            │    • Layout → 布局组件  │
                            │    • ParentView → 父容器│
                            │    • InnerLink → 内嵌   │
                            │    • 普通 → 动态 import │
                            │ 4. router.addRoute()   │
                            │    逐个注册动态路由      │
                            │ 5. 重定向到目标页面      │
                            └──────────────────────┘
```

### 4.3 动态路由加载流程（详细）

```
后端 GET /getRouters
       │
       ▼ 返回菜单树 JSON
[
  {
    "name": "System",
    "path": "/system",
    "component": "Layout",
    "meta": { "title": "系统管理", "icon": "system" },
    "children": [
      {
        "name": "User",
        "path": "user",
        "component": "system/user/index",
        "meta": { "title": "用户管理" }
      }
    ]
  }
]
       │
       ▼ permissionStore.generateRoutes()
┌─────────────────────────────────────────────┐
│ filterAsyncRouter() 递归转换                  │
│                                              │
│ component === "Layout"   → Layout.vue        │
│ component === "ParentView" → ParentView      │
│ component === "InnerLink"  → InnerLink       │
│ 其他 → loadView(component)                   │
│        从 viewModuleMap 查找                  │
│        即 import.meta.glob('./../../views/**/*.vue')│
│        预建的路由组件映射表                    │
│                                              │
│ 同时处理：                                    │
│ • sidebarRoutes: 侧边栏菜单                   │
│ • rewriteRoutes: 扁平化路由                   │
│ • defaultRoutes: 面包屑用                     │
└─────────────────────────────────────────────┘
       │
       ▼
router.addRoute(route) 逐个注册
       │
       ▼
侧边栏渲染 sidebarRouters → Sidebar/ 组件 → 递归菜单渲染
       │
       ▼
用户点击菜单 → 路由跳转 → 页面渲染
```

### 4.4 实时通信流（消息推送）

```
┌──────────────────────────────────────────────────────────────┐
│                      消息推送架构                              │
│                                                              │
│  后端 PushHelper ────▶ SSE 通道 ────▶ notice store           │
│                     │                  │                     │
│                     │                  ├─ 未读数 (unreadCount)│
│                     │                  ├─ 消息列表 (notices)  │
│                     │                  ├─ 消息去重 (messageId)│
│                     │                  └─ 排序 (timestamp)    │
│                     │                  │                     │
│                     │                  ▼                     │
│                     │            Navbar 铃铛图标              │
│                     │            • 未读数量角标               │
│                     │            • 消息列表弹窗               │
│                     │                                       │
│                     └─── WebSocket 通道（备选）               │
│                                                              │
│  传输方式由环境变量控制：                                      │
│  VITE_APP_MESSAGE_TRANSPORT = 'sse' | 'websocket'           │
│  开关控制：                                                   │
│  VITE_APP_MESSAGE_ENABLED = true                             │
└──────────────────────────────────────────────────────────────┘
```

---

## 五、组件通信方式

### 5.1 组件通信模式

| 通信方式 | 使用场景 | 说明 |
|----------|---------|------|
| Props / Emits | 父子组件通信 | 单向数据流，`defineProps` + `defineEmits` |
| Provide / Inject | 跨层级通信 | 祖先向后代注入数据（如布局配置） |
| Pinia Store | 全局状态共享 | 任意组件访问全局状态 |
| `v-model` | 双向绑定 | 表单组件常用（`modelValue` + `update:modelValue`） |
| Router Params/Query | 页面间传参 | 路由参数传递 |

### 5.2 典型通信场景

**父子组件通信（Props/Emits）：**
```typescript
// 子组件（如 RightToolbar）
const props = defineProps<{ showSearch: boolean }>();
const emit = defineEmits<{ 'update:showSearch': [value: boolean] }>();

// 父组件
<RightToolbar :showSearch="true" @update:showSearch="handleSearch" />
```

**Pinia Store 通信：**
```typescript
// Store 定义（src/store/modules/user.ts）
export const useUserStore = defineStore('user', () => {
  const permissions = ref<string[]>([]);
  const roles = ref<string[]>([]);
  // ...
  return { permissions, roles, /* ... */ };
});

// 组件使用
const userStore = useUserStore();
console.log(userStore.permissions);
```

---

## 六、API 层架构

### 6.1 Axios 实例配置

系统使用单一 Axios 实例（`src/utils/request.ts`），全局配置：

| 配置项 | 值 | 说明 |
|--------|-----|------|
| `baseURL` | 环境变量 `VITE_APP_BASE_API` | 开发环境 `/dev-api`，生产环境由 Nginx 代理 |
| `timeout` | 50000ms | 请求超时时间 |
| `Content-Type` | `application/json;charset=utf-8` | 默认请求头 |
| `clientid` | 环境变量 `VITE_APP_CLIENT_ID` | 客户端标识 |

### 6.2 请求拦截器链

请求拦截器按顺序执行以下逻辑：

1. **语言注入：** `Content-Language` 请求头携带当前语言（zh_CN / en_US）
2. **Token 注入：** `Authorization: Bearer <token>`（除非 `isToken: false`）
3. **GET 参数拼接：** 将 `params` 拼接到 URL query string
4. **重复提交防护：** 500ms 内相同 URL + 相同数据的 POST/PUT 请求只发送一次
5. **请求加密（可选）：**
   - 生成随机 16 字节 AES 密钥
   - RSA 公钥加密 AES 密钥 → 放入 `encrypt-key` 请求头
   - AES 加密 JSON 请求体 → 替换 `config.data`
6. **FormData 处理：** 自动删除 `Content-Type`，让浏览器自动设置 `multipart/form-data`

### 6.3 响应拦截器链

响应拦截器按顺序执行以下逻辑：

1. **响应解密（可选）：**
   - 读取 `encrypt-key` 响应头（RSA 加密的 AES 密钥）
   - RSA 私钥解密 → AES 密钥
   - AES 解密响应体 → JSON.parse
2. **业务状态码处理：**

| 状态码 | 处理方式 |
|--------|----------|
| 200 (SUCCESS) | 返回 `res.data`（业务数据） |
| 401 | 弹出登录过期确认框，确认后跳转登录页 |
| 500 (SERVER_ERROR) | `ElMessage.error` 提示错误信息 |
| 601 (WARN) | `ElMessage.warning` 警告提示 |
| 其他 | `ElNotification.error` 错误通知 |

3. **Blob 文件处理：** 二进制响应直接返回，不作 JSON 解析
4. **HTTP 错误：** 网络错误/超时/状态码异常，统一中文错误提示

### 6.4 接口加密机制

```
┌─────────────────────────────────────────────────────────────┐
│                  接口加密/解密流程（可选）                      │
│                                                             │
│  开启条件: VITE_APP_ENCRYPT = true                          │
│  + 接口标记: headers: { isEncrypt: 'true' }                  │
│                                                             │
│  ┌─────────── 请求加密 ───────────┐                          │
│  │                                │                         │
│  │  1. 生成随机 AES 密钥 (16字节)  │                          │
│  │  2. RSA 公钥加密 AES 密钥       │                          │
│  │  3. AES 加密请求体 JSON         │                          │
│  │  4. 加密后的 AES 密钥放入        │                          │
│  │     encrypt-key 请求头          │                          │
│  └────────────────────────────────┘                          │
│                                                             │
│  ┌─────────── 响应解密 ───────────┐                          │
│  │                                │                         │
│  │  1. 读取 encrypt-key 响应头     │                          │
│  │  2. RSA 私钥解密 → AES 密钥     │                          │
│  │  3. AES 解密响应体              │                          │
│  │  4. JSON.parse → 业务数据       │                          │
│  └────────────────────────────────┘                          │
│                                                             │
│  密钥配置（.env.*）：                                        │
│  VITE_APP_RSA_PUBLIC_KEY  — 前端公钥（加密用）               │
│  VITE_APP_RSA_PRIVATE_KEY — 前端私钥（解密用）               │
│  后端持有对应的解密私钥和加密公钥                              │
└─────────────────────────────────────────────────────────────┘
```

### 6.5 API 接口组织

```
src/api/
├── login.ts                    # 登录/注册/登出/获取用户信息
├── menu.ts                     # 菜单/路由接口（getRouters）
├── types.ts                    # 通用 API 类型定义
├── system/                     # 系统管理接口
│   ├── user/                   # 用户 CRUD + 角色分配 + 导入导出
│   ├── role/                   # 角色 CRUD + 权限分配
│   ├── dept/                   # 部门树形 CRUD
│   ├── post/                   # 岗位 CRUD
│   ├── menu/                   # 菜单树形 CRUD
│   ├── dict/                   # 字典类型 + 字典数据
│   ├── config/                 # 参数配置
│   ├── notice/                 # 通知公告
│   ├── client/                 # 客户端管理
│   ├── oss/                    # 文件管理
│   ├── ossConfig/              # 文件配置管理
│   ├── social/                 # 社交登录
│   └── message/                # 统一消息推送（v6 新增）
├── monitor/                    # 系统监控接口
│   ├── operlog/                # 操作日志
│   ├── loginInfo/              # 登录日志
│   ├── online/                 # 在线用户
│   └── cache/                  # 缓存监控
├── tool/
│   └── gen/                    # 代码生成
├── workflow/                   # 工作流接口
│   ├── category/               # 流程分类
│   ├── definition/             # 流程定义
│   ├── instance/               # 流程实例
│   ├── task/                   # 任务管理
│   ├── leave/                  # 请假示例
│   ├── spel/                   # SpEL 表达式
│   └── workflowCommon/         # 工作流通用
├── ai/                         # AI 模块接口（v6 新增）
│   └── agent/                  # AI Agent 相关
└── demo/                       # 演示案例接口
    ├── demo/                   # 功能演示
    └── tree/                   # 树形演示
```

---

## 七、路由架构

### 7.1 路由分层设计

```
路由体系
├── constantRoutes（常量路由，始终注册）
│   ├── /redirect/*         — 重定向页面（hidden）
│   ├── /social-callback    — 社交登录回调（hidden）
│   ├── /login              — 登录页（hidden，白名单）
│   ├── /register           — 注册页（hidden，白名单）
│   ├── /:pathMatch(.*)*    — 404 页面（hidden）
│   ├── /401                — 401 无权限页（hidden）
│   ├── /                   — 首页/工作台（Layout > /index）
│   └── /user/profile       — 个人中心（Layout > /user/profile, hidden）
│
└── dynamicRoutes（动态路由，登录后按权限注册）
    └── 来自后端 /getRouters API 返回的菜单 JSON
        经 filterAsyncRouter() 转换后逐个 addRoute()
```

### 7.2 路由 Meta 配置项

| 配置项 | 类型 | 说明 |
|--------|------|------|
| `hidden: true` | boolean | 不在侧边栏显示（登录页、编辑页等） |
| `alwaysShow: true` | boolean | 始终显示根路由（即使只有一个子路由） |
| `redirect: 'noRedirect'` | string | 面包屑中不可点击 |
| `name` | string | 路由名称，`<keep-alive>` 缓存依赖 |
| `meta.title` | string | 侧边栏/面包屑标题 |
| `meta.icon` | string | 侧边栏图标（对应 `src/assets/icons/svg/`） |
| `meta.noCache` | boolean | 不缓存（默认缓存） |
| `meta.affix` | boolean | 固定标签页（如首页，不可关闭） |
| `meta.activeMenu` | string | 高亮指定侧边栏菜单 |
| `meta.breadcrumb` | boolean | 是否在面包屑中显示 |
| `roles` | string[] | 角色权限（动态路由过滤用） |
| `permissions` | string[] | 菜单权限标识（动态路由过滤用） |

### 7.3 动态路由生成逻辑

`permissionStore.generateRoutes()` 的核心流程：

1. 调用 `getRouters()` 从后端获取菜单树 JSON
2. 对原始数据做 `structuredClone`，分别处理：
   - **sidebarRoutes：** 侧边栏菜单数据（保留层级结构）
   - **rewriteRoutes：** 扁平化路由（`ParentView` 的 children 提升到父级路径）
   - **defaultRoutes：** 面包屑路由数据
3. `filterAsyncRouter()` 递归转换：
   - `component === "Layout"` → 加载 `Layout.vue`
   - `component === "ParentView"` → 加载 `ParentView`
   - `component === "InnerLink"` → 加载 `InnerLink`
   - 其他 → `loadView()` 从预建的 `viewModuleMap`（`import.meta.glob` 扫描所有 `.vue` 文件）中懒加载
4. 动态路由 `dynamicRoutes` 按 `roles` / `permissions` 过滤
5. `router.addRoute()` 逐个注册到 Vue Router
6. 路由 name 重复检查（`duplicateRouteChecker`），发现重复弹出错误通知

### 7.4 路由权限守卫

`src/permission.ts` 中的 `router.beforeEach` 流程：

```
router.beforeEach(to, from)
│
├─ NProgress.start()
│
├─ 有 Token？
│  ├─ 访问 /login？ → 重定向到 /
│  ├─ 在白名单？ → 放行
│  └─ 无用户角色？
│     ├─ 显示重登录标志
│     ├─ 调用 useUserStore().getInfo()
│     │  └─ 失败 → logout() → 重定向到 /
│     ├─ 调用 permissionStore.generateRoutes()
│     │  └─ 生成动态路由 → router.addRoute()
│     └─ hack: 重定向到目标页面（确保 addRoute 完成）
│
└─ 无 Token
   ├─ 在白名单？ → 放行
   └─ 其他 → 重定向到 /login?redirect=<original_path>

router.afterEach
└─ NProgress.done()
```

---

## 八、状态管理架构

### 8.1 Store 模块总览

```
Pinia (createPinia)
│
├── useUserStore (user.ts)
│   ├── token: string              — JWT Token
│   ├── name: string               — 用户名
│   ├── nickname: string           — 昵称
│   ├── userId: string|number      — 用户 ID
│   ├── avatar: string             — 头像 URL
│   ├── roles: string[]            — 角色编码集合（路由权限判断）
│   ├── permissions: string[]      — 权限编码集合（按钮权限判断）
│   ├── login(LoginData)           — 登录 → 存储 Token
│   ├── getInfo()                  — 获取用户信息+角色+权限
│   ├── logout()                   — 登出 → 清除状态
│   └── setAvatar(url)             — 更新头像
│
├── usePermissionStore (permission.ts)
│   ├── routes: RouteRecordRaw[]   — 完整路由表（常量+动态）
│   ├── addRoutes: RouteRecordRaw[]— 新增路由
│   ├── defaultRoutes: RouteRecordRaw[] — 默认路由
│   ├── topbarRouters: RouteRecordRaw[] — 顶部导航路由
│   ├── sidebarRouters: RouteRecordRaw[] — 侧边栏菜单路由
│   ├── generateRoutes()           — 核心：从后端生成动态路由
│   └── filterAsyncRouter()        — 菜单 JSON → Vue 路由组件
│
├── useAppStore (app.ts)
│   ├── sidebar: { opened, withoutAnimation, hide } — 侧边栏状态
│   ├── device: string             — 设备类型（desktop/mobile）
│   ├── size: string               — Element 布局大小
│   ├── language: string           — 语言（zh_CN/en_US）
│   ├── locale: computed           — Element Plus 语言包
│   ├── toggleSideBar()            — 折叠/展开侧边栏
│   ├── toggleDevice()             — 切换设备类型
│   ├── setSize()                  — 设置布局大小
│   └── changeLanguage()           — 切换语言
│
├── useSettingsStore (settings.ts)
│   ├── title: string              — 网页标题
│   ├── theme: string              — 主题色（#409EFF）
│   ├── sideTheme: string          — 侧边栏主题（dark/light）
│   ├── tagsView: boolean          — 是否显示标签页
│   ├── fixedHeader: boolean       — 是否固定头部
│   ├── sidebarLogo: boolean       — 是否显示 Logo
│   ├── navType: NavTypeEnum       — 导航类型（LEFT/TOP/MIX）
│   ├── dark: boolean              — 暗黑模式
│   ├── animationEnable: boolean   — 页面切换动画
│   ├── fullHeightTable: boolean   — 表格全高滚动
│   └── setTitle(title)            — 设置标题 + 动态标题
│
├── useTagsViewStore (tagsView.ts)
│   ├── visitedViews: TagView[]    — 已访问页面标签
│   ├── cachedViews: string[]      — 缓存的页面组件名（<keep-alive>）
│   ├── iframeViews: TagView[]     — iframe 页面标签
│   ├── addView(view)              — 添加标签页
│   ├── delView(view)              — 删除标签页
│   ├── delAllViews()              — 关闭所有标签页
│   ├── delOthersViews(view)       — 关闭其他标签页
│   ├── delRightTags(view)         — 关闭右侧标签页
│   ├── delLeftTags(view)          — 关闭左侧标签页
│   └── loadPersistedViews()       — 恢复持久化标签页
│
├── useDictStore (dict.ts)
│   ├── dict: Record<string, DictData[]> — 字典数据缓存
│   ├── getDict(type)              — 获取字典数据（带缓存）
│   ├── setDict(type, data)        — 设置字典数据
│   └── clearDict()                — 清空字典缓存
│
└── useNoticeStore (notice.ts)      — v6 新增：统一消息推送
    ├── notices: NoticeItem[]      — 消息列表
    ├── unreadCount: computed      — 未读消息数
    ├── setNotices(notices)        — 设置消息列表
    ├── addNotice(notice)          — 添加消息（自动去重）
    ├── markRead(messageId)        — 标记单条已读
    ├── markReadBatch(ids)         — 批量标记已读
    ├── readAll()                  — 全部已读
    └── clearNotice()              — 清空消息
```

### 8.2 Store 间依赖关系

```
useUserStore (基础)
    │
    ├──▶ usePermissionStore (依赖 user.roles + user.permissions)
    │        │
    │        └──▶ router.addRoute() (动态路由注册)
    │
    ├──▶ useAppStore (独立，无直接依赖)
    │
    ├──▶ useSettingsStore (依赖 user 登录状态，间接)
    │        │
    │        └──▶ useTagsViewStore (依赖 settings.tagsViewPersist)
    │
    ├──▶ useDictStore (独立，API 调用获取)
    │
    └──▶ useNoticeStore (独立，SSE/WebSocket 事件驱动)
```

### 8.3 持久化策略

| Store 模块 | 持久化方式 | Key | 说明 |
|-----------|-----------|-----|------|
| Token | `useStorage('Admin-Token')` | `Admin-Token` | JWT Token，持久化 |
| 侧边栏状态 | `useStorage('sidebarStatus')` | `sidebarStatus` | '1'=展开，'0'=折叠 |
| 布局大小 | `useStorage('size')` | `size` | `large`/`default`/`small` |
| 语言 | `useStorage('language')` | `language` | `zh_CN`/`en_US` |
| 系统设置 | `useStorage('layout-setting')` | `layout-setting` | 主题/布局/标签页等 |
| 标签页 | `localStorage` | `tags-view-visited` | 可选持久化（settings.tagsViewPersist） |
| 字典缓存 | Pinia 内存 | — | 页面刷新后重新获取 |

---

## 九、安全架构

### 9.1 前端安全措施

| 安全措施 | 说明 | 实现方式 |
|----------|------|---------|
| XSS 防护 | 防止跨站脚本攻击 | Vue 模板自动转义 `{{ }}` |
| Token 认证 | 无状态 JWT 认证 | `Authorization: Bearer <token>` 请求头 |
| 接口加密 | 敏感数据加密传输 | RSA + AES 混合加密（可选） |
| 密码加密 | 登录密码加密 | RSA 公钥加密（前端 `jsencrypt`） |
| 权限控制 | 按钮级别权限 | `v-hasPermi` / `v-hasRole` 指令 |
| 路由守卫 | 页面级权限控制 | `permission.ts` beforeEach 守卫 |
| 重复提交防护 | 防止表单重复提交 | Session 级别请求去重（500ms） |
| 登录过期处理 | 自动检测 401 | 响应拦截器 + 确认弹窗 |
| 客户端标识 | 请求来源校验 | `clientid` 请求头 |

### 9.2 权限指令

```typescript
// v-hasPermi — 按钮权限控制
// 使用示例:
<el-button v-hasPermi="['system:user:add']">新增</el-button>
<el-button v-hasPermi="['system:user:edit', 'system:user:remove']">批量操作</el-button>

// v-hasRole — 角色权限控制
// 使用示例:
<el-button v-hasRole="['admin']">管理员操作</el-button>
```

权限指令工作原理：检查 `useUserStore().permissions` / `useUserStore().roles` 数组是否包含指定权限标识，不包含则从 DOM 中移除元素。

### 9.3 密码加密示例

```typescript
// src/utils/jsencrypt.ts
import JSEncrypt from 'jsencrypt';

// 使用 RSA 公钥加密密码后发送登录请求
const encryptor = new JSEncrypt();
encryptor.setPublicKey(publicKey);
const encryptedPassword = encryptor.encrypt(password);
```

---

## 十、国际化架构

### 10.1 vue-i18n 配置

```
国际化架构
├── src/lang/index.ts           # i18n 初始化
│   ├── createI18n({ legacy: false, globalInjection: true })
│   ├── locale: getLanguage()    # 从 localStorage 读取
│   └── messages: { zh_CN, en_US }
│
├── src/lang/zh_CN.ts            # 中文语言包（完整）
│   ├── 菜单翻译
│   ├── 按钮翻译
│   ├── 表单标签
│   └── 提示信息
│
├── src/lang/en_US.ts            # 英文语言包
│
└── 语言切换流程
    ├── LangSelect 组件 → appStore.changeLanguage()
    ├── localStorage 更新 → i18n.locale 更新
    ├── Element Plus locale 联动更新（appStore.locale）
    └── Axios 请求头 Content-Language 更新
```

### 10.2 语言切换机制

1. 用户点击 `LangSelect` 组件切换语言
2. `appStore.changeLanguage(val)` 更新 `language` 状态
3. `language` 由 `useStorage` 持久化到 `localStorage`
4. `appStore.locale`（computed）联动更新 Element Plus 语言包
5. 所有 Axios 请求自动携带 `Content-Language` 请求头
6. 后端根据请求头返回对应语言的错误信息

---

## 十一、消息推送架构（v6 新增）

### 11.1 统一消息推送

v6 新增统一消息推送模块，通过 `notice` store 统一管理实时消息：

```
┌─────────────────────────────────────────────────────────────┐
│                  消息推送架构                                 │
│                                                             │
│  环境变量配置：                                               │
│  VITE_APP_MESSAGE_ENABLED = true           # 总开关          │
│  VITE_APP_MESSAGE_TRANSPORT = 'sse'        # 传输方式         │
│  VITE_APP_MESSAGE_PATH = '/resource/message' # 推送路径       │
│                                                             │
│  ┌─────────────────────────────────────┐                    │
│  │           SSE 通道（默认）            │                    │
│  │  • EventSource 连接                 │                    │
│  │  • Token 鉴权                       │                    │
│  │  • 自动重连                         │                    │
│  │  • 消息类型分类                      │                    │
│  └─────────────────────────────────────┘                    │
│                                                             │
│  ┌─────────────────────────────────────┐                    │
│  │        WebSocket 通道（备选）         │                    │
│  │  • ws:// 协议                       │                    │
│  │  • Token 鉴权                       │                    │
│  │  • 心跳保活                         │                    │
│  └─────────────────────────────────────┘                    │
│                                                             │
│  ┌─────────────────────────────────────┐                    │
│  │           notice Store              │                    │
│  │  • addNotice() — 消息入队（去重）     │                    │
│  │  • unreadCount — 未读消息数          │                    │
│  │  • markRead() / readAll()           │                    │
│  │  • 按时间戳排序                      │                    │
│  └─────────────────────────────────────┘                    │
│                                                             │
│  ┌─────────────────────────────────────┐                    │
│  │           UI 展示                    │                    │
│  │  • Navbar 铃铛图标 + 未读数角标       │                    │
│  │  • 消息列表弹窗（popover）            │                    │
│  │  • 系统消息 / 工作流通知 / AI 消息    │                    │
│  └─────────────────────────────────────┘                    │
└─────────────────────────────────────────────────────────────┘
```

### 11.2 NoticeItem 消息结构

```typescript
interface NoticeItem {
  messageId?: string | number;   // 消息 ID（去重用）
  title?: string;               // 消息标题
  category?: string;            // 消息分类
  type?: string;                // 消息类型
  source?: string;              // 消息来源
  read: boolean;                // 已读状态
  message: string;              // 消息内容
  content?: string;             // 完整内容
  data?: Record<string, any>;  // 附加数据
  path?: string;                // 跳转路径
  timestamp?: number;           // 时间戳
  time: string;                 // 格式化时间
}
```

---

## 十二、构建与部署架构

### 12.1 构建流程

```
┌─────────────────────────────────────────────────────────────┐
│                      构建流程                                │
│                                                             │
│  pnpm dev          — 开发模式（Vite Dev Server）              │
│  pnpm build:prod   — 生产构建（Vite Build）                  │
│                                                             │
│  ┌───────────────────────────────────────┐                  │
│  │            Vite 8.1 + Rolldown        │                  │
│  │                                       │                  │
│  │  插件链：                              │                  │
│  │  • @vitejs/plugin-vue (Vue SFC 编译)   │                  │
│  │  • unplugin-auto-import (自动导入)     │                  │
│  │  • unplugin-vue-components (按需导入)  │                  │
│  │  • unplugin-vue-setup-extend-plus     │                  │
│  │    (script setup name 支持)           │                  │
│  │  • vite-plugin-svg-icons-ng           │                  │
│  │    (SVG 雪碧图生成)                    │                  │
│  │  • vite-plugin-compression (Gzip)     │                  │
│  │  • UnoCSS (原子化 CSS 按需生成)        │                  │
│  │                                       │                  │
│  │  产物：                               │                  │
│  │  dist/                                │                  │
│  │  ├── assets/    (JS/CSS/图片)         │                  │
│  │  ├── index.html                       │                  │
│  │  └── ...                              │                  │
│  └───────────────────────────────────────┘                  │
└─────────────────────────────────────────────────────────────┘
```

### 12.2 部署架构

```
┌─────────────────────────────────────────────────────────────┐
│                      部署拓扑                                │
│                                                             │
│                        Internet                             │
│                           │                                 │
│                           ▼                                 │
│                   ┌───────────────┐                         │
│                   │  Nginx :80    │   静态资源 + 反向代理    │
│                   └───────┬───────┘                         │
│                           │                                 │
│     ┌─────────────────────┼─────────────────────┐           │
│     ▼                     ▼                     ▼           │
│ ┌──────────┐    ┌──────────────────┐    ┌──────────────┐   │
│ │ 静态资源  │    │ API 代理 /dev-api │    │ /resource/   │   │
│ │ dist/    │    │ → ruoyi-admin:8080│    │ message SSE  │   │
│ └──────────┘    └──────────────────┘    └──────────────┘   │
│                                                             │
│ 环境变量（构建时注入）：                                       │
│  .env.development  — 开发环境                               │
│  .env.production   — 生产环境                               │
│                                                             │
│  关键变量：                                                  │
│  VITE_APP_BASE_API     — API 基础路径                       │
│  VITE_APP_CONTEXT_PATH — 应用上下文路径                      │
│  VITE_APP_ENCRYPT      — 加密开关                           │
│  VITE_APP_CLIENT_ID    — 客户端 ID                          │
│  VITE_APP_MONITOR_ADMIN  — SBA 监控地址                     │
│  VITE_APP_SNAILJOB_ADMIN — SnailJob 地址                    │
│  VITE_APP_SNAILAI_ADMIN  — SnailAI 地址                     │
└─────────────────────────────────────────────────────────────┘
```

### 12.3 开发环境代理

开发模式下，Vite Dev Server 配置了代理（`vite.config.ts`）：

| 代理路径 | 目标 | 说明 |
|----------|------|------|
| `/dev-api` | `http://localhost:8080` | 后端 REST API |
| `/resource/message` | `http://localhost:8080` | SSE 消息推送 |
| `/snail-job` | `http://localhost:8800` | SnailJob 控制台 |
| `/snail-ai` | `http://localhost:8900` | SnailAI 控制台 |

### 12.4 应用入口初始化流程

`src/main.ts` 中的初始化顺序：

```
1. VxeUI.setConfig({ zIndex: 999999 })       — 表格 UI 配置
2. ElDialog.props.closeOnClickModal = false   — 禁止点击遮罩关闭弹窗
3. createApp(App)                             — 创建 Vue 应用
4. app.use(HighLight)                         — 代码高亮插件
5. app.use(ElementIcons)                      — Element Plus 图标
6. app.use(store)                             — Pinia 状态管理
7. app.use(router)                            — Vue Router（含 permission.ts 守卫）
8. app.use(i18n)                              — 国际化
9. app.use(VxeUIPlugin)                       — VXE 增强 UI
10. app.use(VxeTablePlugin)                    — VXE 增强表格
11. app.use(plugins)                           — 自定义插件（auth/cache/download/modal/tab）
12. directive(app)                             — 注册全局指令（权限/防抖/拖拽）
13. app.mount('#app')                          — 挂载到 DOM
```

---

## 十三、关键架构决策

### 13.1 Composition API + `<script setup>` 全面使用

v6 全面采用 Vue 3 Composition API 和 `<script setup>` 语法，所有组件和 Store 均使用 `ref`/`reactive`/`computed` 等响应式 API，配合 TypeScript 实现完整类型推导。

### 13.2 UnoCSS 替代 Tailwind CSS

v6 使用 UnoCSS（Wind3 preset）替代 Tailwind CSS，好处：
- 按需生成，零运行时
- Preset Wind3 兼容 Tailwind 工具类
- Preset Attributify 支持属性化模式
- 构建速度更快

### 13.3 oxlint + oxfmt 替代 ESLint + Prettier

v6 使用 Rust 实现的代码检查工具替代传统 JavaScript 工具链，检查速度提升 50-100x。

### 13.4 动态路由基于后端菜单

前端不预定义所有业务路由，而是从后端 `/getRouters` 接口获取用户有权限的菜单 JSON，动态转换为 Vue Router 路由表。这样路由权限完全由后端控制，前端不需要维护两份权限配置。

### 13.5 接口加密采用动态密钥

每次加密请求生成新的随机 AES 密钥，用 RSA 公钥加密后传输。即使同一接口的多次请求，加密后的密文也完全不同，提高安全性。

### 13.6 统一消息推送通知

v6 新增 `notice` store，统一管理 SSE（默认）和 WebSocket 两种通道的实时消息。消息去重、排序、已读管理全部在前端 Store 层完成。

### 13.7 `<keep-alive>` 智能缓存

基于路由 `name` 和 `meta.noCache` 实现页面缓存。`tagsView` store 管理 `cachedViews` 列表，关闭标签页时自动从缓存中移除。

### 13.8 pnpm 包管理

v6 从 npm 切换到 pnpm，利用硬链接和符号链接减少磁盘占用，加快安装速度。`pnpm-workspace.yaml` 定义工作空间。

---

## 十四、性能优化策略

### 14.1 构建时优化

| 策略 | 实现方式 | 说明 |
|------|----------|------|
| 路由懒加载 | `() => import('@/views/...')` | 按需加载页面组件 |
| 组件按需引入 | `unplugin-vue-components` | Element Plus 按需导入 |
| API 自动导入 | `unplugin-auto-import` | Vue/Element Plus API 自动导入 |
| Tree Shaking | Rollup/Rolldown 原生支持 | 移除未使用代码 |
| 代码分割 | Vite 自动 Code Splitting | 按路由分割 chunk |
| Gzip 压缩 | `vite-plugin-compression` | 静态资源压缩 |
| CSS 按需生成 | UnoCSS | 只生成使用的原子类 |

### 14.2 运行时优化

| 策略 | 实现方式 | 说明 |
|------|----------|------|
| 虚拟滚动 | `vxe-table` | 大数据列表高性能渲染 |
| 页面缓存 | `<keep-alive>` + `cachedViews` | 避免重复渲染 |
| 字典缓存 | `dict` store | 字典数据内存缓存，减少请求 |
| 重复提交防护 | Session 请求去重 | 500ms 内相同请求拦截 |
| 图片压缩 | `image-conversion` | 上传前压缩 |
| 防抖节流 | `directive/common/` 自定义指令 | 搜索输入、滚动事件优化 |
| SVG 雪碧图 | `vite-plugin-svg-icons-ng` | 图标合并为雪碧图，减少请求 |

---

## 十五、v6 新增功能架构影响

### 15.1 AI 模块

- 新增 `src/views/ai/chat/` AI 聊天页面
- 新增 `src/api/ai/agent/` AI Agent 接口
- 新增 `src/views/monitor/snailai/` SnailAI 控制台（iframe 内嵌或独立页面）

### 15.2 统一消息推送

- 新增 `src/store/modules/notice.ts` 消息通知 Store
- 新增 `src/api/system/message/` 消息推送 API
- SSE/WebSocket 双通道支持，环境变量切换
- Navbar 集成消息铃铛 + 未读数角标

### 15.3 SnailJob / SnailAI 外部系统集成

- SnailJob（`:8800/snail-job`）— 定时任务调度中心，通过 iframe 内嵌或独立跳转
- SnailAI（`:8900/snail-ai`）— AI 服务管理控制台
- 地址由环境变量配置，支持不同环境不同地址

### 15.4 移除多租户

v6 移除了 v5 的多租户功能（`ruoyi-common-tenant`），前端不再有租户切换组件和租户相关的路由/A PI。

---

**文档版本：** 1.0
**维护者：** RuoYi-Vue-Plus 开发团队
**最后更新：** 2026-08-10
