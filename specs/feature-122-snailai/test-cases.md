# feature-122-snailai - 测试用例 (test-cases.md)

**模块编号：** feature-122
**模块名称：** SnailAI 控制台 (SnailAI Admin Console)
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
| SnailAI 后端 | SnailAI Admin Server 正常运行，URL 已配置 |
| RuoYi-Vue-Plus 后端 | 正常运行，SnailAI 菜单已配置并授权 |
| 测试账号 | 拥有 SnailAI 菜单访问权限的管理员账号 |

---

## 一、页面加载与 iframe 渲染

### TC-SNAILAI-001：通过菜单导航进入

- **对应需求：** FR-SNAILAI-001
- **Given** 管理员已登录
- **When** 点击"系统监控" → "SnailAI"
- **Then** 路由切换到 `/monitor/snailai`
- **And** 页面容器渲染为 `iframe-page` 布局

### TC-SNAILAI-002：loading 遮罩

- **对应需求：** FR-SNAILAI-002
- **Given** SnailAI 页面已进入
- **When** iframe 开始加载 SnailAI 控制台
- **Then** 显示 v-loading 遮罩层
- **And** 约 300ms 后 loading 消失

### TC-SNAILAI-003：SnailAI 控制台正常加载

- **对应需求：** FR-SNAILAI-001
- **Given** SnailAI 后端正常，URL 配置正确
- **When** loading 消失后
- **Then** iframe 内显示 SnailAI 管理控制台界面
- **And** iframe 高度填满可用垂直空间

### TC-SNAILAI-004：SnailAI 服务不可达

- **Given** SnailAI 后端未启动
- **When** 进入 SnailAI 页面
- **Then** loading 在 300ms 后消失
- **And** iframe 内显示浏览器连接错误页
- **And** 主应用其他功能不受影响

### TC-SNAILAI-005：URL 地址为空

- **对应需求：** FR-SNAILAI-005
- **Given** `VITE_APP_SNAILAI_ADMIN` 未配置或为空
- **When** 进入 SnailAI 页面
- **Then** iframe src 为空
- **And** iframe 显示空白页
- **And** 主应用不崩溃

---

## 二、环境配置

### TC-SNAILAI-006：开发环境 URL

- **对应需求：** FR-SNAILAI-005
- **Given** `.env.development` 中 `VITE_APP_SNAILAI_ADMIN=http://localhost:8900/snail-ai`
- **When** `pnpm dev` 启动后进入页面
- **Then** iframe 加载 `http://localhost:8900/snail-ai`

### TC-SNAILAI-007：生产环境 URL

- **对应需求：** FR-SNAILAI-005
- **Given** `.env.production` 中配置了生产地址
- **When** `pnpm build:prod` 构建后部署
- **Then** iframe 加载对应生产地址

### TC-SNAILAI-008：TS 类型检查

- **对应需求：** FR-SNAILAI-006
- **Given** `env.d.ts` 中声明了类型
- **When** 运行 `vue-tsc --noEmit`
- **Then** `import.meta.env.VITE_APP_SNAILAI_ADMIN` 不产生类型错误

---

## 三、窗口 resize 适配

### TC-SNAILAI-009：窗口放大

- **对应需求：** FR-SNAILAI-003
- **Given** SnailAI 页面已加载
- **When** 放大浏览器窗口
- **Then** iframe 高度自动增长（`clientHeight - 94.5px`）

### TC-SNAILAI-010：窗口缩小

- **对应需求：** FR-SNAILAI-003
- **When** 缩小浏览器窗口
- **Then** iframe 高度自动减小

### TC-SNAILAI-011：全屏切换

- **对应需求：** FR-SNAILAI-003
- **When** 按 F11 进入/退出全屏
- **Then** iframe 高度正确适配

---

## 四、多标签页交互

### TC-SNAILAI-012：切换标签页后返回

- **Given** SnailAI 标签页已打开
- **When** 切换到其他标签页再切回
- **Then** iframe 内 SnailAI 控制台保持之前状态
- **And** SnailAI Session 保持有效

### TC-SNAILAI-013：关闭标签页

- **Given** SnailAI 标签页已打开
- **When** 点击关闭按钮
- **Then** 标签页关闭，iframe 销毁
- **And** tagsView store 中移除该视图

---

## 五、样式与布局

### TC-SNAILAI-014：容器样式

- **对应需求：** FR-SNAILAI-004
- **Given** SnailAI 页面已加载
- **When** 检查 `.iframe-page__inner` 容器
- **Then** `border-radius: 14px` 圆角
- **And** 背景色 `var(--app-surface-bg)`
- **And** 阴影 `var(--app-shadow-sm)`
- **And** `overflow: hidden`

### TC-SNAILAI-015：与同模式页面样式一致

- **对应需求：** FR-SNAILAI-004
- **When** 对比 SnailAI、SnailJob、服务监控页面
- **Then** 三个页面使用相同的 CSS 规则和布局结构

### TC-SNAILAI-016：深色模式兼容

- **Given** 切换到深色模式
- **When** 进入 SnailAI 页面
- **Then** 容器样式自动适配深色主题

---

## 六、异常与边界

### TC-SNAILAI-017：并发多个 iframe

- **Given** 同时打开 SnailAI、SnailJob、服务监控
- **Then** 三个 iframe 独立运行，互不影响

### TC-SNAILAI-018：页面刷新

- **Given** 在 SnailAI 页面中
- **When** 按 F5 刷新
- **Then** 页面重新初始化，iframe 重新加载

### TC-SNAILAI-019：浏览器后退/前进

- **When** 点击浏览器后退
- **Then** 回到上一页
- **When** 点击前进
- **Then** 重新打开 SnailAI 页面

### TC-SNAILAI-020：网络恢复

- **Given** SnailAI 控制台正常显示
- **When** 短暂断网后恢复
- **Then** iframe 内 SnailAI 可能显示错误提示（由 SnailAI 前端处理）

---

## 七、测试结果汇总

| 用例编号 | 用例名称 | 结果 | 备注 |
|---------|---------|------|------|
| TC-SNAILAI-001 | 通过菜单导航进入 | 待测试 | |
| TC-SNAILAI-002 | loading 遮罩 | 待测试 | |
| TC-SNAILAI-003 | SnailAI 控制台正常加载 | 待测试 | |
| TC-SNAILAI-004 | SnailAI 服务不可达 | 待测试 | |
| TC-SNAILAI-005 | URL 地址为空 | 待测试 | |
| TC-SNAILAI-006 | 开发环境 URL | 待测试 | |
| TC-SNAILAI-007 | 生产环境 URL | 待测试 | |
| TC-SNAILAI-008 | TS 类型检查 | 待测试 | |
| TC-SNAILAI-009 | 窗口放大 | 待测试 | |
| TC-SNAILAI-010 | 窗口缩小 | 待测试 | |
| TC-SNAILAI-011 | 全屏切换 | 待测试 | |
| TC-SNAILAI-012 | 切换标签页后返回 | 待测试 | |
| TC-SNAILAI-013 | 关闭标签页 | 待测试 | |
| TC-SNAILAI-014 | 容器样式 | 待测试 | |
| TC-SNAILAI-015 | 与同模式页面样式一致 | 待测试 | |
| TC-SNAILAI-016 | 深色模式兼容 | 待测试 | |
| TC-SNAILAI-017 | 并发多个 iframe | 待测试 | |
| TC-SNAILAI-018 | 页面刷新 | 待测试 | |
| TC-SNAILAI-019 | 浏览器后退/前进 | 待测试 | |
| TC-SNAILAI-020 | 网络恢复 | 待测试 | |

**总计：** 20 个测试用例

---

**文档状态：** ✅ 完成
