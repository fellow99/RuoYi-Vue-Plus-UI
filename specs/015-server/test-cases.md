# 015-服务监控 - 测试用例 (test-cases.md)

**模块编号：** 015
**模块名称：** 服务监控 (Server Monitor)
**版本：** 6.0.0 (plus-ui)
**最后更新：** 2026-08-10
**对应规格：** [spec.md](./spec.md)
**对应方案：** [plan.md](./plan.md)

---

## 测试环境说明

| 项目 | 说明 |
|------|------|
| 测试类型 | UI 功能测试（手动） |
| 前置条件 | 用户已登录且拥有 `monitor:server:list` 权限标识；SBA Server 已部署并可通过环境变量 URL 访问；SBA 服务端允许 iframe 嵌入 |
| 浏览器 | Chrome >= 87, Edge >= 88 |
| 分辨率 | 1920x1080（桌面端标准） |

---

## 一、页面初始化与 iframe 加载

### TC-015-001：页面正常加载并显示 iframe

- **对应需求：** FR-015-001
- **Given** 管理员已登录，拥有 `monitor:server:list` 权限
- **And** `VITE_APP_MONITOR_ADMIN` 环境变量指向一个可访问的 SBA 面板地址
- **When** 导航到 `/monitor/admin` 页面
- **Then** 页面渲染一个 iframe 容器
- **And** iframe 的 `src` 属性值为当前环境配置的 SBA URL
- **And** iframe 内开始加载 SBA 面板首页

### TC-015-002：iframe 容器视觉样式

- **对应需求：** FR-015-003
- **Given** 服务监控页面已加载
- **When** 查看 iframe 外层容器
- **Then** 容器具有 `border-radius: 14px` 圆角
- **And** 容器具有 `box-shadow: var(--app-shadow-sm)` 阴影
- **And** 容器背景色为 `var(--app-surface-bg)`
- **And** 容器 `overflow: hidden`，裁剪超出圆角范围的内容

### TC-015-003：iframe 高度自适应

- **对应需求：** FR-015-005
- **Given** 服务监控页面已加载
- **When** 查看 iframe 元素
- **Then** iframe 高度占满父容器的可用空间
- **And** 页面无额外滚动条（iframe 本身可能内部滚动）

### TC-015-004：页面加载时不触发后端 API 调用

- **对应需求：** (架构性质)
- **Given** 服务监控页面已加载
- **When** 检查 Network 面板
- **Then** 页面本身不向 RuoYi-Vue-Plus 后端发起任何 `/monitor/server` API 请求
- **And** 所有网络请求由 iframe 内的 SBA 面板自行发起

---

## 二、环境变量配置

### TC-015-005：开发环境 SBA URL 正确

- **对应需求：** FR-015-002
- **Given** 项目使用 `pnpm dev` 以 development 模式启动
- **When** 导航到服务监控页面
- **Then** iframe src 为 `.env.development` 文件中 `VITE_APP_MONITOR_ADMIN` 的值

### TC-015-006：生产环境 SBA URL 正确

- **对应需求：** FR-015-002
- **Given** 项目使用 `pnpm build:prod` 构建，`.env.production` 中配置了生产环境 SBA URL
- **When** 部署后访问服务监控页面
- **Then** iframe src 为 `.env.production` 文件中 `VITE_APP_MONITOR_ADMIN` 的值

### TC-015-007：环境变量缺失时的行为

- **对应需求：** FR-015-002
- **Given** 环境变量 `VITE_APP_MONITOR_ADMIN` 未定义（或值为空）
- **When** 导航到服务监控页面
- **Then** iframe src 为 `undefined`（显示空 iframe）
- **And** 页面不崩溃，浏览器 Console 可能显示 iframe 加载空白页

### TC-015-008：环境变量值变更后需要重新构建

- **对应需求：** FR-015-002
- **Given** 已构建的生产包中 SBA URL 为 `http://old-server:9090/wallboard`
- **When** 修改 `.env.production` 中的 `VITE_APP_MONITOR_ADMIN` 为新地址后重新构建部署
- **Then** 新的构建包中 iframe src 为新地址
- **And** 旧构建包不受影响（环境变量在构建时静态替换）

---

## 三、SBA 面板交互（iframe 内）

### TC-015-009：SBA 应用列表正常显示

- **对应需求：** (SBA 功能)
- **Given** SBA Server 正常运行且已注册至少一个服务实例
- **When** 在 iframe 内查看 SBA 首页
- **Then** 显示已注册的应用列表（如 RuoYi-Vue-Plus 服务实例）
- **And** 每个应用显示在线状态（绿色/灰色圆点）

### TC-015-010：点击应用查看实例详情

- **对应需求：** (SBA 功能)
- **Given** SBA 应用列表已显示
- **When** 在 iframe 内点击一个应用名称
- **Then** 跳转到该应用的详情页，显示 CPU、内存、JVM 等指标
- **And** iframe 内 URL 路径变化（不影响父页面路由）

### TC-015-011：在线日志查看

- **对应需求：** (SBA 功能)
- **Given** 已进入应用详情页
- **When** 在 iframe 内切换到"日志"标签页
- **Then** 显示应用运行日志的实时流
- **And** 日志内容可滚动查看

### TC-015-012：Spring 配置查看

- **对应需求：** (SBA 功能)
- **Given** 已进入应用详情页
- **When** 在 iframe 内切换到"环境"或"配置"标签页
- **Then** 显示 Spring 环境变量和配置属性列表

---

## 四、权限控制

### TC-015-013：有权限时正常访问

- **对应需求：** FR-015-004
- **Given** 当前登录用户拥有 `monitor:server:list` 权限
- **When** 导航到 `/monitor/admin`
- **Then** 页面正常加载显示 iframe

### TC-015-014：无权限时拒绝访问

- **对应需求：** FR-015-004
- **Given** 当前登录用户没有 `monitor:server:list` 权限
- **When** 导航到 `/monitor/admin`
- **Then** 路由守卫拦截，无法进入该页面（重定向到 401 或无权限提示页）

### TC-015-015：菜单可见性受权限控制

- **对应需求：** FR-015-004
- **Given** 用户没有 `monitor:server:list` 权限
- **When** 查看系统监控菜单
- **Then** "服务监控"菜单项不显示

---

## 五、跨域与安全

### TC-015-016：同域部署时 iframe 正常加载

- **对应需求：** (部署架构)
- **Given** SBA Server 通过 Nginx 反向代理到与前端同域（如 `/sba/*`）
- **When** 导航到服务监控页面
- **Then** iframe 正常加载 SBA 面板，无跨域错误
- **And** SBA 内所有功能正常

### TC-015-017：跨域部署时受限于浏览器安全策略

- **对应需求：** (部署架构)
- **Given** SBA Server 部署在不同域名且未配置允许 iframe 嵌入的响应头
- **When** 导航到服务监控页面
- **Then** iframe 可能被浏览器拦截（取决于 SBA 的 `X-Frame-Options` / `Content-Security-Policy` 响应头）
- **And** Console 显示相关的 CSP 警告

### TC-015-018：iframe sandbox 属性（如果使用）

- **对应需求：** (安全)
- **Given** `<i-frame>` 组件可能设置了 `sandbox` 属性
- **When** 检查 iframe 元素属性
- **Then** sandbox 值应包含 `allow-scripts allow-same-origin allow-forms allow-popups`
- **And** 不应包含 `allow-top-navigation`（防止 iframe 内容劫持父页面导航）

---

## 六、响应式与布局

### TC-015-019：桌面端正常布局

- **对应需求：** FR-015-005
- **Given** 浏览器视口宽度 >= 1200px
- **When** 查看服务监控页面
- **Then** iframe 容器占满内容区域
- **And** 页面边距为 `p-2`（约 8px padding）
- **And** 无水平滚动条（iframe 内部可能滚动）

### TC-015-020：移动端正常布局

- **对应需求：** FR-015-005
- **Given** 浏览器视口宽度 < 768px（移动端）
- **When** 查看服务监控页面
- **Then** iframe 容器占满内容区域（宽度自适应）
- **And** 页面边距保持 `p-2`
- **And** SBA 面板在 iframe 内可能显示为移动端视图（取决于 SBA 自身响应式支持）

---

## 七、边界情况

### TC-015-021：SBA Server 不可达

- **对应需求：** FR-015-001
- **Given** SBA Server 未启动或 URL 配置错误
- **When** 导航到服务监控页面
- **Then** iframe 显示浏览器默认的"无法连接"错误页
- **And** 父页面本身不崩溃

### TC-015-022：SBA Server 响应缓慢

- **对应需求：** FR-015-001
- **Given** SBA Server 响应时间 > 10 秒
- **When** 导航到服务监控页面
- **Then** iframe 显示加载中状态（白屏或 SBA loading）
- **And** 父页面不受影响，用户可正常切换导航离开

### TC-015-023：导航离开后再返回

- **对应需求：** (keep-alive 行为)
- **Given** 服务监控页面已加载，SBA 面板已显示
- **When** 切换到其他页面，再点击"服务监控"菜单返回
- **Then** iframe 是否保留之前的状态取决于 Vue Router 的 keep-alive 配置
- **And** 如果未 keep-alive，iframe 重新加载 SBA 首页
- **And** 如果 keep-alive，iframe 保留之前浏览的 SBA 子页面状态

### TC-015-024：URL 包含特殊字符

- **对应需求：** FR-015-001
- **Given** `VITE_APP_MONITOR_ADMIN = "http://host:9090/wallboard?token=abc&locale=zh"`
- **When** 导航到服务监控页面
- **Then** iframe src 完整包含查询参数
- **And** SBA 面板正常接收参数

### TC-015-025：多个 iframe 页面共存（多标签页）

- **对应需求：** (浏览器行为)
- **Given** 用户在一个浏览器标签页中打开服务监控
- **When** 用户在另一个标签页中打开同一系统的其他页面
- **Then** 两个标签页互不影响
- **And** SBA 面板在各自的 iframe 中独立运行
