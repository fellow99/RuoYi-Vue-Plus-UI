# 整体技术方案 (overall-plan.md)

**项目名称：** RuoYi-Vue-Plus-UI (plus-ui)
**版本：** 6.0.0
**最后更新：** 2026-08-10
**配套后端：** RuoYi-Vue-Plus v6.0.0

---

## 一、技术上下文

### 1.1 运行时环境

| 项目 | 说明 |
|------|------|
| **运行平台** | 浏览器端（SPA 单页应用） |
| **Node.js** | >= 20.19.0（开发与构建环境） |
| **包管理器** | pnpm >= 10.0.0（由 `package.json` `engines` 字段约束） |
| **构建工具** | Vite 8.1.5，底层打包器为 Rolldown |
| **浏览器兼容** | Chrome >= 87，Edge >= 88，Safari >= 14，Firefox >= 78 |

### 1.2 关键依赖

| 分类 | 依赖 | 版本 | 作用 |
|------|------|------|------|
| 框架 | Vue | 3.5.40 | 前端核心框架（Composition API + `<script setup>`） |
| 语言 | TypeScript | ^6.0.3 | 类型系统（`strict: true`，但 `noImplicitAny`/`strictNullChecks` 放宽为 `false`） |
| UI 库 | Element Plus | 2.14.3 | 企业级 Vue 3 组件库 |
| 构建 | Vite | ^8.1.5 | 开发服务器 + 生产构建（Rolldown 打包） |
| 状态管理 | Pinia | 4.0.2 | Vue 3 官方状态管理，7 个 Store 模块 |
| 路由 | Vue Router | 5.2.0 | 动态路由 + 权限路由 + 路由守卫 |
| HTTP | Axios | 1.18.1 | HTTP 客户端，含请求/响应拦截器链 |
| 加密 | crypto-js | 4.2.0 | 前端 AES 加解密（ECB 模式，Pkcs7 填充） |
| 加密 | jsencrypt | 3.5.4 | RSA 公钥加密 / 私钥解密 |
| 工具 | @vueuse/core | 14.3.0 | 组合式工具函数（`useStorage` 等） |
| 工具 | await-to-js | 3.0.0 | async/await 错误捕获封装 |
| 样式 | UnoCSS | 66.7.5 | 原子化 CSS 引擎（Wind3 预设 + Attributify 预设） |
| 样式 | Sass | 1.102.0 | CSS 预处理器 |
| 国际化 | vue-i18n | 11.4.8 | 国际化框架（Composition API 模式，legacy: false） |
| 图表 | ECharts | 6.1.0 | 数据可视化图表库 |
| 表格 | vxe-table | 4.20.8 | 增强表格（虚拟滚动、可编辑、树形） |
| 富文本 | @wangeditor-next/editor | 5.7.16 | 富文本编辑器 |
| 图标 | @element-plus/icons-vue | 2.3.2 | Element Plus 图标集 |
| 图标 | @iconify/vue | ^5.0.1 | 统一图标框架 |
| 代码高亮 | highlight.js | 11.11.1 | 代码语法高亮 |
| 进度条 | nprogress | 0.2.0 | 页面加载进度条 |
| 图片 | vue-cropper | 1.1.4 | 图片裁剪 |
| 图片 | image-conversion | 2.1.1 | 上传前图片压缩 |
| 动画 | Animate.css | 4.1.1 | 预置 CSS 动画 |

### 1.3 开发工具依赖

| 工具 | 版本 | 作用 |
|------|------|------|
| oxlint | ^1.75.0 | 代码检查（Rust 实现，替代 ESLint，速度提升 50-100x） |
| oxfmt | ^0.60.0 | 代码格式化（Rust 实现，替代 Prettier） |
| vue-tsc | ^3.3.8 | Vue 组件 TypeScript 类型检查 |
| Vitest | 4.1.10 | 单元测试框架 |
| Sass | 1.102.0 | SCSS 预处理器 |
| Autoprefixer | 10.5.4 | CSS 自动前缀 |

### 1.4 构建插件

| 插件 | 版本 | 作用 |
|------|------|------|
| @vitejs/plugin-vue | ^6.0.8 | Vue SFC 编译 |
| @vue/compiler-sfc | 3.5.40 | SFC 编译器（与 Vue 版本锁定） |
| unplugin-auto-import | 21.0.0 | API 自动导入（Vue、Element Plus、@vueuse/core 等） |
| unplugin-vue-components | 32.1.0 | Element Plus 组件按需导入 |
| unplugin-vue-setup-extend-plus | 1.0.1 | `<script setup>` 组件 name 属性支持 |
| vite-plugin-svg-icons-ng | ^1.9.2 | SVG 图标自动生成雪碧图 |
| @unocss/preset-wind3 | 66.7.5 | Tailwind CSS 兼容原子化工具类 |
| @unocss/preset-attributify | 66.7.5 | 属性化模式 |

---

## 二、宪法合规检查

> 注：前端项目尚未生成独立的 `constitution.md`。以下检查基于项目实际代码中体现的隐含原则与后端 `RuoYi-Vue-Plus` 宪法精神的对应关系。

| 原则 | 状态 | 说明 |
|------|------|------|
| 前后端分离 | ✅ | 独立前端项目（`plus-ui`），通过 Axios + REST API 与后端通信。`vite.config.ts` 开发代理到 `localhost:8080`，生产环境通过 Nginx 统一代理。 |
| 类型安全 | ⚠️ | TypeScript `strict: true`，但 `noImplicitAny` 和 `strictNullChecks` 显式设为 `false`（`tsconfig.json`）。存在 `any` 类型用于 axios 兼容、遗留代码等场景。 |
| 组件化设计 | ✅ | 23 个公共组件（`components/`），Element Plus 按需导入，VXE 表格组件封装。遵循 Vue 3 Composition API + `<script setup>` 统一风格。 |
| 权限驱动 | ✅ | `v-hasPermi` 指令控制按钮级权限，`v-hasRoles` 控制角色级权限。路由守卫（`permission.ts`）根据用户角色动态生成可访问路由。菜单由后端接口返回的权限数据驱动生成。 |
| 安全优先 | ✅ | API 传输加密（RSA + AES）、Token 存储于 localStorage（通过 `useStorage`）、请求防重提交、XSS 防护（Vue 自动转义）。加密开关由 `VITE_APP_ENCRYPT` 环境变量控制。 |
| 国际化 | ✅ | 基于 `vue-i18n` 11.x Composition API 模式（`legacy: false`），支持中文/英文。语言偏好通过 `useStorage` 持久化到 localStorage。请求头携带 `Content-Language`。 |
| 代码规范 | ✅ | `oxlint` + `oxfmt` 统一代码风格，编辑器配置 `.editorconfig`。Rust 工具链替代 JavaScript 工具链，构建速度显著提升。 |
| 依赖管理 | ✅ | 全部依赖锁定精确版本（`package.json` 使用精确版本号，无 `^`/`~` 范围），通过 `pnpm-lock.yaml` 锁定依赖树。 |
| 模块化 | ✅ | 7 个 Pinia Store 模块、22 个视图模块目录、API 接口按业务域组织（`api/system/`、`api/monitor/` 等）。代码清晰分层：`views → api → store → utils`。 |

---

## 三、实现策略概述

### 3.1 SPA 架构与动态路由加载

RuoYi-Vue-Plus-UI 采用经典的 Vue 3 SPA（单页应用）架构。整个应用通过 `src/main.ts` 统一初始化，按以下顺序挂载：

```
createApp → 全局样式注入 → i18n 初始化 → 全局插件挂载 → 自定义指令注册
          → 路由权限守卫激活 → 应用挂载至 #app
```

路由设计分两层：

**常量路由（`constantRoutes`）** — 在 `src/router/index.ts` 中静态定义，所有用户均可访问：
- `/index` — 首页工作台
- `/login` — 登录页（`hidden: true`，不出现在侧边栏）
- `/register` — 注册页
- `/social-callback` — 社交登录回调
- `/redirect/:path(.*)` — 通用重定向
- `/user/profile` — 个人中心（`hidden: true`）
- `/:pathMatch(.*)*` — 404 页面
- `/401` — 401 无权限页面

**动态路由（`dynamicRoutes`）** — 空数组占位，运行时通过 `usePermissionStore().generateRoutes()` 从后端菜单接口获取路由数据后动态注入。

路由懒加载采用 Vite 原生 `import.meta.glob` 预建查找表的方式（`src/store/modules/permission.ts` 第 14-21 行）：

```typescript
const modules = import.meta.glob('./../../views/**/*.vue');
const viewModuleMap = new Map<string, () => Promise<any>>();
for (const path in modules) {
  const viewsIndex = path.indexOf('/views/');
  if (viewsIndex === -1) continue;
  const dir = path.substring(viewsIndex + 7, path.lastIndexOf('.vue'));
  viewModuleMap.set(dir, modules[path] as () => Promise<any>);
}
```

通过预建 `viewModuleMap`，`loadView()` 函数实现 O(1) 级别的组件查找，避免了每次路由匹配时遍历全部 views 文件的性能开销。

### 3.2 组件化设计

项目包含 **23 个共享组件**（`src/components/`），分为以下几类：

| 类别 | 组件 | 说明 |
|------|------|------|
| 导航类 | Breadcrumb, Hamburger, TopNav, ParentView | 面包屑、侧边栏折叠、顶部导航、路由父级容器 |
| 表单类 | Editor, FileUpload, IconSelect, ImageUpload, RoleSelect, UserSelect | 富文本编辑、文件/图片上传、图标选择、角色/用户下拉 |
| 展示类 | DictTag, ImagePreview, Pagination, SvgIcon | 字典标签、图片预览、分页、SVG 图标 |
| 布局类 | iFrame, Screenfull, SizeSelect | iframe 内嵌、全屏切换、布局尺寸 |
| 系统类 | LangSelect, RightToolbar, RuoYiDoc, RuoYiGit | 语言切换、表格工具栏、文档/仓库链接 |
| 业务类 | Process, TreePanel | 流程设计器、树形面板 |

所有组件遵循 Vue 3 Composition API + `<script setup>` 语法，通过 `unplugin-vue-components` 实现 Element Plus 组件的自动按需导入，无需手动注册。

### 3.3 Pinia 模块化状态管理

项目使用 **7 个 Pinia Store 模块**（均在 `src/store/modules/` 下），遵循 Setup Store 语法（`defineStore` + Composition API）：

```
┌─────────────────────────────────────────────────────────────────┐
│                       Pinia Store 架构                           │
├───────────────┬─────────────────────────────────────────────────┤
│    app.ts     │  侧边栏状态、设备类型、Element Plus 区域语言     │
│               │  侧边栏状态持久化到 localStorage (useStorage)    │
├───────────────┼─────────────────────────────────────────────────┤
│    user.ts    │  Token、用户信息、角色列表(roles)、权限列表      │
│               │  (permissions)。Token 通过 useStorage 持久化     │
├───────────────┼─────────────────────────────────────────────────┤
│ permission.ts │  动态路由生成、侧边栏/顶部菜单路由               │
│               │  路由 name 重复检测（duplicateRouteChecker）     │
├───────────────┼─────────────────────────────────────────────────┤
│   notice.ts   │  统一消息通知（SSE/WebSocket 推送消息缓存）      │
│               │  未读计数(computed)、去重插入、批量已读          │
├───────────────┼─────────────────────────────────────────────────┤
│   dict.ts     │  字典数据缓存（类型 + 数据映射）                 │
├───────────────┼─────────────────────────────────────────────────┤
│  settings.ts  │  系统设置（主题色、布局类型、标签页开关等）      │
│               │  设置持久化到 localStorage                      │
├───────────────┼─────────────────────────────────────────────────┤
│  tagsView.ts  │  多标签页导航状态（已访问页面列表）              │
│               │  持久化标签页开关（tagsViewPersist）             │
└───────────────┴─────────────────────────────────────────────────┘
```

**Store 间协作关系：**

```mermaid
graph TD
    permission.ts["permission.ts<br/>(路由权限)"]
    -->|调用 getRouters() API| menu.ts["api/menu.ts"]
    permission.ts -->|读取 roles| user.ts["user.ts<br/>(用户信息)"]
    user.ts -->|设置 Token| auth.ts["utils/auth.ts<br/>(useStorage)"]
    settings.ts["settings.ts"] -->|读取/写入| localStorage["localStorage<br/>(useStorage)"]
    notice.ts["notice.ts<br/>(消息通知)"] -->|独立管理| SSE/WebSocket["SSE / WebSocket"]
    dict.ts["dict.ts"] -->|缓存字典数据| API["后端 API"]
```

### 3.4 Axios 拦截器链

HTTP 请求的核心在 `src/utils/request.ts`（296 行），实现了一条完整的请求/响应拦截器链：

**请求拦截器（第 110-176 行）处理流程：**

```
请求发起
  │
  ├─ 1. 注入 Content-Language 请求头 → 支持国际化后端响应
  │
  ├─ 2. Token 注入（Authorization: Bearer <token>）
  │     └─ isToken === false 时跳过（如登录接口）
  │
  ├─ 3. GET 请求 params 参数平铺到 URL
  │     └─ 使用 tansParams() 将对象参数转为 URL 查询字符串
  │
  ├─ 4. 防重复提交检测
  │     └─ sessionStorage 记录最近一次 POST/PUT 请求
  │     └─ 相同 URL + 相同 data + 间隔 < 500ms → 拒绝提交
  │     └─ 由请求头 repeatSubmit === false 跳过检测
  │
  ├─ 5. API 传输加密（VITE_APP_ENCRYPT === 'true' 且 isEncrypt === 'true' 时）
  │     ├─ 随机生成 32 字符 AES 密钥（crypto.getRandomValues）
  │     ├─ RSA 公钥加密 AES 密钥 → 放入请求头 encrypt-key
  │     └─ AES-ECB 加密请求体
  │
  └─ 6. FormData 上传 → 删除 Content-Type 头（让浏览器自动设置 multipart boundary）
```

**响应拦截器（第 178-256 行）处理流程：**

```
响应到达
  │
  ├─ 1. API 传输解密（VITE_APP_ENCRYPT === 'true' 且有 encrypt-key 响应头时）
  │     ├─ 从响应头取出 RSA 加密的 AES 密钥
  │     ├─ RSA 私钥解密 → 得到 AES 密钥
  │     └─ AES 解密响应体 → JSON.parse 还原数据
  │
  ├─ 2. 状态码判断
  │     ├─ 200 (SUCCESS)        → resolve(data)
  │     ├─ 401 (UNAUTHORIZED)    → ElMessageBox 提示重新登录 → logout
  │     ├─ 500 (SERVER_ERROR)    → ElMessage 错误提示 → reject(HandledError)
  │     ├─ 601 (WARN)            → ElMessage 警告提示 → reject(HandledError)
  │     └─ 其他非 200            → ElNotification 错误 → reject(HandledError)
  │
  ├─ 3. 二进制响应（blob/arraybuffer）
  │     └─ 直接返回原始数据（用于文件下载）
  │
  └─ 4. 网络错误处理
        ├─ "Network Error" → "后端接口连接异常"
        ├─ "timeout"       → "系统接口请求超时"
        ├─ "Request failed with status code XXX" → "系统接口XXX异常"
        └─ 响应体 JSON 中的 msg/message 字段优先
```

**加密流程详细（`src/utils/crypto.ts` + `src/utils/jsencrypt.ts`）：**

```
请求加密：
  generateAesKey()                    → 32 字符随机 AES 密钥
  RSA 公钥加密(AES密钥)               → Base64 编码 → 放入 encrypt-key 请求头
  AES-ECB-Pkcs7 加密(JSON请求体, AES) → 密文

响应解密：
  RSA 私钥解密(encrypt-key 响应头)    → Base64 解码 → 得到 AES 密钥
  AES-ECB-Pkcs7 解密(密文, AES)       → JSON 字符串 → JSON.parse
```

加密功能通过环境变量 `VITE_APP_ENCRYPT` 全局控制开关（默认 `true`），单个接口可通过请求头 `isEncrypt` 控制是否加密。RSA 公钥/私钥均配置在 `.env.development` 和 `.env.production` 中，须与后端对应的密钥对匹配。

### 3.5 权限系统

权限系统由三层防护组成：

**第一层：路由守卫（`src/permission.ts`）**

所有路由导航前执行 `router.beforeEach`：

```
用户访问 URL
  │
  ├─ 有 Token？
  │   ├─ 是 → 已登录
  │   │   ├─ 访问 /login？     → 重定向到首页 /
  │   │   ├─ 在白名单？        → 直接放行（/login, /register, /social-callback 等）
  │   │   └─ 否则
  │   │       ├─ roles 为空（首次加载）
  │   │       │   ├─ userStore.getInfo() → 获取用户角色和权限列表
  │   │       │   │   └─ 失败 → logout → 跳转首页
  │   │       │   └─ permissionStore.generateRoutes()
  │   │       │       ├─ 调用 getRouters() API → 获取后端菜单
  │   │       │       ├─ filterAsyncRouter() → 后端菜单转 Vue Router 格式
  │   │       │       ├─ filterDynamicRoutes() → 过滤本地动态路由（权限匹配）
  │   │       │       ├─ router.addRoute() → 动态注入路由
  │   │       │       └─ 返回目标路径（hack 确保 addRoute 完成）
  │   │       └─ roles 非空 → 直接放行
  │   └─ 否 → 未登录
  │       ├─ 在白名单？ → 直接放行
  │       └─ 不在白名单 → 重定向到 /login?redirect=<当前路径>
```

**第二层：菜单级权限（`src/store/modules/permission.ts`）**

后端 `/getRouters` 接口返回当前用户有权访问的菜单树（JSON 格式），包含 `component` 字段指示对应的 Vue 组件路径。`filterAsyncRouter()` 方法将后端 JSON 转换为 Vue Router 路由记录：

- `component === 'Layout'` → 替换为布局组件
- `component === 'ParentView'` → 替换为父级容器组件
- `component === 'InnerLink'` → 替换为内嵌链接组件
- 其他 → 通过 `loadView()` 从 `viewModuleMap` 查找对应的懒加载组件

同时生成三套路由数据：
- `sidebarRoutes` — 侧边栏菜单（含完整 `children` 层级结构）
- `topbarRoutes` — 顶部导航菜单
- `defaultRoutes` — 面层级展平的路由（用于 `<keep-alive>` 缓存匹配）

路由名称重复检测（`duplicateRouteChecker`）在生成完成后运行，防止动态路由与常量路由 name 冲突导致的 404 问题。

**第三层：按钮级权限（`src/directive/permission/index.ts`）**

两个自定义指令控制页面元素显隐：

| 指令 | 校验逻辑 | 超级权限 |
|------|----------|----------|
| `v-hasPermi` | 用户 permissions 数组包含任一指定权限标识 | `*:*:*` 通配 |
| `v-hasRoles` | 用户 roles 数组包含任一指定角色编码 | `admin` / `superadmin` |

```html
<!-- 只有拥有 system:user:add 或 system:user:edit 权限的用户可见 -->
<el-button v-hasPermi="['system:user:add', 'system:user:edit']">新增</el-button>

<!-- 只有 admin 或 test 角色可见 -->
<el-button v-hasRoles="['admin', 'test']">管理</el-button>
```

此外，全局插件 `auth`（`src/plugins/auth.ts`）提供编程式权限判断方法（`hasPermi`, `hasPermiOr`, `hasPermiAnd`, `hasRole`, `hasRoleOr`, `hasRoleAnd`），供 JS/TS 代码中条件判断使用。

### 3.6 国际化实现

项目基于 `vue-i18n` 11.x 的 Composition API 模式（`legacy: false`）实现国际化：

**语言包管理（`src/lang/`）：**
- `zh_CN.ts` — 中文语言包（默认语言）
- `en_US.ts` — 英文语言包
- `index.ts` — i18n 实例创建，`createI18n({ legacy: false, allowComposition: true, globalInjection: true })`

**语言切换机制：**
- 当前语言通过 `useStorage('language', LanguageEnum.zh_CN)` 持久化到 localStorage
- Axios 请求拦截器自动在请求头注入 `Content-Language`
- Element Plus 组件语言通过 `useAppStore` 的 `locale` computed 属性联动

**消息通知的国际化路径：**
- 路由守卫中 `useSettingsStore().setTitle(to.meta.title)` 动态设置页面标题
- `src/settings.ts` 的 `dynamicTitle: true` 开启动态标题（标题随路由变）

### 3.7 消息推送架构

v6 新增的统一消息推送系统基于 `src/store/modules/notice.ts`：

```
后端 PushHelper
  │
  ├── SSE（默认）→ EventSource → noticeStore.addNotice()
  └── WebSocket → WebSocket 连接 → noticeStore.addNotice()

前端 Notice Store：
  ├── state.notices[]          → 消息列表（按时间戳降序排列）
  ├── unreadCount (computed)   → 未读消息计数
  ├── addNotice()              → 去重插入（messageId 唯一）
  ├── markRead() / readAll()   → 已读标记
  └── clearNotice()            → 清空消息
```

推送传输方式由环境变量控制：
- `VITE_APP_MESSAGE_ENABLED` — 消息推送总开关
- `VITE_APP_MESSAGE_TRANSPORT` — 传输方式（`sse` / `websocket`）
- `VITE_APP_MESSAGE_PATH` — 消息推送接口路径（默认 `/resource/message`）

---

## 四、跨领域关注点

### 4.1 错误处理

**统一错误码映射（`src/utils/errorCode.ts`）：**
```typescript
401  → "认证失败，无法访问系统资源"
403  → "当前操作没有权限"
404  → "访问资源不存在"
default → "系统未知错误，请反馈给管理员"
```

**HTTP 状态码枚举（`src/enums/RespEnum.ts`）：**
定义了完整的 HTTP 状态码枚举 `HttpStatus`（200/201/301/400/401/403/404/500/501/502/504/520/521/522/601 等 18 个值）。

**全局错误处理层次：**

| 层级 | 位置 | 处理内容 |
|------|------|----------|
| 响应拦截器 | `request.ts` 第 178-256 行 | HTTP 状态码错误（401/500/601 等）、网络错误（Network Error / timeout）、Blob 下载错误 |
| 路由守卫 | `permission.ts` 第 36-42 行 | `getInfo()` 获取用户信息失败 → 自动 logout |
| 业务层 | 各 API 调用处 | 通过 `await-to-js` 的 `to()` 函数捕获业务异常 |
| 自定义指令 | `directive/permission/index.ts` | 权限指令参数格式校验失败 → 抛 Error |

**网络错误友好化（`request.ts` `normalizeErrorMessage`）：**
- `"Network Error"` → `"后端接口连接异常"`
- 含 `"timeout"` → `"系统接口请求超时"`
- 含 `"Request failed with status code"` → `"系统接口<状态码>异常"`

**401 登录过期处理（`request.ts` 第 205-237 行）：**
- 使用 `isRelogin.show` 标记防止重复弹窗
- 弹出 `ElMessageBox.confirm` 提供"重新登录"或"取消"选择
- 重新登录 → `userStore.logout()` → 跳转 `/login?redirect=<原始路径>`

**错误标记机制（`request.ts` `isHandledRequestError`）：**
- 业务层可调用 `isHandledRequestError(err)` 判断错误是否已被拦截器处理（避免重复提示）
- 错误对象通过 `error.isHandled = true` 标记

### 4.2 日志记录

- **开发调试：** 通过浏览器 `console` 输出。主要包括：
  - 防重复提交拦截日志（`console.warn`）（`request.ts` 第 148 行）
  - 路由名称重复检测日志（`console.error`）（`permission.ts` 第 203 行）
- **生产环境：** 无前端日志采集系统，错误信息通过 Axios 拦截器的 `ElMessage` / `ElNotification` 展示给用户
- **操作日志：** 用户的关键操作由后端 `@Log` 注解 + `OperLogEvent` 异步记录，前端只负责提交操作请求

### 4.3 安全性

| 安全措施 | 实现方式 | 代码位置 |
|----------|----------|----------|
| Token 认证 | `Authorization: Bearer <token>` 请求头，Token 通过 `useStorage` 存入 localStorage（key: `Admin-Token`） | `src/utils/auth.ts`，`request.ts` 第 122 行 |
| API 传输加密 | RSA 公钥加密 AES 密钥 + AES-ECB 加密请求体（双向加解密） | `src/utils/crypto.ts`，`src/utils/jsencrypt.ts`，`request.ts` 第 155-166/181-196 行 |
| 防重复提交 | sessionStorage 记录最近 POST/PUT 请求，500ms 间隔内相同请求拒绝 | `request.ts` 第 132-154 行 |
| XSS 防护 | Vue 模板默认转义 HTML 实体（`{{ }}` 插值和 `v-bind` 自动转义） | Vue 框架内置 |
| CSRF | 依赖 Token 认证机制，不单独实现 CSRF Token | — |
| 客户端标识 | 每个请求携带 `clientid` 头（`VITE_APP_CLIENT_ID` 环境变量） | `request.ts` 第 93/98 行 |
| 权限控制 | 三层权限（路由守卫 + 菜单过滤 + 按钮指令） | 见 §3.5 |
| 登录白名单 | 5 条路径无需 Token 即可访问（login/register/social-callback 等） | `permission.ts` 第 16 行 |

### 4.4 缓存策略

| 缓存类型 | 实现方式 | 持久化 | 代码位置 |
|----------|----------|--------|----------|
| Token | `useStorage('Admin-Token', null)` | localStorage | `src/utils/auth.ts` |
| 用户信息 | Pinia `useUserStore` 内存状态（roles, permissions, name, avatar 等） | 非持久化（页面刷新后重新 getInfo） | `src/store/modules/user.ts` |
| 侧边栏状态 | `useStorage('sidebarStatus', '1')` | localStorage | `src/store/modules/app.ts` |
| 语言偏好 | `useStorage('language', 'zh_CN')` | localStorage | `src/store/modules/app.ts` |
| 布局大小 | `useStorage('size', 'default')` | localStorage | `src/store/modules/app.ts` |
| 系统设置 | Pinia `useSettingsStore`（主题色、布局类型、标签页开关等） | localStorage（通过 store 插件） | `src/store/modules/settings.ts` |
| 标签页 | Pinia `useTagsViewStore`（已访问页面列表） | 可选持久化（`tagsViewPersist` 控制） | `src/store/modules/tagsView.ts` |
| 字典数据 | Pinia `useDictStore` 内存缓存 | 非持久化（首次使用时从 API 加载） | `src/store/modules/dict.ts` |
| 消息通知 | Pinia `useNoticeStore`（消息列表、未读计数） | 非持久化 | `src/store/modules/notice.ts` |
| 防重复提交 | `cache.session.setJSON('sessionObj', ...)` | sessionStorage（标签页关闭即清除） | `src/utils/request.ts` 第 138-153 行 |

---

## 五、测试策略

### 5.1 测试框架

项目引入 Vitest 4.1.10 作为单元测试框架，与 Vite 构建工具深度集成。

### 5.2 当前测试覆盖

- 项目 `package.json` 中未定义 `test` 脚本，测试套件处于初始配置状态
- 核心业务逻辑（工具函数、权限验证、加密解密）理论上可独立测试
- 组件测试可以通过 `@vue/test-utils` + Vitest 的 jsdom 环境实现

### 5.3 建议测试分层

| 层级 | 测试内容 | 工具 | 优先级 |
|------|----------|------|--------|
| 工具函数 | `crypto.ts`、`jsencrypt.ts`、`auth.ts`、`validate.ts` 等纯函数 | Vitest | 高 |
| Store 逻辑 | Pinia Store 的 actions/getters 行为 | Vitest + pinia testing | 中 |
| API 请求 | Axios 拦截器、错误处理、加密流程 | Vitest + msw | 中 |
| 组件交互 | Element Plus 组件封装、权限指令 | Vitest + @vue/test-utils | 低 |
| 端到端 | 完整用户流程（登录→菜单→CRUD→登出） | Playwright | 低 |

---

## 六、构建与部署

### 6.1 构建配置

核心配置文件：`vite.config.ts`（63 行）

```typescript
export default defineConfig(({ mode, command }) => {
  const env = loadEnv(mode, process.cwd());
  return {
    base: env.VITE_APP_CONTEXT_PATH,    // 上下文路径（支持子路径部署）
    resolve: {
      tsconfigPaths: true,
      extensions: ['.mjs', '.js', '.ts', '.jsx', '.tsx', '.json', '.vue']
    },
    plugins: createPlugins(env, command === 'build'),  // 8 个 Vite 插件
    build: {
      chunkSizeWarningLimit: 1500,      // chunk 大小警告阈值 1500KB
      rolldownOptions: {
        checks: {
          invalidAnnotation: false,     // 关闭无效注解检查
          pluginTimings: false          // 关闭插件耗时检查
        }
      }
    },
    server: {
      host: '0.0.0.0',
      port: Number(env.VITE_APP_PORT),
      open: true,
      proxy: {
        [env.VITE_APP_BASE_API]: {     // /dev-api → http://localhost:8080
          target: 'http://localhost:8080',
          changeOrigin: true,
          ws: true,                     // WebSocket 代理
          rewrite: path => path.replace(new RegExp('^' + env.VITE_APP_BASE_API), '')
        }
      }
    },
    css: {
      postcss: {
        plugins: [
          autoprefixer(),              // CSS 自动前缀
          // 移除 @charset 规则的内部插件
        ]
      }
    }
  };
});
```

### 6.2 构建插件注册顺序

`vite/plugins/index.ts` 定义 8 个构建插件，按顺序注册：

```
1. @vitejs/plugin-vue           → Vue SFC 编译
2. UnoCSS                       → 原子化 CSS 按需生成
3. unplugin-auto-import         → API 自动导入
4. unplugin-vue-components      → Element Plus 组件按需导入
5. vite-plugin-compression      → Gzip/Brotli 压缩（仅生产构建）
6. vite-plugin-svg-icons-ng     → SVG 雪碧图生成
7. unplugin-vue-setup-extend-plus → name 属性支持
8. vite-check-transition-plugin → 过渡动画检查
```

### 6.3 多环境构建

| 命令 | 说明 | 环境变量文件 |
|------|------|-------------|
| `pnpm dev` | 开发服务器（端口 80） | `.env.development` |
| `pnpm build:prod` | 生产构建 | `.env.production` |
| `pnpm build:dev` | 开发模式构建 | `.env.development` |

### 6.4 环境变量关键配置

| 变量 | 开发环境 | 生产环境 | 说明 |
|------|----------|----------|------|
| `VITE_APP_BASE_API` | `/dev-api` | `/prod-api` | API 请求前缀（开发时 Vite 代理到 localhost:8080） |
| `VITE_APP_CONTEXT_PATH` | `/` | `/` | 应用部署子路径 |
| `VITE_APP_ENCRYPT` | `true` | `true` | 接口加密开关 |
| `VITE_APP_MESSAGE_ENABLED` | `true` | `true` | 消息推送开关 |
| `VITE_APP_MESSAGE_TRANSPORT` | `sse` | `sse` | 消息推送传输方式 |
| `VITE_APP_MESSAGE_PATH` | `/resource/message` | `/resource/message` | 推送接口路径 |
| `VITE_APP_MONITOR_ADMIN` | `http://localhost:9090/admin/applications` | `/admin/applications` | 服务监控地址 |
| `VITE_APP_SNAILJOB_ADMIN` | `http://localhost:8800/snail-job` | `/snail-job` | SnailJob 地址 |
| `VITE_APP_SNAILAI_ADMIN` | `http://localhost:8900/snail-ai` | `/snail-ai` | SnailAI 地址 |
| `VITE_BUILD_COMPRESS` | — | `gzip` | 生产构建压缩方式 |

### 6.5 Docker 部署

项目源码中 `index.html` 位于项目根目录，`vite.config.ts` 的 `base` 配置支持上下文路径自定义，与后端 Nginx 代理或 Docker 容器内 Nginx 静态文件服务兼容。

典型 Nginx 配置模式：

```nginx
location / {
  root   /usr/share/nginx/html;
  index  index.html;
  try_files $uri $uri/ /index.html;   # SPA History 路由支持
}

location /prod-api/ {
  proxy_pass http://backend:8080/;    # 代理到后端服务
}
```

---

## 七、模块集成方式

### 7.1 模块划分概览

项目 `src/views/` 下包含 **22 个功能模块目录**，按业务域分组：

| 业务域 | 模块目录 | 模块数 | 路由前缀 |
|--------|----------|--------|----------|
| 系统管理 | `system/` | 10 | `/system/` |
| 系统监控 | `monitor/` | 6 | `/monitor/` |
| 系统工具 | `tool/` | 1 | `/tool/` |
| 工作流 | `workflow/` | 6 | `/workflow/` |
| 演示案例 | `demo/` | 2 | `/demo/` |
| AI 模块 | `ai/` | 1 | `/ai/` |
| 通用 | `error/`、`login.vue`、`register.vue`、`index.vue`、`redirect/` | 6 | 各不同 |

### 7.2 模块集成模式

所有业务模块遵循统一的集成模式：

```
┌──────────────────────────────────────────────────────────────────┐
│                      模块集成架构                                 │
│                                                                   │
│  1. 后端菜单接口 (/getRouters)                                    │
│     │  返回 JSON 菜单树（含 component, path, meta, children）     │
│     ▼                                                             │
│  2. permissionStore.generateRoutes()                              │
│     │  filterAsyncRouter() → JSON 转 Vue Router 路由记录          │
│     │  loadView() → 从 viewModuleMap 查找懒加载组件               │
│     ▼                                                             │
│  3. router.addRoute() 动态注入                                    │
│     │                                                             │
│     ▼                                                             │
│  4. Layout 布局组件渲染                                           │
│     │  Sidebar → sidebarRoutes（侧边栏菜单）                      │
│     │  Navbar → topbarRoutes（顶部导航）                          │
│     │  AppMain → <router-view> + <keep-alive>                     │
│     ▼                                                             │
│  5. 页面组件渲染                                                  │
│     │  views/<模块>/index.vue                                     │
│     │  调用 api/<模块>/*.ts → Axios 请求 → 后端接口               │
│     ▼                                                             │
│  6. 权限控制                                                      │
│        v-hasPermi / v-hasRoles 指令控制按钮显隐                   │
└──────────────────────────────────────────────────────────────────┘
```

### 7.3 各模块技术特点

| 模块 | 关键技术点 |
|------|-----------|
| 用户管理 | `vxe-table` 增强表格、角色分配弹窗（`authRole.vue`）、头像上传裁剪（`vue-cropper`） |
| 角色管理 | 树形菜单权限分配、数据权限范围配置、用户分配（`selectUser.vue`） |
| 部门管理 | 树形表格（Element Plus `el-tree`）、拖拽排序 |
| 菜单管理 | 树形表格、图标选择器（`IconSelect` 组件）、权限标识配置 |
| 字典管理 | 字典类型/数据两级管理、`DictTag` 组件渲染、缓存刷新 |
| 文件管理 | 多文件上传（`FileUpload` 组件）、图片预览（`ImagePreview`）、文件配置管理 |
| 服务监控 | iframe 内嵌外部页面（`views/monitor/admin/index.vue`） |
| 定时任务 | 跳转外部 SnailJob 控制台（`VITE_APP_SNAILJOB_ADMIN`） |
| SnailAI | iframe 内嵌 SnailAI 控制台 |
| 操作日志 | 日志详情弹窗、JSON 美化展示（`vue-json-pretty`）、导出 |
| 代码生成 | 多步骤配置（导入表→编辑配置→预览代码→下载）、`highlight.js` 代码高亮 |
| 工作流 | 流程设计器（`Process` 组件）、任务列表（待办/已办/抄送）、SpEL 表达式管理 |
| AI 聊天 | 对话界面、消息流渲染 |
| 演示案例 | 各 Plus 功能前端示例页面 |

### 7.4 布局系统

`src/layout/` 提供统一的页面框架：

| 文件 | 功能 |
|------|------|
| `layout/index.vue` | 布局根组件，组装 Sidebar + Navbar + TagsView + AppMain |
| `layout/components/AppMain.vue` | 主内容区（`<router-view>` + `<keep-alive>` 缓存） |
| `layout/components/Navbar.vue` | 顶部导航（Logo、面包屑、右侧工具栏） |
| `layout/components/Sidebar/` | 侧边栏（递归菜单渲染、折叠动画） |
| `layout/components/TagsView/` | 标签页导航（已打开页面列表、右键菜单） |
| `layout/components/Settings/` | 布局设置面板（主题色、布局类型、标签页开关等） |
| `layout/components/SocialCallback/` | 社交登录回调处理页 |

`<keep-alive>` 通过路由 `meta.noCache` 控制页面缓存策略：设为 `true` 的页面不会被缓存，每次进入重新加载。

---

## 八、文件清单

| 分类 | 文件 | 行数 | 说明 |
|------|------|------|------|
| 入口 | `src/main.ts` | 41 | 应用初始化入口 |
| 入口 | `src/App.vue` | — | 根组件 |
| 权限守卫 | `src/permission.ts` | 81 | 路由权限守卫 |
| 全局设置 | `src/settings.ts` | 91 | 系统默认设置 |
| 路由 | `src/router/index.ts` | 112 | 路由配置（常量路由 + 动态路由） |
| 请求封装 | `src/utils/request.ts` | 296 | Axios 实例、拦截器链、加密、错误处理 |
| 加密工具 | `src/utils/crypto.ts` | 66 | AES 加解密（ECB + Pkcs7） |
| RSA 工具 | `src/utils/jsencrypt.ts` | 22 | RSA 公钥加密 / 私钥解密 |
| Token 工具 | `src/utils/auth.ts` | 9 | Token 存储与读取 |
| 错误码 | `src/utils/errorCode.ts` | 7 | 错误码→中文映射 |
| 状态枚举 | `src/enums/RespEnum.ts` | 90 | HTTP 状态码枚举 |
| 权限 Store | `src/store/modules/permission.ts` | 213 | 动态路由生成、菜单过滤 |
| 用户 Store | `src/store/modules/user.ts` | 91 | 登录、用户信息、权限列表 |
| 通知 Store | `src/store/modules/notice.ts` | 96 | 消息推送状态管理 |
| 应用 Store | `src/store/modules/app.ts` | 73 | 侧边栏、语言、设备类型 |
| 权限插件 | `src/plugins/auth.ts` | 60 | 编程式权限验证 |
| 权限指令 | `src/directive/permission/index.ts` | 44 | v-hasPermi / v-hasRoles |
| 国际化 | `src/lang/index.ts` | 32 | vue-i18n 初始化 |
| 构建配置 | `vite.config.ts` | 63 | Vite 多环境构建配置 |
| 构建插件 | `vite/plugins/index.ts` | 22 | 8 个构建插件注册 |
| 环境变量 | `.env.development` | 42 | 开发环境变量 |
| 环境变量 | `.env.production` | 45 | 生产环境变量 |
| 项目配置 | `package.json` | 83 | 依赖、脚本、元信息 |

---

**文档维护者：** RuoYi-Vue-Plus 开发团队
**对应 spec：** `specs/overall-spec.md`（待生成）
**前置文档：** `specs/TECH.md`，`specs/STRUCTURE.md`
