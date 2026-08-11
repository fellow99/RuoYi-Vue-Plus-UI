# feature-122-snailai - 技术方案 (plan.md)

**模块编号：** feature-122
**模块名称：** SnailAI 控制台 (SnailAI Admin Console)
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
| 外部依赖 | SnailAI Admin Server（独立部署的管理控制台） |
| 集成方式 | HTML iframe 嵌入，无前端 API 调用 |

### 1.2 关键依赖

| 依赖 | 版本 | 在本模块中的作用 |
|------|------|----------------|
| Vue 3 | 3.5.40 | Composition API + `<script setup>` |
| TypeScript | ^6.0.3 | ImportMetaEnv 类型声明 |
| iFrame 组件 | 项目内 | 封装 iframe 渲染、loading、resize |
| Vue Router | 5.2.0 | 动态路由注册 |
| Pinia | 4.0.2 | tagsView store 管理 iframe 视图 |
| UnoCSS | 66.7.5 | 原子类样式 |
| Sass | 1.102.0 | scoped 样式 |

### 1.3 v6 相比 v5 关键变更

| 变更项 | v5 (5.X) | v6 (6.X) |
|--------|----------|----------|
| SnailAI 控制台 | 不存在 | 新增 feature-122-snailai |
| 样式方案 | Tailwind CSS | UnoCSS (Wind3) |

---

## 二、宪法合规检查

| 宪法原则 | 状态 | 说明 |
|---------|------|------|
| 简单优于复杂 | ✅ | 模块仅有一个 20 行的 Vue SFC，通过复用 iFrame 通用组件实现，无冗余抽象 |
| 约定优于配置 | ✅ | 遵循项目 iframe 嵌入标准模式（与 snailjob、admin 完全一致），环境变量遵循 `VITE_APP_` 前缀 |
| 实用优于完美 | ✅ | iframe 嵌入方案为业界常见的外部系统集成方式 |
| 安全优于便利 | ✅ | 前端不做 token 透传，SnailAI 自身管理认证 |
| TypeScript 优先 | ✅ | ImportMetaEnv 中声明了类型 |
| Composition API 优先 | ✅ | 使用 `<script setup lang="ts">` |
| 权限驱动 | ✅ | 菜单可见性由后端权限系统控制 |

---

## 三、数据模型

### 3.1 前端数据模型

本模块在前端层面**无**自定义 TypeScript 类型。数据模型全部由 SnailAI 后端维护。

### 3.2 环境配置变量

```typescript
// src/types/env.d.ts
interface ImportMetaEnv {
  VITE_APP_SNAILAI_ADMIN: string;  // SnailAI 控制台地址
}
```

### 3.3 URL 来源 — 单值 String

```typescript
// src/views/monitor/snailai/index.vue
const url = ref(import.meta.env.VITE_APP_SNAILAI_ADMIN);
```

前端只存储一个 String 类型的 `url` ref，通过 `v-model:src` 传递给 iFrame 组件。无参数拼接、无运行时修改。

---

## 四、实现策略

### 4.1 组件树

```
views/monitor/snailai/
└── index.vue                            # SnailAI iframe 宿主页面（20 行）
    ├── div.iframe-page                  # 外层容器（UnoCSS 原子类）
    │   └── div.iframe-page__inner       # 内层遮罩（圆角、阴影、背景）
    │       └── i-frame                  # 全局组件 src/components/iFrame/index.vue
    │           └── iframe               # 原生 HTML iframe 元素
```

### 4.2 iFrame 通用组件内部结构

```
src/components/iFrame/index.vue          # 通用 iframe 封装（26 行）
├── div[v-loading]                       # loading 容器
│   └── iframe                          # 原生 iframe
│       ├── :src="url"                   # 绑定的 URL
│       ├── frameborder="no"             # 去除边框
│       ├── scrolling="auto"             # 自适应滚动条
│       └── style="width:100%;height:100%"  # 全屏填充
├── props.src (String, required)         # URL prop
├── height (ref)                         # 自适应高度计算
├── loading (ref)                        # loading 状态（初始 true, 300ms 后 false）
├── url (computed)                       # 计算属性代理 props.src
└── onMounted                            # 初始化 resize 监听 + loading 延迟关闭
```

### 4.3 关键算法

**4.3.1 iframe 高度自适应**

```typescript
// iFrame/index.vue
onMounted(() => {
  window.onresize = function temp() {
    height.value = document.documentElement.clientHeight - 94.5 + 'px;';
  };
});
```

**4.3.2 loading 防闪烁**

```typescript
// iFrame/index.vue
setTimeout(() => {
  loading.value = false;
}, 300);
```

**4.3.3 环境变量注入机制**

```
.env.development  ──→  import.meta.env.VITE_APP_SNAILAI_ADMIN  ──→  url ref  ──→  iFrame :src
.env.production   ──┘
```

### 4.4 错误处理策略

| 场景 | 策略 |
|------|------|
| SnailAI 服务不可达 | 300ms 后 loading 自动关闭，iframe 显示浏览器默认错误页面 |
| URL 配置为空 | iframe src 为空/falsy，浏览器显示空白页 |
| iframe 内容加载超时 | 前端不做超时检测，由浏览器自身处理 |
| 窗口 resize 频繁触发 | 直接更新 height ref（Vue 响应式去重） |

---

## 五、路由配置

| 属性 | 值 |
|------|-----|
| 路由路径 | 由后端 `getRouters()` 动态下发（预期为 `/monitor/snailai`） |
| 路由组件 | `views/monitor/snailai/index.vue` |
| 菜单归属 | 系统监控 (Monitor) |
| 权限标识 | 由后端菜单权限系统控制 |

---

## 六、文件清单

### 6.1 模块内文件

| 文件 | 用途 | 行数 |
|------|------|------|
| `src/views/monitor/snailai/index.vue` | SnailAI iframe 宿主页面 | 20 |
| `src/types/env.d.ts` | 环境变量 TS 类型声明（全局共享） | 32 |

### 6.2 共享依赖

| 文件 | 用途 |
|------|------|
| `src/components/iFrame/index.vue` | 通用 iframe 组件 |
| `src/store/modules/tagsView.ts` | 多标签页管理（iframe 视图） |
| `.env.development` / `.env.production` | 环境变量配置 |

---

## 七、与 SnailAI 后端的协作约定

| 约定项 | 说明 |
|--------|------|
| 部署关系 | SnailAI Admin Server 独立部署，与 RuoYi-Vue-Plus 后端内网互通 |
| 认证方式 | SnailAI 使用自己的认证体系，与主应用 Token 独立 |
| 数据归属 | AI 模型配置、日志数据由 SnailAI 管理 |
| 升级策略 | SnailAI 控制台可独立升级，不影响前端代码 |
