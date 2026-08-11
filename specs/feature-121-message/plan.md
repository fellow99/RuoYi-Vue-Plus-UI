# feature-121-message - 技术方案 (plan.md)

**模块编号：** feature-121
**模块名称：** 统一消息推送 (Message Push)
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
| 推送协议 | SSE (Server-Sent Events) / WebSocket |
| 集成方式 | Pinia Store + VueUse Composable + localStorage |

### 1.2 关键依赖

| 依赖 | 版本 | 在本模块中的作用 |
|------|------|----------------|
| Vue 3 | 3.5.40 | Composition API (ref, reactive, computed, watch, onMounted) |
| TypeScript | ^6.0.3 | 类型安全 |
| Pinia | 4.0.2 | useNoticeStore 消息存储 |
| VueUse | — | useEventSource（SSE）、useWebSocket（WebSocket） |
| Element Plus | 2.14.0 | ElNotification 桌面通知 |
| Axios | — | getMessageBox API 调用 |

### 1.3 模块架构

```
┌─────────────────────────────────────────────────────────┐
│                     应用入口层                            │
│  main.ts / permission.ts → initPush() / initMessageBox() │
├─────────────────────────────────────────────────────────┤
│                   推送连接层 (push.ts)                    │
│  initPush() → initSsePush() / initWsPush()               │
│  ↓ 收到消息                                              │
│  handlePushMessage(raw) → appendNotice(raw)              │
├─────────────────────────────────────────────────────────┤
│                  消息处理层                                │
│  push-message.ts: parsePushMessage / shouldAppendNotice  │
│                  resolveNoticeGroup / resolveNoticeTitle  │
│  message-read.ts: isMessageRead / markMessageReadBatch   │
├─────────────────────────────────────────────────────────┤
│                  状态存储层                                │
│  useNoticeStore (Pinia): notices[] / unreadCount          │
├─────────────────────────────────────────────────────────┤
│                   UI 消费层                                │
│  导航栏消息中心组件 → useNoticeStore                      │
│  ElNotification 弹窗（push.ts 内直接调用）               │
└─────────────────────────────────────────────────────────┘
```

---

## 二、宪法合规检查

| 宪法原则 | 状态 | 说明 |
|---------|------|------|
| 简单优于复杂 | ✅ | 推送连接管理集中在 push.ts 一个文件中，消息处理逻辑清晰分层 |
| 约定优于配置 | ✅ | 环境变量遵循 `VITE_APP_` 前缀，Store 使用 Pinia setup store 模式 |
| 实用优于完美 | ✅ | SSE/WebSocket 双协议支持覆盖不同部署场景，localStorage 缓存满足已读持久化 |
| 安全优于便利 | ✅ | Token 通过 Authorization header 传递；消息来源可信（来自后端）；JSON 解析失败有降级处理 |
| TypeScript 优先 | ✅ | PushMessagePayload、NoticeItem、MessageVO 类型定义完整 |
| Composition API 优先 | ✅ | useNoticeStore 使用 setup store 语法 |
| 组件化设计 | ✅ | 推送逻辑与 UI 解耦，Store 作为中间层供多个消费端使用 |

---

## 三、数据模型

### 3.1 核心类型层级

```
PushMessagePayload  (推送层: JSON 解析→字段提取)
         │
         ▼
    appendNotice()  (连接层: 去重 → append/update)
         │
         ▼
     NoticeItem     (Store 层: 完整消息对象)
         │
         ▼
  消息中心 UI 组件  (消费层: 列表展示、已读操作)
```

### 3.2 消息流转

```
后端 → SSE/WebSocket
  │
  ├─ 原始字符串 "kicked" → closePush() + pushKicked=true
  │
  └─ JSON 字符串 → handlePushMessage(raw)
                    │
                    ├─ parsePushMessage(raw) → PushMessagePayload
                    ├─ shouldAppendNotice(payload) → 过滤非 message/notice 类型
                    ├─ resolveNoticeTitle(payload) → "系统消息" / "通知公告消息" / "工作流消息"
                    ├─ resolveNoticeGroup(payload) → system / notice / workflow
                    ├─ isMessageRead(userId, messageId) → 读取本地已读缓存
                    └─ appendNotice(payload)
                       │
                       ├─ useNoticeStore().addNotice(noticeItem)
                       │    ├─ buildNoticeKey() → 按 messageId 去重
                       │    ├─ unshift / update
                       │    └─ sortNotices()
                       │
                       └─ ElNotification(title, message, type='success', duration=3000)
```

### 3.3 已读状态持久化

```
localStorage key: "message_read_ids:{userId}"
value: JSON.stringify(["100", "101", "102", ...])
max entries: 300
```

**读写流程：**

```
标记已读:
  markMessageReadBatch(userId, [messageId])
    → getMessageReadIds(userId)  // 读取当前已读列表
    → normalizeIds([...newIds, ...current]) // 合并去重截断
    → cache.local.setJSON(key, next)

检查已读:
  isMessageRead(userId, messageId)
    → getMessageReadIds(userId)
    → ids.includes(String(messageId))
```

---

## 四、实现策略

### 4.1 关键算法

**4.1.1 消息去重（buildNoticeKey）**

```typescript
// 优先使用 messageId，否则回退到组合键
const buildNoticeKey = (notice: NoticeItem) => {
  if (notice.messageId !== undefined && notice.messageId !== null) {
    return String(notice.messageId);
  }
  return [notice.type, notice.source, notice.timestamp, notice.message].join(':');
};
```

**4.1.2 SSE URL 构建**

```typescript
const buildSseUrl = (path: string) => {
  return `${import.meta.env.VITE_APP_BASE_API}${path}?Authorization=Bearer ${getToken()}&clientid=${import.meta.env.VITE_APP_CLIENT_ID}`;
};
```

Token 通过 query string 的 `Authorization` 参数传递（SSE 不支持自定义请求头）。

**4.1.3 WebSocket URL 构建**

```typescript
const buildWsUrl = (path: string) => {
  const protocol = window.location.protocol === 'https:' ? 'wss://' : 'ws://';
  return `${protocol}${window.location.host}${buildSseUrl(path)}`;
};
```

WebSocket 协议的 URL 与 SSE 共享相同的基础路径和认证参数。

**4.1.4 消息过滤（shouldAppendNotice）**

```typescript
const MESSAGE_CENTER_TYPES = new Set(['message', 'notice']);
// llm 和 custom 类型的消息不会进入消息中心（可能是 AI 对话等专用通道）
```

**4.1.5 历史消息拉取（initMessageBox）**

```typescript
const initMessageBox = async () => {
  const { data } = await getMessageBox();
  const notices = [
    ...(data?.systemList ?? []),
    ...(data?.noticeList ?? []),
    ...(data?.workflowList ?? [])
  ].map(toNoticeItem);
  useNoticeStore().setNotices(notices);
};
```

### 4.2 连接生命周期

```
initPush()
  │
  ├─ closePush()                     // 关闭旧连接
  ├─ 检查 VITE_APP_MESSAGE_ENABLED   // 开关判断
  │
  ├─ transport === 'websocket'
  │   └─ initWsPush(buildWsUrl(path))
  │       ├─ useWebSocket(url, options)
  │       │   ├─ autoReconnect: { retries: 3, delay: 1000 }
  │       │   ├─ heartbeat: { message: 'ping', interval: 10000, pongTimeout: 2000 }
  │       │   └─ onMessage: handlePushMessage
  │       └─ closePushConnection = close
  │
  └─ 其他情况 (默认 SSE)
      └─ initSsePush(buildSseUrl(path))
          ├─ useEventSource(url, [], options)
          │   └─ autoReconnect: { retries: 5, delay: 5000 }
          ├─ watch(error) → console.warn
          ├─ watch(data) → handlePushMessage
          └─ closePushConnection = close
```

### 4.3 踢下线恢复机制

```
kicked 消息 → pushKicked = true → closePush()
                        │
                        ▼
               页面恢复可见/获得焦点/网络恢复
                        │
                        ▼
              resumePushIfNeeded()
                │ pushKicked=true && getToken()存在 && 页面可见
                │
                ├─ 300ms 延迟防抖
                │
                ├─ initMessageBox()     // 拉取历史消息
                └─ initPush()           // 恢复推送连接
```

### 4.4 错误处理策略

| 场景 | 策略 |
|------|------|
| JSON 解析失败 | try/catch 降级：使用原始字符串作为 message，默认 type/message/source |
| SSE 连接错误 | watch(error) 捕获，console.warn 记录，不清除 Store |
| SSE 重连失败 | autoReconnect.onFailed → console.warn，停止重试 |
| WebSocket 重连失败 | autoReconnect.onFailed → console.warn |
| getMessageBox 失败 | 不阻塞推送连接初始化，Store 保持为空/旧数据 |
| localStorage 满 | normalizeIds 截断最多 300 条，覆盖写入 |

---

## 五、文件清单

### 5.1 模块内文件

| 文件 | 用途 | 行数 |
|------|------|------|
| `src/utils/push.ts` | 推送连接管理、消息处理、通知弹窗、踢下线恢复 | 192 |
| `src/utils/push-message.ts` | 消息解析、分类、过滤、标题生成 | 82 |
| `src/utils/message-read.ts` | 已读状态 localStorage 持久化 | 43 |
| `src/store/modules/notice.ts` | Pinia Store：消息存储、未读计数、增删查改 | 96 |
| `src/api/system/message/index.ts` | getMessageBox API 函数 | 10 |
| `src/api/system/message/types.ts` | MessageVO、MessageBoxVO 类型定义 | 17 |

### 5.2 共享依赖

| 文件 | 用途 |
|------|------|
| `src/store/modules/user.ts` | 获取 UserStore（userId, Token） |
| `src/utils/auth.ts` | getToken() |
| `src/plugins/cache.ts` | localStorage 操作 (cache.local.getJSON/setJSON) |
| `.env.development` / `.env.production` | 环境变量配置 |

---

## 六、路由配置

> 本模块为后台集成模块，**无独立路由页面**。消息由 Pinia Store 统一管理，被以下 UI 组件消费：
> - 导航栏消息中心组件（`layout/components/Navbar.vue` 或类似位置）
> - Element Plus ElNotification 弹窗

---
