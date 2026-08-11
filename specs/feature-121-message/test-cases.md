# feature-121-message - 测试用例 (test-cases.md)

**模块编号：** feature-121
**模块名称：** 统一消息推送 (Message Push)
**版本：** 6.0.0 (plus-ui)
**最后更新：** 2026-08-10
**测试方式：** 手动功能测试 + 浏览器 DevTools 调试
**对应规格：** [spec.md](./spec.md)
**对应方案：** [plan.md](./plan.md)

---

## 测试环境说明

| 项目 | 要求 |
|------|------|
| 浏览器 | Chrome >= 87（推荐使用 DevTools Network/Application 面板） |
| 后端服务 | RuoYi-Vue-Plus 后端正常运行，SSE/WebSocket 端点可用 |
| 环境变量 | `VITE_APP_MESSAGE_ENABLED=true`，`VITE_APP_MESSAGE_TRANSPORT=sse`（默认） |
| 测试工具 | 浏览器 DevTools → Network 面板查看 SSE/WS 连接；Application → Local Storage 查看已读缓存 |

---

## 一、推送连接建立

### TC-MSG-001：SSE 连接建立（默认）

- **对应需求：** FR-MSG-001, FR-MSG-006
- **Given** 环境变量 `VITE_APP_MESSAGE_TRANSPORT=sse`（默认），`VITE_APP_MESSAGE_ENABLED=true`
- **When** 用户登录
- **Then** 建立 SSE 连接到 `/resource/message`
- **And** 通过 DevTools Network 面板可以看到 EventStream 类型的请求
- **And** Authorization Bearer Token 在 URL query string 中传递
- **And** clientid 参数在 URL 中

### TC-MSG-002：WebSocket 连接建立

- **对应需求：** FR-MSG-002, FR-MSG-007, FR-MSG-008
- **Given** 环境变量 `VITE_APP_MESSAGE_TRANSPORT=websocket`
- **When** 用户登录
- **Then** 建立 WebSocket 连接
- **And** 通过 DevTools Network → WS 面板可以看到 WebSocket 连接
- **And** 每 10 秒发送心跳 "ping"
- **And** 服务端返回 "pong" 后连接保持

### TC-MSG-003：关闭推送开关

- **对应需求：** FR-MSG-003
- **Given** 环境变量 `VITE_APP_MESSAGE_ENABLED=false`
- **When** 用户登录
- **Then** 不建立 SSE/WebSocket 连接
- **And** initMessageBox 调用 clearNotice() 清空 Store
- **And** DevTools Network 面板无 SSE/WS 连接

### TC-MSG-004：自定义推送路径

- **对应需求：** FR-MSG-004
- **Given** 环境变量 `VITE_APP_MESSAGE_PATH=/custom/message`
- **When** 用户登录
- **Then** SSE/WebSocket 连接到 `/custom/message` 路径

---

## 二、消息接收与解析

### TC-MSG-005：接收 JSON 格式消息

- **对应需求：** FR-MSG-009
- **Given** SSE/WebSocket 连接已建立
- **When** 后端推送 JSON 消息 `{"messageId":1,"type":"message","source":"backend","message":"测试消息"}`
- **Then** parsePushMessage 解析成功
- **And** `PushMessagePayload` 各字段正确映射
- **And** ElNotification 弹出桌面通知

### TC-MSG-006：接收非 JSON 字符串

- **对应需求：** FR-MSG-013
- **Given** SSE/WebSocket 连接已建立
- **When** 后端推送非 JSON 纯文本字符串
- **Then** parsePushMessage catch 分支触发
- **And** 原始字符串作为 `message` 字段
- **And** 使用默认 type='message', source='backend'
- **And** 不抛出异常，应用正常运行

### TC-MSG-007：消息类型过滤

- **对应需求：** FR-MSG-010, FR-MSG-012
- **Given** SSE/WebSocket 连接已建立
- **When** 后端推送 type=llm 消息（AI 聊天消息）
- **Then** shouldAppendNotice 返回 false
- **And** 不进入消息中心（不调用 appendNotice）
- **Given** 推送 type=custom 消息
- **Then** 同样不进入消息中心

### TC-MSG-008：notice 类型消息

- **对应需求：** FR-MSG-010, FR-MSG-012
- **Given** SSE/WebSocket 连接已建立
- **When** 后端推送 type=notice 消息
- **Then** shouldAppendNotice 返回 true
- **And** 消息归类为 notice 分组
- **And** 标题为"通知公告消息"

---

## 三、消息去重与更新

### TC-MSG-009：相同 messageId 更新而非新增

- **对应需求：** FR-MSG-019
- **Given** 消息列表中已有 messageId=200 的消息
- **When** 后端再次推送 messageId=200 但内容更新的消息
- **Then** addNotice 中查找已有消息成功
- **And** 原地更新该消息的字段（`...state.notices[index], ...notice`）
- **And** notices 数组长度不变
- **And** 排序更新（sortNotices）

### TC-MSG-010：无 messageId 时使用组合键去重

- **对应需求：** FR-MSG-019
- **Given** 推送的消息不含 messageId 字段
- **When** 多次推送相同的 type+source+timestamp+message 组合
- **Then** buildNoticeKey 使用组合键 `type:source:timestamp:message`
- **And** 相同组合键的消息视为同一条，执行更新而非新增

---

## 四、已读状态管理

### TC-MSG-011：标记单条已读

- **对应需求：** FR-MSG-022, FR-MSG-025
- **Given** 消息列表中有未读消息
- **When** 调用 markRead(messageId=100)
- **Then** Store 中该消息的 `read` 变为 true
- **And** localStorage 中 `message_read_ids:{userId}` 包含 "100"

### TC-MSG-012：批量标记已读

- **对应需求：** FR-MSG-023
- **Given** 消息列表中有多条未读消息
- **When** 调用 markReadBatch([100, 101, 102])
- **Then** 这三条消息的 `read` 均变为 true
- **And** localStorage 已读列表包含这三个 ID

### TC-MSG-013：一键全部已读

- **对应需求：** FR-MSG-024
- **Given** 消息列表中有多条未读消息
- **When** 调用 readAll()
- **Then** 所有消息 `read` 变为 true
- **And** localStorage 已读列表包含所有消息 ID
- **And** unreadCount 变为 0

### TC-MSG-014：已读状态跨会话持久化

- **对应需求：** FR-MSG-025
- **Given** 用户标记了某些消息已读
- **When** 刷新页面或关闭浏览器后重新登录
- **Then** initMessageBox 拉取历史消息时调用 isMessageRead
- **And** 之前标记已读的消息 `read` 为 true
- **And** 之前未读的消息 `read` 为 false

### TC-MSG-015：已读列表限制 300 条

- **对应需求：** FR-MSG-026
- **Given** localStorage 中已读 ID 列表超过 300 条
- **When** 标记新消息已读
- **Then** normalizeIds 将列表截断为最新 300 条
- **And** 旧 ID 被移除，新 ID 保留

### TC-MSG-016：不同用户已读状态隔离

- **对应需求：** FR-MSG-025
- **Given** 用户 A（userId=1）标记消息 100 已读
- **When** 切换为用户 B（userId=2）登录
- **Then** 用户 B 读取消息 100 时 `isMessageRead` 返回 false
- **And** localStorage 中 key 为 `message_read_ids:2`

---

## 五、历史消息拉取

### TC-MSG-017：登录后拉取历史消息

- **对应需求：** FR-MSG-028, FR-MSG-029, FR-MSG-030
- **Given** 用户登录成功
- **When** initMessageBox 被调用
- **Then** 调用 GET /resource/message/box
- **And** 响应数据包含 systemList、noticeList、workflowList 三个数组
- **And** 三个数组合并后通过 toNoticeItem 转换
- **And** setNotices 设置到 Store
- **And** 消息按时间戳降序排列

### TC-MSG-018：getMessageBox 失败

- **Given** 后端 API 返回错误
- **When** initMessageBox 调用失败
- **Then** 不阻塞推送连接初始化
- **And** Store 保持为空或旧数据

---

## 六、桌面通知

### TC-MSG-019：收到消息弹出通知

- **对应需求：** FR-MSG-014, FR-MSG-015
- **Given** SSE/WebSocket 连接已建立
- **When** 后端推送一条 system 类型消息
- **Then** 桌面右下角弹出 ElNotification
- **And** 标题为"系统消息"
- **And** 内容为消息正文
- **And** type 为 'success'（绿色图标）
- **And** 3 秒后自动关闭

### TC-MSG-020：通知公告弹窗

- **对应需求：** FR-MSG-017
- **Given** SSE/WebSocket 连接已建立
- **When** 后端推送 notice 类型消息
- **Then** 弹窗标题为"通知公告消息"

### TC-MSG-021：工作流消息弹窗

- **对应需求：** FR-MSG-017
- **Given** SSE/WebSocket 连接已建立
- **When** 后端推送 workflow 来源消息
- **Then** 弹窗标题为"工作流消息"

---

## 七、特殊消息处理

### TC-MSG-022：收到 kicked 消息

- **对应需求：** FR-MSG-031
- **Given** SSE/WebSocket 连接已建立
- **When** 后端推送字符串 "kicked"（非 JSON）
- **Then** pushKicked 设为 true
- **And** closePush() 关闭连接
- **And** 不弹通知弹窗

### TC-MSG-023：被踢后页面恢复时重连

- **对应需求：** FR-MSG-032
- **Given** pushKicked=true，用户重新登录有 Token
- **When** 页面获得焦点（focus 事件）或从隐藏变为可见（visibilitychange 事件）
- **Then** 300ms 延迟后调用 initMessageBox 拉取历史消息，再调用 initPush 恢复连接
- **And** pushKicked 状态重置

### TC-MSG-024：被踢后页面不可见时不重连

- **对应需求：** FR-MSG-032
- **Given** pushKicked=true，但页面不可见（document.visibilityState !== 'visible'）
- **When** visibilitychange 或 focus 事件触发
- **Then** resumePushIfNeeded 提前 return，不执行重连

---

## 八、Store 状态管理

### TC-MSG-025：未读计数

- **对应需求：** FR-MSG-020
- **Given** Store 中有 3 条未读 + 2 条已读消息
- **When** 读取 `useNoticeStore().unreadCount`
- **Then** 返回 3

### TC-MSG-026：清空消息

- **Given** Store 中有多条消息
- **When** 调用 clearNotice()
- **Then** notices 数组为空

### TC-MSG-027：消息排序

- **对应需求：** FR-MSG-021
- **Given** Store 中有不同时间戳的消息
- **When** 消息列表被设置或更新
- **Then** 消息按时间戳降序排列（最新在前）

---

## 九、异常与边界场景

### TC-MSG-028：SSE 重连达到上限

- **对应需求：** FR-MSG-006
- **Given** 后端推送端点持续不可用
- **When** SSE 尝试重连 5 次后
- **Then** autoReconnect.onFailed 触发
- **And** console.warn 输出日志
- **And** 停止继续重连

### TC-MSG-029：WebSocket 重连达到上限

- **对应需求：** FR-MSG-007
- **Given** WebSocket 端点持续不可用
- **When** WebSocket 尝试重连 3 次后
- **Then** autoReconnect.onFailed 触发
- **And** console.warn 输出日志

### TC-MSG-030：页面刷新后重新建立连接

- **Given** 页面已加载，连接正常
- **When** 按 F5 刷新
- **Then** 旧连接关闭
- **And** 应用重新初始化，重新建立推送连接
- **And** 重新拉取历史消息

### TC-MSG-031：网络断开后恢复（online 事件）

- **对应需求：** FR-MSG-033
- **Given** 网络已断开
- **When** 网络恢复（online 事件触发）
- **Then** 如果 pushKicked=true，触发 resumePushIfNeeded
- **And** 恢复推送连接

### TC-MSG-032：多标签页连接

- **Given** 同一用户在两个浏览器标签页登录
- **When** 后端推送消息
- **Then** 两个标签页均收到消息（各自独立的 SSE/WS 连接）
- **And** 各自独立的 ElNotification 弹窗
- **And** 已读状态共享（共享同一个 localStorage key）

---

## 十、测试结果汇总

| 用例编号 | 用例名称 | 结果 | 备注 |
|---------|---------|------|------|
| TC-MSG-001 | SSE 连接建立（默认） | 待测试 | |
| TC-MSG-002 | WebSocket 连接建立 | 待测试 | |
| TC-MSG-003 | 关闭推送开关 | 待测试 | |
| TC-MSG-004 | 自定义推送路径 | 待测试 | |
| TC-MSG-005 | 接收 JSON 格式消息 | 待测试 | |
| TC-MSG-006 | 接收非 JSON 字符串 | 待测试 | |
| TC-MSG-007 | 消息类型过滤 | 待测试 | |
| TC-MSG-008 | notice 类型消息 | 待测试 | |
| TC-MSG-009 | 相同 messageId 更新而非新增 | 待测试 | |
| TC-MSG-010 | 无 messageId 时使用组合键去重 | 待测试 | |
| TC-MSG-011 | 标记单条已读 | 待测试 | |
| TC-MSG-012 | 批量标记已读 | 待测试 | |
| TC-MSG-013 | 一键全部已读 | 待测试 | |
| TC-MSG-014 | 已读状态跨会话持久化 | 待测试 | |
| TC-MSG-015 | 已读列表限制 300 条 | 待测试 | |
| TC-MSG-016 | 不同用户已读状态隔离 | 待测试 | |
| TC-MSG-017 | 登录后拉取历史消息 | 待测试 | |
| TC-MSG-018 | getMessageBox 失败 | 待测试 | |
| TC-MSG-019 | 收到消息弹出通知 | 待测试 | |
| TC-MSG-020 | 通知公告弹窗 | 待测试 | |
| TC-MSG-021 | 工作流消息弹窗 | 待测试 | |
| TC-MSG-022 | 收到 kicked 消息 | 待测试 | |
| TC-MSG-023 | 被踢后页面恢复时重连 | 待测试 | |
| TC-MSG-024 | 被踢后页面不可见时不重连 | 待测试 | |
| TC-MSG-025 | 未读计数 | 待测试 | |
| TC-MSG-026 | 清空消息 | 待测试 | |
| TC-MSG-027 | 消息排序 | 待测试 | |
| TC-MSG-028 | SSE 重连达到上限 | 待测试 | |
| TC-MSG-029 | WebSocket 重连达到上限 | 待测试 | |
| TC-MSG-030 | 页面刷新后重新建立连接 | 待测试 | |
| TC-MSG-031 | 网络断开后恢复（online 事件） | 待测试 | |
| TC-MSG-032 | 多标签页连接 | 待测试 | |

**总计：** 32 个测试用例

---

**文档状态：** ✅ 完成
