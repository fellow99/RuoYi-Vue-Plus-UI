# feature-121-message - 功能规格 (spec.md)

**模块编号：** feature-121
**模块名称：** 统一消息推送 (Message Push)
**所属模块：** 系统管理 (System)
**版本：** 6.0.0 (plus-ui)
**最后更新：** 2026-08-10

---

## 一、模块概述

### 1.1 定位

统一消息推送模块是 RuoYi-Vue-Plus v6 的后台集成模块，负责通过 SSE（Server-Sent Events）或 WebSocket 接收后端实时推送的消息、通知和工作流事件。该模块没有独立的用户可见页面，而是以 Pinia Store 和工具函数的形式，在应用初始化时启动推送连接，将后端推送的消息实时展示为 Element Plus 桌面通知（ElNotification），并存储在 `useNoticeStore` 中供顶部导航栏的消息中心组件消费展示。

模块支持消息历史拉取（MessageBox API）、已读/未读状态管理（基于 localStorage 缓存）、消息去重、分类归组（系统消息 / 通知公告 / 工作流消息），以及被踢下线（kicked）等特殊消息处理。

### 1.2 解决的问题

- 用户需要一个实时的消息推送通道，及时接收系统通知、公告和工单审批等消息
- 消息需要在多个模块间共享（导航栏未读计数、消息列表、桌面通知）
- 页面刷新后需要恢复历史消息和已读状态
- 需要支持可切换的传输协议（SSE / WebSocket）以适应不同的部署环境
- 需要处理连接断开、重连、被踢下线等异常场景

### 1.3 范围

**包含：**
- SSE / WebSocket 连接管理与自动重连
- 实时消息解析（JSON → PushMessagePayload）
- 消息分类（系统消息 / 通知公告 / 工作流消息）
- ElNotification 桌面通知弹窗
- Pinia Store（useNoticeStore）消息存储与未读计数
- 已读状态持久化（localStorage 缓存，按用户 ID 隔离）
- 消息去重（按 messageId 判断）
- 历史消息拉取（getMessageBox API）
- 被踢下线消息处理（kicked → closePush）
- 页面可见性恢复时自动重连
- 环境变量配置（启用开关、传输协议、推送路径）

**不包含：**
- 消息的后端推送逻辑和 SSE/WebSocket 服务端实现
- 消息的数据库存储和管理后台
- 消息模板的定义和编辑 UI
- 推送通道的权限校验（由后端处理）

---

## 二、用户故事

### US-MSG-01：用户实时接收系统通知
作为**已登录用户**，当系统中发生与我相关的事件（如工单审批、角色变更、系统公告）时，我能在桌面右下角看到实时的通知弹窗，并在顶部导航栏的消息图标上看到未读消息数量。

### US-MSG-02：用户查看历史消息
作为**用户**，当我登录系统后，页面应自动拉取我的历史消息列表（包括系统消息、通知公告、工作流消息），并在消息中心中按分类展示，方便我回顾。

### US-MSG-03：用户标记消息已读
作为**用户**，当我阅读了某条消息后，该消息应被标记为已读状态，未读计数相应减少。已读状态应在页面刷新后保持。

### US-MSG-04：运维人员配置推送通道
作为**运维人员**，我可以通过环境变量控制消息推送的开关、传输协议（SSE vs WebSocket）和推送路径，以适应不同的部署环境需求，无需修改前端源代码。

---

## 三、功能需求

### 3.1 推送连接管理

| 编号 | 需求描述 | 来源文件 |
|------|---------|---------|
| FR-MSG-001 | 系统 MUST 在用户登录后自动初始化推送连接（`initPush()`） | `push.ts` 136-149 行 |
| FR-MSG-002 | 系统 MUST 支持通过环境变量 `VITE_APP_MESSAGE_TRANSPORT` 切换传输协议：`sse`（默认）或 `websocket` | `push.ts` 143-148 行 |
| FR-MSG-003 | 系统 MUST 支持通过环境变量 `VITE_APP_MESSAGE_ENABLED` 控制推送整体开关，设为 `false` 时关闭所有推送功能 | `push.ts` 138-139 行 |
| FR-MSG-004 | 系统 MUST 支持通过环境变量 `VITE_APP_MESSAGE_PATH` 配置推送路径，默认为 `/resource/message` | `push.ts` 142 行 |
| FR-MSG-005 | 系统 MUST 支持通过环境变量 `VITE_APP_CLIENT_ID` 标识当前客户端 | `push.ts` 79 行 |
| FR-MSG-006 | SSE 连接 MUST 支持自动重连，最多重试 5 次，延迟 5 秒 | `push.ts` 89-94 行 |
| FR-MSG-007 | WebSocket 连接 MUST 支持自动重连，最多重试 3 次，延迟 1 秒 | `push.ts` 114-118 行 |
| FR-MSG-008 | WebSocket 连接 MUST 支持心跳检测（每 10 秒发送 "ping"，2 秒超时判断 pong） | `push.ts` 121-125 行 |

### 3.2 消息接收与解析

| 编号 | 需求描述 | 来源文件 |
|------|---------|---------|
| FR-MSG-009 | 系统 MUST 在收到推送消息时，通过 `parsePushMessage()` 解析 JSON 字符串为 `PushMessagePayload` 对象 | `push.ts` 22, `push-message.ts` 34-57 行 |
| FR-MSG-010 | 系统 MUST 支持以下消息类型：`message`（系统消息）、`notice`（通知公告）、`llm`（AI 消息）、`custom`（自定义消息） | `push-message.ts` 1-6 行 |
| FR-MSG-011 | 系统 MUST 支持以下消息来源：`backend`（后端）、`notice`（通知公告）、`workflow`（工作流）、`llm`（AI）、`client`（客户端） | `push-message.ts` 8-14 行 |
| FR-MSG-012 | 系统 MUST 仅处理类型为 `message` 或 `notice` 的消息追加到消息中心（通过 `shouldAppendNotice` 过滤） | `push-message.ts` 32, 59-61 行 |
| FR-MSG-013 | 系统 MUST 在 JSON 解析失败时，将原始字符串作为 `message` 字段，使用默认类型和来源 | `push-message.ts` 46-56 行 |

### 3.3 桌面通知

| 编号 | 需求描述 | 来源文件 |
|------|---------|---------|
| FR-MSG-014 | 系统 MUST 在收到符合条件的推送消息时，通过 `ElNotification` 弹出桌面通知 | `push.ts` 42-47 行 |
| FR-MSG-015 | 桌面通知 MUST 显示消息标题、正文内容，类型为 "success"，持续 3 秒自动关闭 | `push.ts` 43-47 行 |

### 3.4 消息分类与标识

| 编号 | 需求描述 | 来源文件 |
|------|---------|---------|
| FR-MSG-016 | 系统 MUST 将消息按来源和类型归入三个分组：`system`（系统消息）、`notice`（通知公告）、`workflow`（工作流消息） | `push-message.ts` 16-20, 63-71 行 |
| FR-MSG-017 | 系统 MUST 根据消息分组设置不同的标题：系统消息 → "系统消息"，通知公告 → "通知公告消息"，工作流 → "工作流消息" | `push-message.ts` 73-82 行 |

### 3.5 消息存储（Pinia Store）

| 编号 | 需求描述 | 来源文件 |
|------|---------|---------|
| FR-MSG-018 | 系统 MUST 通过 `useNoticeStore` 存储所有通知消息，提供 `notices` 数组响应式数据 | `notice.ts` 20-22 行 |
| FR-MSG-019 | 系统 MUST 通过 `addNotice()` 方法追加消息，已存在的消息（相同 messageId）执行更新而非重复添加 | `notice.ts` 42-54 行 |
| FR-MSG-020 | 系统 MUST 提供 `unreadCount` 计算属性，返回未读消息数量 | `notice.ts` 24 行 |
| FR-MSG-021 | 系统 MUST 支持按时间戳降序排列消息列表 | `notice.ts` 33-35 行 |

### 3.6 已读状态管理

| 编号 | 需求描述 | 来源文件 |
|------|---------|---------|
| FR-MSG-022 | 系统 MUST 支持标记单条消息已读（`markRead`），按 messageId 定位 | `notice.ts` 56-64 行 |
| FR-MSG-023 | 系统 MUST 支持批量标记已读（`markReadBatch`），按 messageId 集合定位 | `notice.ts` 66-73 行 |
| FR-MSG-024 | 系统 MUST 支持一键全部已读（`readAll`） | `notice.ts` 75-81 行 |
| FR-MSG-025 | 已读状态 MUST 通过 localStorage 持久化存储（`message-read.ts`），按 `message_read_ids:{userId}` 键隔离 | `message-read.ts` 3-6, 28-42 行 |
| FR-MSG-026 | localStorage 中的已读 ID 列表 MUST 限制最大 300 条，超出后去重裁剪 | `message-read.ts` 4, 8-11 行 |
| FR-MSG-027 | 新消息初始化时 MUST 通过 `isMessageRead()` 检查已读状态，设置 `read` 字段 | `push.ts` 38, 59-76 行 |

### 3.7 历史消息拉取

| 编号 | 需求描述 | 来源文件 |
|------|---------|---------|
| FR-MSG-028 | 系统 MUST 在用户登录后调用 `getMessageBox()` API 拉取历史消息 | `push.ts` 151-161, `message/index.ts` 5-9 行 |
| FR-MSG-029 | 历史消息 MUST 合并三个来源：`systemList`（系统消息）、`noticeList`（通知公告）、`workflowList`（工作流消息） | `push.ts` 157-158 行 |
| FR-MSG-030 | 历史消息 MUST 批量转换为 `NoticeItem` 格式后通过 `setNotices()` 设置到 Store | `push.ts` 159-160 行 |

### 3.8 特殊消息处理

| 编号 | 需求描述 | 来源文件 |
|------|---------|---------|
| FR-MSG-031 | 系统 MUST 识别 `kicked` 消息（被踢下线），关闭推送连接并标记 `pushKicked = true` | `push.ts` 12, 51-55 行 |
| FR-MSG-032 | 被踢下线后，当页面恢复可见且有 Token 时（`resumePushIfNeeded`），系统 MUST 在 300ms 延迟后重新拉取历史消息并恢复推送连接 | `push.ts` 170-188 行 |
| FR-MSG-033 | 系统 MUST 监听窗口 focus、visibilitychange 和 online 事件，在恢复时尝试重连推送 | `push.ts` 190-192 行 |

---

## 四、关键实体

### 4.1 PushMessagePayload（推送消息体）

```typescript
// src/utils/push-message.ts
export interface PushMessagePayload {
  messageId?: string | number;    // 消息ID
  type?: string;                  // 消息类型: message/notice/llm/custom
  source?: string;                // 消息来源: backend/notice/workflow/llm/client
  message?: string;               // 消息正文
  data?: Record<string, any> | null;  // 附加数据
  path?: string;                  // 跳转路径
  timestamp?: number;             // 时间戳
}
```

### 4.2 NoticeItem（Store 消息项）

```typescript
// src/store/modules/notice.ts
export interface NoticeItem {
  messageId?: string | number;
  title?: string;
  category?: string;              // system/notice/workflow
  type?: string;
  source?: string;
  read: boolean;
  message: string;
  content?: string;
  data?: Record<string, any> | null;
  path?: string;
  timestamp?: number;
  time: string;                   // 格式化后的时间字符串
}
```

### 4.3 MessageVO（API 消息模型）

```typescript
// src/api/system/message/types.ts
export interface MessageVO extends BaseEntity {
  messageId: number | string;
  category: string;
  type: string;
  source: string;
  title: string;
  message: string;
  content?: string;
  data?: Record<string, any> | null;
  path?: string;
}

export interface MessageBoxVO {
  systemList: MessageVO[];
  noticeList: MessageVO[];
  workflowList: MessageVO[];
}
```

### 4.4 环境配置变量

| 变量 | 默认值 | 说明 |
|------|--------|------|
| `VITE_APP_MESSAGE_ENABLED` | `'true'` | 消息推送总开关，`'false'` 关闭 |
| `VITE_APP_MESSAGE_TRANSPORT` | `'sse'` | 传输协议：`sse` 或 `websocket` |
| `VITE_APP_MESSAGE_PATH` | `'/resource/message'` | 推送连接路径 |
| `VITE_APP_CLIENT_ID` | — | 客户端标识 |

### 4.5 API 端点

| 端点 | 方法 | 说明 |
|------|------|------|
| `/resource/message/box` | GET | 获取历史消息（含 systemList、noticeList、workflowList） |
| `/resource/message` | SSE/WS | 实时消息推送连接（路径可配置） |

---

## 五、验收场景

### 场景 5.1：用户收到实时消息通知
- **Given** 用户已登录，推送连接已建立
- **When** 后端推送一条系统消息（type=message, source=backend）
- **Then** 桌面右下角弹出 ElNotification，显示消息标题和内容
- **And** 导航栏消息图标未读计数 +1
- **And** 消息列表中新增该消息

### 场景 5.2：消息去重
- **Given** 消息列表中已有一条 messageId=100 的消息
- **When** 后端再次推送相同 messageId 的消息（内容更新）
- **Then** 不新增消息条目，原地更新该消息内容
- **And** 未读计数不变

### 场景 5.3：已读状态持久化
- **Given** 用户标记某条消息已读（messageId=100）
- **When** 刷新页面或关闭浏览器后重新登录
- **Then** 该消息在历史消息拉取时被标记为 `read: true`
- **And** 未读计数不包含该消息

### 场景 5.4：推送通道切换
- **Given** 环境变量 `VITE_APP_MESSAGE_TRANSPORT=websocket`
- **When** 用户登录
- **Then** 建立 WebSocket 连接（而非 SSE）
- **And** WebSocket 每 10 秒发送心跳 ping
- **And** 收到推送消息后正常处理

### 场景 5.5：推送连接断开重连
- **Given** SSE 连接已建立
- **When** 网络短暂断开
- **Then** SSE 自动重连机制启动（最多 5 次，间隔 5 秒）
- **And** 重连成功后继续接收消息
- **Given** WebSocket 连接已建立
- **When** 断开后重连
- **Then** WebSocket 自动重连（最多 3 次，间隔 1 秒）

### 场景 5.6：被踢下线后恢复
- **Given** 用户被管理员踢下线，收到 `kicked` 消息
- **When** 推送连接关闭，pushKicked=true
- **And** 用户重新登录获取 Token
- **And** 页面获得焦点（focus 事件）
- **Then** 300ms 延迟后自动调用 initMessageBox 拉取历史消息
- **And** 恢复推送连接

### 场景 5.7：关闭推送开关
- **Given** 环境变量 `VITE_APP_MESSAGE_ENABLED=false`
- **When** 用户登录
- **Then** 不建立 SSE/WebSocket 连接
- **And** 不拉取历史消息（clearNotice 清空 Store）
- **And** 导航栏不显示消息未读计数

---

## 六、非功能需求

| 编号 | 需求描述 |
|------|---------|
| NFR-MSG-001 | SSE 重连机制 MUST 防止无限重试，最多 5 次后失败即停止，避免资源浪费 |
| NFR-MSG-002 | WebSocket 心跳 MUST 使用轻量级 "ping"/"pong" 字符串消息，减少带宽开销 |
| NFR-MSG-003 | localStorage 已读 ID 缓存 MUST 限制最大条目数（300 条），防止占用过多存储空间 |
| NFR-MSG-004 | 推送连接 SHOULD 在页面不可见时保持，但被踢下线后的恢复 SHOULD 仅在页面可见时触发 |
| NFR-MSG-005 | 消息解析失败时 MUST 不抛出异常，使用降级默认值确保应用正常运行 |
| NFR-MSG-006 | ElNotification 弹窗 SHOULD 在 3 秒后自动关闭，避免堆积在桌面上 |

---

## 七、依赖

| 依赖项 | 编号 | 类型 | 说明 |
|--------|------|------|------|
| VueUse useEventSource | — | 库依赖 | SSE 连接管理（自动重连） |
| VueUse useWebSocket | — | 库依赖 | WebSocket 连接管理（自动重连、心跳） |
| Element Plus ElNotification | — | UI 依赖 | 桌面通知弹窗 |
| Pinia | 4.0.2 | 状态依赖 | useNoticeStore 消息存储 |
| useUserStore | `src/store/modules/user.ts` | Store 依赖 | 获取当前用户 ID 和 Token |
| getToken | `src/utils/auth.ts` | 工具依赖 | 获取登录 Token |
| cache plugin | `src/plugins/cache.ts` | 缓存依赖 | localStorage/sessionStorage 读写 |
| push-message.ts | `src/utils/push-message.ts` | 工具依赖 | 消息解析、分类、过滤 |
| message-read.ts | `src/utils/message-read.ts` | 工具依赖 | 已读状态持久化 |
| getMessageBox API | `src/api/system/message/index.ts` | API 依赖 | 历史消息拉取 |

---

## 八、待澄清事项

- [NEEDS CLARIFICATION] FR-MSG-006/007: SSE 和 WebSocket 的重试次数和延迟是否需要统一？当前 SSE 重试 5 次/5 秒，WebSocket 重试 3 次/1 秒，差异是否有意为之？
- [NEEDS CLARIFICATION] FR-MSG-031: `kicked` 消息机制依赖于后端推送特定字符串。如果后端更换踢下线实现方式（如直接关闭 SSE 连接），前端的 `pushKicked` 逻辑是否仍然有效？
- [NEEDS CLARIFICATION] FR-MSG-008: WebSocket 心跳的 `pongTimeout: 2000` 参数是否由 VueUse 的 useWebSocket 原生支持？需要确认当前版本的 VueUse 版本。
