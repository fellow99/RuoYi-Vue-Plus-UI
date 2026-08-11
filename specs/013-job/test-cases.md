# 013-定时任务 - 测试用例 (test-cases.md)

**模块编号：** 013
**模块名称：** 定时任务 (Job / SnailJob)
**版本：** 6.0.0 (plus-ui)
**最后更新：** 2026-08-10
**测试方式：** 手动功能测试
**对应规格：** [spec.md](./spec.md)
**对应方案：** [plan.md](./plan.md)

---

## 测试环境说明

| 项目 | 要求 |
|------|------|
| 浏览器 | Chrome >= 87 / Edge >= 88 / Firefox >= 78 |
| 屏幕分辨率 | >= 1280px 宽度（推荐 1920x1080） |
| SnailJob 后端 | SnailJob Admin Server 正常运行，控制台 URL 已配置在环境变量中 |
| RuoYi-Vue-Plus 后端 | 正常运行，菜单中已配置"定时任务"菜单项并赋予测试账号权限 |
| 测试账号 | 拥有定时任务菜单访问权限的管理员账号 |
| 网络条件 | 测试机与 SnailJob 控制台之间网络可达 |

---

## 一、页面加载与 iframe 渲染

### TC-013-001：通过菜单导航进入定时任务页面

- **对应需求：** FR-013-001
- **Given** 管理员已登录，左侧菜单"系统监控"展开
- **When** 点击"定时任务"菜单项
- **Then** 页面路由切换到 `/monitor/snailjob`
- **And** 页面容器渲染为 `iframe-page` 布局
- **And** 内层包裹渲染为 `iframe-page__inner` 容器（圆角 14px、背景色、阴影）
- **And** `<i-frame>` 组件挂载，开始渲染 iframe

### TC-013-002：iframe 加载过程显示 loading 遮罩

- **对应需求：** FR-013-002
- **Given** 定时任务页面已进入
- **When** iframe 开始加载 SnailJob 控制台
- **Then** iframe 容器区域显示 v-loading 遮罩层（Element Plus 默认旋转加载动画）
- **And** 约 300ms 后 loading 遮罩自动消失
- **And** iframe 内容区域可见（SnailJob 控制台或浏览器错误页）

### TC-013-003：SnailJob 控制台正常加载

- **对应需求：** FR-013-001, FR-013-002
- **Given** SnailJob 后端服务正常运行，URL 配置正确
- **When** 定时任务页面加载完成，loading 遮罩消失
- **Then** iframe 内显示 SnailJob 管理控制台的界面
- **And** 如果用户未登录 SnailJob，显示 SnailJob 登录页
- **And** 如果用户已登录 SnailJob（浏览器已有有效 Session），直接显示控制台首页/仪表盘
- **And** iframe 高度填满浏览器可用垂直空间（无纵向多余空白）

### TC-013-004：SnailJob 服务不可达

- **对应需求：** FR-013-001
- **Given** SnailJob 后端服务未启动，或 `VITE_APP_SNAILJOB_ADMIN` 配置了不可达的地址
- **When** 定时任务页面加载完成
- **Then** loading 遮罩在 300ms 后依然自动消失
- **And** iframe 内显示浏览器默认的连接错误提示（如 Chrome 的"无法访问此网站"、ERR_CONNECTION_REFUSED）
- **And** RuoYi-Vue-Plus-UI 主应用其他功能不受影响

### TC-013-005：iframe 无边框、可滚动

- **对应需求：** FR-013-011
- **Given** 定时任务页面已加载
- **When** 观察 iframe 元素的样式
- **Then** iframe 无边框（`frameborder="no"`）
- **And** iframe 设置 `scrolling="auto"`（内容超出时自动显示滚动条）
- **And** iframe 宽度为 100%，高度为 100%

### TC-013-006：SnailJob 地址为空或未定义

- **对应需求：** FR-013-006
- **Given** `.env.*` 文件中未配置 `VITE_APP_SNAILJOB_ADMIN` 或将其设为空字符串
- **When** 管理员进入定时任务页面
- **Then** iframe `src` 属性值为 `undefined` 或空字符串
- **And** iframe 显示空白页（about:blank）
- **And** 主应用不崩溃、不报 JavaScript 错误

---

## 二、环境配置与 URL 切换

### TC-013-007：开发环境 URL 配置

- **对应需求：** FR-013-006, FR-013-008
- **Given** `.env.development` 中配置了 `VITE_APP_SNAILJOB_ADMIN=http://localhost:9000/admin`
- **And** 使用 `pnpm dev` 启动开发服务器
- **When** 进入定时任务页面
- **Then** iframe 加载的 URL 为 `http://localhost:9000/admin`

### TC-013-008：生产环境 URL 配置

- **对应需求：** FR-013-006, FR-013-008
- **Given** `.env.production` 中配置了 `VITE_APP_SNAILJOB_ADMIN=http://snailjob.internal.company.com`
- **And** 使用 `pnpm build:prod` 构建生产产物，部署到生产服务器
- **When** 在生产环境进入定时任务页面
- **Then** iframe 加载的 URL 为 `http://snailjob.internal.company.com`

### TC-013-009：构建产物中 URL 为静态字符串

- **对应需求：** FR-013-006
- **Given** 生产构建产物已生成
- **When** 在构建产物 JS 文件中搜索 `VITE_APP_SNAILJOB_ADMIN`
- **Then** 源代码中的 `import.meta.env.VITE_APP_SNAILJOB_ADMIN` 已被替换为实际的字符串字面量（如 `"http://snailjob.internal.company.com"`）
- **And** 不再包含 `import.meta.env` 引用

### TC-013-010：TypeScript 类型检查通过

- **对应需求：** FR-013-007
- **Given** `src/types/env.d.ts` 中声明了 `VITE_APP_SNAILJOB_ADMIN: string`
- **When** 运行 `vue-tsc --noEmit` 类型检查
- **Then** `index.vue` 中对 `import.meta.env.VITE_APP_SNAILJOB_ADMIN` 的访问不产生类型错误

---

## 三、浏览器窗口 resize 适配

### TC-013-011：窗口放大时 iframe 高度自动增长

- **对应需求：** FR-013-003
- **Given** 定时任务页面已加载，当前浏览器窗口为 1280x720
- **When** 拖拽浏览器窗口边缘，放大到 1920x1080
- **Then** iframe 高度自动增长，保持 `clientHeight - 94.5px` 的计算值
- **And** iframe 底部无多余空白
- **And** iframe 内部的 SnailJob 控制台布局正常

### TC-013-012：窗口缩小时 iframe 高度自动减小

- **对应需求：** FR-013-003
- **Given** 定时任务页面已加载，当前浏览器窗口为 1920x1080
- **When** 拖拽浏览器窗口边缘，缩小到 1024x768
- **Then** iframe 高度自动减小，保持 `clientHeight - 94.5px` 的计算值
- **And** iframe 不溢出可视区域，无多余的浏览器纵向滚动条（iframe 内部可能产生滚动条）

### TC-013-013：浏览器全屏切换

- **对应需求：** FR-013-003
- **Given** 定时任务页面已加载
- **When** 按 F11 进入全屏模式，再按 F11 退出全屏模式
- **Then** 每次切换后 iframe 高度正确适配当前窗口尺寸

### TC-013-014：侧边栏折叠对高度的影响

- **对应需求：** FR-013-003
- **Given** 定时任务页面已加载，左侧菜单栏展开状态
- **When** 点击侧边栏折叠按钮（Logo 区域的 toggle 按钮）
- **Then** iframe 宽度自动适配（100% 宽度），但高度不变（高度仅依赖 `clientHeight`）
- **And** SnailJob 控制台在 iframe 内布局正常

---

## 四、多标签页（tagsView）交互

### TC-013-015：切换标签页后返回

- **对应需求：** FR-013-005
- **Given** 管理员已打开"定时任务"标签页，SnailJob 控制台已加载
- **When** 点击其他菜单项（如"用户管理"），新标签页打开
- **And** 点击"定时任务"标签页切换回来
- **Then** iframe 内 SnailJob 控制台保持之前的操作状态（不重新加载）
- **And** SnailJob 的 Session 保持有效

### TC-013-016：关闭定时任务标签页

- **对应需求：** FR-013-005
- **Given** 定时任务标签页已打开
- **When** 点击标签页右侧的关闭按钮（x）
- **Then** 标签页关闭，iframe 销毁
- **And** tagsView store 中该 iframe 视图被移除（`delIframeView` 调用）
- **And** 剩余的标签页不受影响

### TC-013-017：右键关闭其他/全部标签页

- **对应需求：** FR-013-005
- **Given** 已打开多个标签页（包含定时任务）
- **When** 在非定时任务的标签页上右键 → "关闭其他"
- **Then** 定时任务标签页被关闭，iframe 视图从 store 中移除
- **When** 右键 → "关闭全部"
- **Then** 包括定时任务在内的所有标签页关闭

---

## 五、SnailJob 控制台交互（iframe 内）

### TC-013-018：SnailJob 登录流程

- **对应需求：** FR-013-009
- **Given** 用户未在 SnailJob 控制台登录（浏览器无有效 Session）
- **When** 定时任务页面 iframe 加载完成，显示 SnailJob 登录页
- **And** 在 iframe 内输入 SnailJob 的用户名密码，点击登录
- **Then** SnailJob 控制台正常登录，显示控制台首页
- **And** 登录成功后 SnailJob 的 Session Cookie 设置正常

### TC-013-019：SnailJob 任务管理（CRUD）在 iframe 内正常操作

- **对应需求：** FR-013-001
- **Given** 已在 SnailJob 控制台登录
- **When** 在 iframe 内的 SnailJob 控制台中创建新任务
- **Then** 任务在 SnailJob 中创建成功
- **When** 编辑、删除、启停任务
- **Then** 各项操作在 iframe 内正常完成，UI 及时更新

### TC-013-020：SnailJob 日志查看

- **对应需求：** FR-013-001
- **Given** SnailJob 中有任务执行历史
- **When** 在 iframe 内的 SnailJob 控制台查看任务执行日志
- **Then** 日志列表正常加载，日志详情正常展示
- **And** 支持分页、搜索等日志管理操作

### TC-013-021：SnailJob 执行器管理

- **对应需求：** FR-013-001
- **Given** SnailJob 中已注册执行器
- **When** 在 iframe 内的 SnailJob 控制台查看执行器列表
- **Then** 显示已注册的执行器信息（名称、地址、在线状态）
- **And** 可以查看执行器详情

### TC-013-022：SnailJob Session 过期

- **对应需求：** FR-013-009
- **Given** 已在 SnailJob 登录，但 SnailJob Session 因超时或重启而失效
- **When** 在 iframe 内进行某个操作（如创建任务）
- **Then** SnailJob 控制台返回登录页或提示未登录
- **And** iframe 内重新登录后可继续操作

### TC-013-023：主应用退出登录不影响 SnailJob

- **对应需求：** FR-013-009, NFR-013-004
- **Given** 主应用和 SnailJob 均已登录
- **When** 在主应用中点击退出登录
- **Then** 主应用清除 Token，跳转到登录页
- **And** SnailJob 的 Session Cookie 仍然存在
- **When** 重新登录主应用，再次进入定时任务页面
- **Then** SnailJob 控制台仍然保持登录状态（无需重新登录）

---

## 六、认证与 Token 隔离

### TC-013-024：主应用 Token 未随 iframe 请求发送

- **对应需求：** FR-013-009
- **Given** 主应用已登录，Bearer Token 存在于 Axios 请求拦截器中
- **When** 定时任务页面加载，iframe 向 SnailJob 发送请求
- **Then** 通过浏览器 DevTools Network 面板检查 iframe 发起的请求
- **And** 请求头中不包含 RuoYi-Vue-Plus 的 Authorization Bearer Token
- **And** iframe 请求的 Cookie 中不包含主应用的 JSESSIONID（如果域名不同）

### TC-013-025：不同域名下的 Cookie 隔离

- **对应需求：** FR-013-009, NFR-013-004
- **Given** RuoYi-Vue-Plus 部署在 `app.company.com`，SnailJob 部署在 `snailjob.company.com`（不同子域）
- **When** 在 iframe 内操作 SnailJob 控制台
- **Then** SnailJob 的 Session Cookie 设置在 `snailjob.company.com` 域下
- **And** 主应用的 Cookie 设置在 `app.company.com` 域下
- **And** 两个 Cookie 互不干扰

---

## 七、样式与布局

### TC-013-026：iframe-page 容器样式

- **对应需求：** FR-013-004
- **Given** 定时任务页面已加载
- **When** 检查 `.iframe-page__inner` 容器的样式
- **Then** 容器具有 `overflow: hidden` 样式
- **And** 容器具有 `border-radius: 14px` 圆角
- **And** 容器背景色为 CSS 变量 `var(--app-surface-bg)`
- **And** 容器具有 `box-shadow: var(--app-shadow-sm)` 阴影

### TC-013-027：与同模式页面样式一致性

- **对应需求：** FR-013-004
- **Given** 定时任务页面和 SnailAI 页面和服务监控页面均已加载
- **When** 对比三个页面的容器样式
- **Then** 三个页面使用完全相同的 CSS 规则（`.iframe-page__inner`）
- **And** 三个页面使用相同的布局结构（`div.iframe-page > div.iframe-page__inner > i-frame`）

### TC-013-028：深色模式兼容

- **对应需求：** FR-013-004
- **Given** 系统主题切换为深色模式
- **When** 进入定时任务页面
- **Then** `.iframe-page__inner` 容器的背景色和阴影自动适配深色主题（通过 CSS 变量 `--app-surface-bg` 和 `--app-shadow-sm`）
- **And** 容器样式在深色模式下视觉观感正常

---

## 八、异常与边界场景

### TC-013-029：网络断开后恢复

- **对应需求：** NFR-013-001
- **Given** 定时任务页面已加载，SnailJob 控制台正常显示
- **When** 断开测试机的网络连接，然后在 10 秒后重新连接
- **Then** iframe 内 SnailJob 控制台可能显示"网络错误"提示（由 SnailJob 前端自身处理）
- **And** RuoYi-Vue-Plus-UI 主应用的其他标签页在恢复网络后可正常操作
- **And** 定时任务 iframe 不会导致主应用崩溃

### TC-013-030：SnailJob 返回 500 错误

- **对应需求：** FR-013-001
- **Given** SnailJob 后端发生内部错误，API 返回 HTTP 500
- **When** iframe 内的 SnailJob 控制台发起请求
- **Then** SnailJob 控制台自身显示错误提示（由 SnailJob 前端错误处理机制展示）
- **And** 主应用不做任何错误拦截或提示

### TC-013-031：SnailJob 返回 404 页面

- **对应需求：** FR-013-001
- **Given** `VITE_APP_SNAILJOB_ADMIN` 配置的路径在 SnailJob 服务器上不存在（如拼写错误 `/adimn` 而非 `/admin`）
- **When** 定时任务页面加载
- **Then** iframe 内显示 SnailJob 后端返回的 404 页面（如果有自定义 404 页）或浏览器默认 404 错误

### TC-013-032：并发打开多个 iframe 页面

- **对应需求：** FR-013-001
- **Given** 管理员分别进入"定时任务"、"SnailAI"、"服务监控"三个 iframe 页面
- **When** 三个标签页共存于 tagsView 中
- **Then** 每个 iframe 独立加载各自的外部系统控制台
- **And** 三个 iframe 之间互不影响
- **And** 浏览器内存和性能无明显下降

### TC-013-033：浏览器后退/前进按钮

- **对应需求：** FR-013-001
- **Given** 管理员已在"定时任务"标签页
- **When** 点击浏览器后退按钮
- **Then** 主应用路由回到上一个菜单页面
- **And** 定时任务标签页可能被关闭（取决于路由 history 模式配置）
- **When** 点击浏览器前进按钮
- **Then** 如果定时任务标签页仍在 history 中，重新打开

### TC-013-034：刷新页面后 iframe 状态

- **对应需求：** FR-013-001, FR-013-005
- **Given** 管理员在定时任务页面中，已在 SnailJob 控制台内完成一些操作（如打开某个任务的详情页）
- **When** 按 F5 刷新浏览器页面
- **Then** 主应用重新加载，定时任务页面重新初始化
- **And** iframe 重新加载 SnailJob 控制台（可能回到 SnailJob 首页，取决于 SnailJob 的路由设计）
- **And** SnailJob 的登录状态取决于其 Session 是否仍然有效

---

## 九、测试结果汇总

| 用例编号 | 用例名称 | 结果 | 备注 |
|---------|---------|------|------|
| TC-013-001 | 通过菜单导航进入定时任务页面 | 待测试 | |
| TC-013-002 | iframe 加载过程显示 loading 遮罩 | 待测试 | |
| TC-013-003 | SnailJob 控制台正常加载 | 待测试 | |
| TC-013-004 | SnailJob 服务不可达 | 待测试 | |
| TC-013-005 | iframe 无边框、可滚动 | 待测试 | |
| TC-013-006 | SnailJob 地址为空或未定义 | 待测试 | |
| TC-013-007 | 开发环境 URL 配置 | 待测试 | |
| TC-013-008 | 生产环境 URL 配置 | 待测试 | |
| TC-013-009 | 构建产物中 URL 为静态字符串 | 待测试 | |
| TC-013-010 | TypeScript 类型检查通过 | 待测试 | |
| TC-013-011 | 窗口放大时 iframe 高度自动增长 | 待测试 | |
| TC-013-012 | 窗口缩小时 iframe 高度自动减小 | 待测试 | |
| TC-013-013 | 浏览器全屏切换 | 待测试 | |
| TC-013-014 | 侧边栏折叠对高度的影响 | 待测试 | |
| TC-013-015 | 切换标签页后返回 | 待测试 | |
| TC-013-016 | 关闭定时任务标签页 | 待测试 | |
| TC-013-017 | 右键关闭其他/全部标签页 | 待测试 | |
| TC-013-018 | SnailJob 登录流程 | 待测试 | |
| TC-013-019 | SnailJob 任务管理（CRUD）在 iframe 内正常操作 | 待测试 | |
| TC-013-020 | SnailJob 日志查看 | 待测试 | |
| TC-013-021 | SnailJob 执行器管理 | 待测试 | |
| TC-013-022 | SnailJob Session 过期 | 待测试 | |
| TC-013-023 | 主应用退出登录不影响 SnailJob | 待测试 | |
| TC-013-024 | 主应用 Token 未随 iframe 请求发送 | 待测试 | |
| TC-013-025 | 不同域名下的 Cookie 隔离 | 待测试 | |
| TC-013-026 | iframe-page 容器样式 | 待测试 | |
| TC-013-027 | 与同模式页面样式一致性 | 待测试 | |
| TC-013-028 | 深色模式兼容 | 待测试 | |
| TC-013-029 | 网络断开后恢复 | 待测试 | |
| TC-013-030 | SnailJob 返回 500 错误 | 待测试 | |
| TC-013-031 | SnailJob 返回 404 页面 | 待测试 | |
| TC-013-032 | 并发打开多个 iframe 页面 | 待测试 | |
| TC-013-033 | 浏览器后退/前进按钮 | 待测试 | |
| TC-013-034 | 刷新页面后 iframe 状态 | 待测试 | |

**总计：** 34 个测试用例

---

**文档状态：** ✅ 完成
