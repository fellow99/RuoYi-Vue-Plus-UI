# 013-定时任务 - 技术方案 (plan.md)

**模块编号：** 013
**模块名称：** 定时任务 (Job / SnailJob)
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
| 外部依赖 | SnailJob Admin Server（独立部署的 Web 控制台） |
| 集成方式 | HTML iframe 嵌入，无前端 API 调用 |

### 1.2 关键依赖

| 依赖 | 版本 | 在本模块中的作用 |
|------|------|----------------|
| Vue 3 | 3.5.40 | Composition API + `<script setup>` 语法 |
| TypeScript | ^6.0.3 | `ImportMetaEnv` 类型声明 |
| iFrame 组件 | 项目内 | 封装 iframe 渲染、loading、resize 逻辑 |
| Vue Router | 5.2.0 | 动态路由注册（路由由后端菜单接口驱动） |
| Pinia | 4.0.2 | tagsView store 管理 iframe 标签视图 |
| UnoCSS | 66.7.5 | `.iframe-page`, `.app-container` 等原子类 |
| Sass | 1.102.0 | scoped 样式（`.iframe-page__inner`） |

### 1.3 v6 相比 v5 关键变更

| 变更项 | v5 (5.X) | v6 (6.X) | 影响 |
|--------|----------|----------|------|
| 调度框架 | Quartz | SnailJob | 前端不再维护独立的任务管理页面，通过 iframe 嵌入 SnailJob 控制台 |
| 任务管理 UI | 独立开发的任务 CRUD 页面 + 日志页面 | SnailJob 内建控制台 | 不再需要前端开发任务表单、列表、日志组件 |
| 执行器管理 | 前端独立页面 | SnailJob 内建 | 执行器注册、状态监控由 SnailJob 控制台提供 |
| DAG 工作流 | 不支持 | SnailJob 内建 | 工作流编排在 SnailJob 控制台内完成 |
| 样式方案 | Tailwind CSS | UnoCSS (Wind3) | 原子类名变化（不影响功能，仅构建时差异） |

---

## 二、宪法合规检查

| 宪法原则 | 状态 | 说明 |
|---------|------|------|
| 简单优于复杂 | ✅ | 模块仅有一个 20 行的 Vue 单文件组件，通过复用 iFrame 通用组件实现，无冗余抽象 |
| 约定优于配置 | ✅ | 遵循项目 iframe 嵌入模式（与 `snailai`、`admin` 模块完全一致），环境变量命名遵循 `VITE_APP_` 前缀约定 |
| 实用优于完美 | ✅ | iframe 嵌入方案为业界常见的外部系统集成方式，简单高效，适合"委托型"集成场景 |
| 安全优于便利 | ✅ | 前端不做 token 透传，SnailJob 自身管理认证和授权；环境变量在构建时注入，不暴露在客户端动态配置中 |
| TypeScript 优先 | ✅ | `ImportMetaEnv` 接口中声明了 `VITE_APP_SNAILJOB_ADMIN: string` 类型 |
| Composition API 优先 | ✅ | 使用 `<script setup lang="ts">` 语法 |
| 权限驱动 | ✅ | 菜单可见性和路由访问由后端权限系统控制（`getRouters()` 接口返回的菜单中包含此路由时方可访问） |
| 组件化设计 | ✅ | iFrame 组件封装了 loading、resize、渲染逻辑，各 iframe 页面（snailjob / snailai / admin）仅关注配置注入 |

---

## 三、数据模型

### 3.1 前端数据模型

本模块在前端层面**无**自定义 TypeScript 类型。数据模型全部由 SnailJob 后端维护，前端仅通过 iframe 呈现 SnailJob 控制台的 Web UI。

SnailJob 管理的关键数据实体包括：

| 实体 | 核心字段（SnailJob 维护） | 说明 |
|------|--------------------------|------|
| JobInfo | jobId, jobName, jobGroup, cronExpression, jobType, jobArgs, status, createTime | 任务配置信息 |
| JobLog | logId, jobId, executeTime, executeStatus, duration, result, errorMsg | 任务执行日志 |
| Executor | executorId, executorName, address, registerType, onlineStatus, version | 执行器注册信息 |
| DAG | dagId, dagName, nodes[], edges[], triggerType, retryPolicy | DAG 工作流编排 |

### 3.2 环境配置变量

```typescript
// src/types/env.d.ts
interface ImportMetaEnv {
  VITE_APP_SNAILJOB_ADMIN: string;  // SnailJob 控制台地址
  // ... 其他环境变量
}
```

```bash
# .env.development（示例）
VITE_APP_SNAILJOB_ADMIN=http://localhost:9000/admin
```

```bash
# .env.production（示例）
VITE_APP_SNAILJOB_ADMIN=http://snailjob.internal.company.com
```

### 3.3 URL 来源 — 单值 String

```typescript
// src/views/monitor/snailjob/index.vue: 10 行
const url = ref(import.meta.env.VITE_APP_SNAILJOB_ADMIN);
```

前端只存储一个 String 类型的 `url` ref，通过 `v-model:src` 传递给 iFrame 组件。无参数拼接、无查询字符串处理、无运行时修改。

---

## 四、实现策略

### 4.1 组件树

```
views/monitor/snailjob/
└── index.vue                        # SnailJob iframe 宿主页面（20 行）
    ├── div.iframe-page              # 外层容器（UnoCSS 原子类 p-2 app-container）
    │   └── div.iframe-page__inner   # 内层遮罩（圆角、阴影、背景）
    │       └── i-frame              # 全局组件 src/components/iFrame/index.vue
    │           └── iframe           # 原生 HTML iframe 元素
```

**iFrame 通用组件内部结构：**
```
src/components/iFrame/index.vue      # 通用 iframe 封装（26 行）
├── div[v-loading]                   # loading 容器
│   └── iframe                      # 原生 iframe
│       ├── :src="url"              # 绑定的 URL
│       ├── frameborder="no"        # 去除边框
│       ├── scrolling="auto"        # 自适应滚动条
│       └── style="width:100%;height:100%"  # 全屏填充
├── props.src (String, required)     # URL prop
├── height (ref)                     # 自适应高度计算
├── loading (ref)                    # loading 状态（初始 true, 300ms 后 false）
├── url (computed)                   # 计算属性代理 props.src
└── onMounted                        # 初始化 resize 监听 + loading 延迟关闭
```

### 4.2 关键算法

**4.2.1 iframe 高度自适应（NFR-013-003）**

```typescript
// iFrame/index.vue: 22-24 行
window.onresize = function temp() {
  height.value = document.documentElement.clientHeight - 94.5 + 'px;';
};
```

- `94.5px` 为顶部导航栏 + 标签页栏的约计高度偏移
- 每次窗口 resize 时重新计算，确保 iframe 填满可用垂直空间
- 当前实现无防抖，在极端 resize 场景下可能产生短暂性能影响

**4.2.2 loading 防闪烁（FR-013-002）**

```typescript
// iFrame/index.vue: 18-20 行
onMounted(() => {
  setTimeout(() => {
    loading.value = false;
  }, 300);
  // ...
});
```

- iframe 挂载后不立即关闭 loading，延迟 300ms 等待 SnailJob 初始渲染
- 避免 SnailJob 加载过程中的白屏或布局闪烁

**4.2.3 环境变量注入机制**

```
构建时 Vite 处理流程：
  .env.development  ──→  import.meta.env.VITE_APP_SNAILJOB_ADMIN  ──→  url ref  ──→  iFrame :src
  .env.production   ──┘
```

- 环境变量在 `vite build` 时静态替换为字符串字面量
- 不同构建产物包含不同地址，无需运行时动态获取

### 4.3 iframe 嵌入模式对比

项目中三个模块采用完全一致的 iframe 嵌入模式：

| 模块 | 组件路径 | 环境变量 | 外部系统 |
|------|---------|---------|---------|
| 定时任务 (013) | `views/monitor/snailjob/index.vue` | `VITE_APP_SNAILJOB_ADMIN` | SnailJob 控制台 |
| SnailAI (014) | `views/monitor/snailai/index.vue` | `VITE_APP_SNAILAI_ADMIN` | SnailAI 控制台 |
| 服务监控 (012) | `views/monitor/admin/index.vue` | `VITE_APP_MONITOR_ADMIN` | Spring Boot Admin |

三个组件的模板、脚本、样式逻辑完全一致，仅环境变量名不同。这种模式是项目对于"委托型外部系统集成"的标准实现。

### 4.4 安全考量

#### 4.4.1 跨域与 CSP

- SnailJob 控制台部署地址可能与 RuoYi-Vue-Plus 主应用不在同一域
- iframe 内的 SnailJob 页面与父页面之间遵循同源策略，父页面无法读取 iframe 内容
- SnailJob 控制台 MUST 在 HTTP 响应头中设置 `X-Frame-Options: SAMEORIGIN`（仅允许同源嵌入）或 `ALLOW-FROM <parent-origin>`（指定允许的嵌入方）
- CSP `frame-ancestors` 指令 SHOULD 配合配置

#### 4.4.2 认证隔离

- 前端不向 SnailJob 传递 RuoYi-Vue-Plus 的 Token
- SnailJob 控制台使用自己独立的认证 Session（Cookie / JWT）
- 用户首次访问 SnailJob 控制台时需要单独登录（或由 SnailJob 配置 SSO）
- 两个系统的登录态互不干扰：主应用登出不影响 SnailJob 登录态，反之亦然

#### 4.4.3 URL 注入防护

- URL 来源于编译时注入的环境变量，不是用户输入或 API 响应
- `i-frame` 组件的 `src` prop 类型为 `String.required`，不做任何拼接
- 无 XSS 或 URL 注入风险

#### 4.4.4 点击劫持（Clickjacking）

- 本页面作为嵌入方（embedder），不存在 clickjacking 风险
- SnailJob 控制台作为被嵌入方（embeddable），由 SnailJob 自身配置 `X-Frame-Options` 防护

### 4.5 错误处理策略

| 场景 | 策略 | 实现 |
|------|------|------|
| SnailJob 服务不可达 | 300ms 后 loading 自动关闭，iframe 显示浏览器默认错误页面 | `iFrame/index.vue` setTimeout |
| URL 配置为空或无效 | iframe src 为空/falsy，浏览器显示空白页或 about:blank | Vue ref 默认值为 `undefined` |
| iframe 内容加载超时 | 前端不做超时检测，由浏览器自身超时机制处理 | 无前端干预 |
| 窗口 resize 频繁触发 | 直接更新 height ref（Vue 响应式去重，相同值不触发重渲染） | `iFrame/index.vue` onresize |

---

## 五、路由配置

| 属性 | 值 |
|------|-----|
| 路由路径 | 由后端 `getRouters()` 动态下发（预期为 `/monitor/snailjob`） |
| 路由组件 | `views/monitor/snailjob/index.vue` |
| 菜单归属 | 系统监控 (Monitor) |
| 权限标识 | 由后端菜单权限系统控制，前端无硬编码权限标识 |
| 路由类型 | iframe 视图（tagsView store 中通过 `addIframeView` 管理） |

> 路由由后端菜单接口驱动，后端在菜单表中配置组件路径 `monitor/snailjob/index`，前端动态路由系统自动解析并注册。

---

## 六、文件清单

### 6.1 模块内文件

| 文件 | 用途 | 行数 | 实现需求 |
|------|------|------|---------|
| `src/views/monitor/snailjob/index.vue` | SnailJob iframe 宿主页面 | 20 | FR-013-001, FR-013-004, FR-013-006 |
| `src/types/env.d.ts` | 环境变量 TypeScript 类型声明 | 32 | FR-013-007 |

### 6.2 共享组件/工具

| 文件 | 用途 |
|------|------|
| `src/components/iFrame/index.vue` | 通用 iframe 封装组件：loading 状态、自适应高度、窗口 resize 监听 |
| `src/store/modules/tagsView.ts` | 多标签页管理：iframe 视图的添加 (`addIframeView`)、删除 (`delIframeView`)、查询 (`getIframeViews`) |

### 6.3 配置文件

| 文件 | 变量 | 示例值 |
|------|------|--------|
| `.env.development` | `VITE_APP_SNAILJOB_ADMIN` | `http://localhost:9000/admin` |
| `.env.production` | `VITE_APP_SNAILJOB_ADMIN` | `http://snailjob.internal.company.com` |

---

## 七、与 SnailJob 后端的协作约定

| 约定项 | 说明 |
|--------|------|
| 部署关系 | SnailJob Admin Server 独立部署，与 RuoYi-Vue-Plus 后端通过内网互通 |
| 认证方式 | SnailJob 使用自己的认证体系（默认 Session Cookie），与 RuoYi-Vue-Plus 的 Bearer Token 独立 |
| 数据归属 | 任务数据、日志数据完全由 SnailJob 管理，RuoYi-Vue-Plus 数据库不存储定时任务信息 |
| 服务发现 | 前端不关心 SnailJob 服务地址变化——只需构建时注入正确的 URL |
| 升级策略 | SnailJob 控制台可独立升级，不影响前端代码，只要 URL 不变 |
