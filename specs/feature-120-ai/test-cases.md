# feature-120-ai - 测试用例 (test-cases.md)

**模块编号：** feature-120
**模块名称：** AI 智能模块 (AI Chat)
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
| 屏幕分辨率 | >= 1280px（桌面）/ <= 768px（移动端测试） |
| SnailAI 后端 | SnailAI Chat Server 正常运行 |
| RuoYi-Vue-Plus 后端 | 正常运行，AI 聊天菜单已配置并授权 |
| 测试账号 | 拥有 AI 聊天菜单访问权限的账号 |

---

## 一、页面加载与认证

### TC-AI-001：正常加载 AI 聊天页面

- **对应需求：** FR-AI-001, FR-AI-005, FR-AI-006
- **Given** 用户已登录，Token 有效，SnailAI 后端正常
- **When** 点击"AI 智能" → "AI 聊天"
- **Then** 页面初始显示 v-loading 遮罩
- **And** 调用 POST /snail-ai/user/register
- **And** 返回 `SnailOpenApiUser`（含 openId）
- **And** loading 消失，iframe 加载 SnailAI 聊天界面
- **And** iframe src 格式为 `{baseUrl}/snail-chat/?openId={id}&trustedCredential={token}`

### TC-AI-002：Token 不存在

- **对应需求：** FR-AI-003
- **Given** 用户登录态已过期或 Token 被清除
- **When** 进入 AI 聊天页面
- **Then** getToken() 返回 null/空
- **And** 不发起 registerCurrentSnailUser() 请求
- **And** loading 消失
- **And** 显示 el-empty 组件
- **And** 描述文字为"登录凭证不存在，请重新登录后再试"
- **And** "重新加载"按钮可见

### TC-AI-003：注册 API 调用失败

- **对应需求：** FR-AI-013, FR-AI-015
- **Given** SnailAI 后端不可用或网络异常
- **When** 进入 AI 聊天页面
- **Then** registerCurrentSnailUser() 请求失败
- **And** loading 消失
- **And** 显示 el-empty 组件
- **And** 描述文字为"加载 AI 聊天失败，请稍后重试"
- **And** "重新加载"按钮可见

### TC-AI-004：注册成功但 openId 为空

- **对应需求：** FR-AI-014
- **Given** registerCurrentSnailUser() 返回 200 但 `data.openId` 为空/null/undefined
- **When** 进入 AI 聊天页面
- **Then** 判断 `!user?.openId` 为 true
- **And** 不构建 chat URL
- **And** 显示 el-empty 组件
- **And** 描述文字为"获取 AI 用户身份失败"

### TC-AI-005：loading 在所有路径中正确关闭

- **对应需求：** FR-AI-016
- **Given** 模拟 Token 缺失、API 失败、openId 为空三种场景
- **When** 每种场景下进入 AI 聊天页面
- **Then** loading 状态最终均为 false（通过 finally 块保证）
- **And** v-loading 遮罩在所有场景下均消失

---

## 二、iframe 渲染与交互

### TC-AI-006：iframe 正确渲染 SnailAI 聊天界面

- **对应需求：** FR-AI-005
- **Given** chatUrl 已正确构建
- **When** AI 聊天页面加载完成
- **Then** iframe 元素在 DOM 中渲染
- **And** iframe src 属性为正确的 chatUrl
- **And** iframe 内加载 SnailAI 的聊天界面

### TC-AI-007：iframe 剪贴板权限

- **对应需求：** FR-AI-008
- **Given** AI 聊天页面已加载
- **When** 检查 iframe 元素的属性
- **Then** `allow` 属性值为 `"clipboard-read; clipboard-write"`
- **And** 用户在 SnailAI 聊天界面中可以使用复制粘贴功能

### TC-AI-008：iframe 全屏填充

- **对应需求：** FR-AI-012
- **Given** AI 聊天页面已加载
- **When** 检查 iframe 元素的样式
- **Then** `width: 100%; height: 100%`
- **And** `border: 0`（无边框）
- **And** `display: block`

### TC-AI-009：el-empty 状态下无 iframe

- **对应需求：** FR-AI-007
- **Given** chatUrl 为空（错误状态）
- **When** 检查页面 DOM
- **Then** iframe 元素不存在（v-if="chatUrl" 条件不满足）
- **And** el-empty 组件可见

---

## 三、重新加载重试

### TC-AI-010：点击"重新加载"按钮

- **对应需求：** FR-AI-015
- **Given** 页面处于错误状态（loadError 非空），"重新加载"按钮可见
- **When** 点击"重新加载"按钮
- **Then** 重新执行 loadChat() 函数
- **And** loading 重新启动（v-loading 遮罩显示）
- **And** 重新调用 getToken() 和 registerCurrentSnailUser()
- **Given** 第二次调用成功
- **Then** iframe 正确加载

### TC-AI-011：重新加载再次失败

- **对应需求：** FR-AI-015
- **Given** SnailAI 后端持续不可用
- **When** 点击"重新加载"按钮
- **Then** 再次失败后仍显示错误提示
- **And** "重新加载"按钮仍然可见，允许继续重试

### TC-AI-012：错误清除后重试成功

- **对应需求：** FR-AI-015, FR-AI-016
- **Given** 首次加载失败（如网络断开）
- **When** 网络恢复后点击"重新加载"
- **Then** loadError 在 try 块开头被清空（`loadError.value = ''`）
- **And** 成功后错误提示消失，iframe 正常显示

---

## 四、样式与响应式

### TC-AI-013：桌面端高度适配

- **对应需求：** FR-AI-009
- **Given** 桌面浏览器宽度 > 768px
- **When** 进入 AI 聊天页面
- **Then** `.ai-chat-page` 容器高度为 `calc(100vh - 123px)`
- **And** iframe 填充整个容器，无额外空白

### TC-AI-014：移动端高度适配

- **对应需求：** FR-AI-010
- **Given** 浏览器视口宽度 ≤ 768px（或使用 Chrome DevTools 模拟移动设备）
- **When** 进入 AI 聊天页面
- **Then** `.ai-chat-page` 容器高度为 `calc(100vh - 88px)`
- **And** 页面在移动端布局正常

### TC-AI-015：容器样式

- **对应需求：** FR-AI-011
- **Given** AI 聊天页面已加载
- **When** 检查 `.ai-chat-page` 容器样式
- **Then** 背景色为 `var(--el-bg-color-page)`
- **And** 圆角为 `var(--app-radius-base)`
- **And** `overflow: hidden`
- **And** `min-height: 0`

### TC-AI-016：深色模式兼容

- **Given** 系统主题切换为深色模式
- **When** 进入 AI 聊天页面
- **Then** 容器背景色通过 CSS 变量自动适配深色主题
- **And** 视觉观感正常

---

## 五、异常与边界场景

### TC-AI-017：超时加载

- **Given** SnailAI 后端响应极慢
- **When** registerCurrentSnailUser() 请求未在 Axios 超时时间内返回
- **Then** Axios 超时处理触发，进入 catch 分支
- **And** 显示"加载 AI 聊天失败"错误提示

### TC-AI-018：Token 过期后重试

- **Given** Token 已过期
- **When** 进入 AI 聊天页面
- **Then** 显示"登录凭证不存在"（getToken 可能返回过期 Token 或空）
- **When** 用户重新登录后再次进入
- **Then** 正常加载

### TC-AI-019：页面刷新

- **Given** AI 聊天页面已加载
- **When** 按 F5 刷新页面
- **Then** loadChat() 重新执行（onMounted 触发）
- **And** 重新调用 registerCurrentSnailUser()
- **And** iframe 重新加载（可能回到 SnailAI 首页）

---

## 六、测试结果汇总

| 用例编号 | 用例名称 | 结果 | 备注 |
|---------|---------|------|------|
| TC-AI-001 | 正常加载 AI 聊天页面 | 待测试 | |
| TC-AI-002 | Token 不存在 | 待测试 | |
| TC-AI-003 | 注册 API 调用失败 | 待测试 | |
| TC-AI-004 | 注册成功但 openId 为空 | 待测试 | |
| TC-AI-005 | loading 在所有路径中正确关闭 | 待测试 | |
| TC-AI-006 | iframe 正确渲染 SnailAI 聊天界面 | 待测试 | |
| TC-AI-007 | iframe 剪贴板权限 | 待测试 | |
| TC-AI-008 | iframe 全屏填充 | 待测试 | |
| TC-AI-009 | el-empty 状态下无 iframe | 待测试 | |
| TC-AI-010 | 点击"重新加载"按钮 | 待测试 | |
| TC-AI-011 | 重新加载再次失败 | 待测试 | |
| TC-AI-012 | 错误清除后重试成功 | 待测试 | |
| TC-AI-013 | 桌面端高度适配 | 待测试 | |
| TC-AI-014 | 移动端高度适配 | 待测试 | |
| TC-AI-015 | 容器样式 | 待测试 | |
| TC-AI-016 | 深色模式兼容 | 待测试 | |
| TC-AI-017 | 超时加载 | 待测试 | |
| TC-AI-018 | Token 过期后重试 | 待测试 | |
| TC-AI-019 | 页面刷新 | 待测试 | |

**总计：** 19 个测试用例

---

**文档状态：** ✅ 完成
