# 015-服务监控 - 功能规格 (spec.md)

**模块编号：** 015
**模块名称：** 服务监控 (Server Monitor)
**所属模块：** 系统监控 (Monitor)
**归属菜单：** 系统监控 -> 服务监控
**版本：** 6.0.0 (plus-ui)
**最后更新：** 2026-08-10

---

## 一、模块概述

### 1.1 定位

服务监控模块通过 iframe 嵌入 Spring Boot Admin (SBA) 管理面板，提供服务器 CPU、内存、磁盘、JVM 堆栈、在线日志、Spring 配置等全方位运行状态监控。本模块本身不实现任何监控 UI 逻辑，所有监控能力由 SBA 服务端提供，前端仅负责 iframe 容器承载和环境变量驱动的 URL 注入。

v6 版本与 v5 版本在实现层面完全一致：均采用 iframe 嵌入外部 SBA 面板的方式。v5 版本中本模块被标注为"尚未实现"（计划中），v6 版本已落地为极简的 iframe 容器实现。

### 1.2 解决的问题

- 运维人员需要一个入口来查看所有微服务实例的运行状态（CPU、内存、磁盘、JVM）
- 需要在线查看应用日志，无需登录服务器
- 需要查看 Spring 运行时配置、Bean 信息、环境变量
- SBA 面板的 URL 可能因环境（开发/测试/生产）不同而变化，需要通过环境变量动态配置

### 1.3 范围

**包含：**
- iframe 容器页面，全量嵌入 Spring Boot Admin 面板
- 通过 `VITE_APP_MONITOR_ADMIN` 环境变量配置 SBA 地址
- 圆角卡片容器包装 iframe
- 响应式布局（iframe 自动填充父容器）

**不包含：**
- 任何自研的监控 UI 组件或图表
- 后端 `/monitor/server` API 调用（SBA 自行通信）
- SBA 服务端的配置和部署
- iframe 内 SBA 的认证/鉴权逻辑（由 SBA 自身处理）

---

## 二、用户故事

### US-015-01：运维人员通过 SBA 面板监控服务
作为**运维人员**，我可以点击"服务监控"菜单，在系统内部直接看到 Spring Boot Admin 的完整管理界面，包括应用列表、各实例的 CPU/内存/磁盘/JVM 详情、在线日志和 Spring 配置，无需在新窗口打开 SBA 地址。

### US-015-02：多环境 SBA 地址自动切换
作为**运维人员**，当我切换到不同环境（开发/测试/生产）的前端时，服务监控页面自动加载对应环境的 SBA 面板地址，无需手动修改代码。

---

## 三、功能需求

### FR-015-001：iframe 加载 SBA 面板
系统 MUST 使用 `<i-frame>` 组件（项目封装）加载 Spring Boot Admin 面板，`src` 属性绑定自 `VITE_APP_MONITOR_ADMIN` 环境变量。

### FR-015-002：环境变量配置
系统 MUST 通过 Vite 环境变量 `VITE_APP_MONITOR_ADMIN` 指定 SBA 面板的完整 URL。变量定义在 `.env.*` 文件中，构建时由 Vite 注入为 `import.meta.env.VITE_APP_MONITOR_ADMIN`。

### FR-015-003：视觉包装
系统 MUST 将 iframe 包裹在带圆角（14px）和阴影的容器中，与系统整体设计语言一致。

### FR-015-004：权限控制
系统 MUST 使用 `monitor:server:list` 权限标识控制页面路由访问。

### FR-015-005：页面布局
系统 MUST 使 iframe 页面占满内容区域（通过 `p-2 app-container` 容器 + `iframe-page__inner` 内层包装），iframe 内容区域高度自动填充。

---

## 四、环境变量

| 变量名 | 用途 | 示例值 | 定义位置 |
|--------|------|--------|---------|
| `VITE_APP_MONITOR_ADMIN` | Spring Boot Admin 面板完整 URL | `http://localhost:9090/wallboard` | `.env.development` / `.env.production` |

注意：该变量指向 SBA 的 wallboard 或 applications 页面路径。如果 SBA 部署在与前端不同源的服务器上，需确保 SBA 服务端配置了正确的 CORS 头以允许 iframe 嵌入（或使用反向代理统一域名）。

---

## 五、成功标准

| 编号 | 标准 | 衡量方式 |
|------|------|---------|
| SC-015-001 | iframe 内 SBA 面板在 5 秒内完成首次加载 | 计时页面打开到 SBA 首页渲染完成 |
| SC-015-002 | 环境变量切换后无需代码修改即可指向不同 SBA 实例 | 修改 `.env.production` 中变量值后重新构建验证 |
| SC-015-003 | iframe 容器与系统 UI 风格一致（圆角 14px、卡片阴影） | 视觉审查 |
| SC-015-004 | 页面无 Console 报错（跨域问题需在部署层面解决） | DevTools Console 检查 |

---

## 六、页面路由

| 路由路径 | 组件 | 菜单名称 |
|---------|------|---------|
| `/monitor/admin` | `src/views/monitor/admin/index.vue` | 服务监控 |
