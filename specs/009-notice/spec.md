# 009-通知公告 - 功能规格 (spec.md)

**模块编号：** 009
**模块名称：** 通知公告 (Notice / Announcement)
**所属模块：** 系统管理 (System)
**版本：** 6.0.0 (plus-ui)
**最后更新：** 2026-08-10

---

## 一、模块概述

### 1.1 定位

通知公告是 RuoYi-Vue-Plus-UI 系统管理模块的子模块，为管理员提供系统通知和公告的完整生命周期管理界面。管理员通过富文本编辑器编写带格式的公告内容，设置公告类型（通知 / 公告）和发布状态，所有用户通过消息中心接收推送通知。

v6 版本相比 v5 新增了基于 SSE/WebSocket 的实时推送机制，通知公告发布后可通过统一消息通道（`/resource/message`）实时推送到所有在线用户的消息中心。详情页支持通过路由参数 `noticeId` 直接定位，支持 OSS 富文本内容的动态解析和安全渲染。

### 1.2 解决的问题

- 管理员需要统一的界面来发布、编辑和删除系统通知公告
- 公告内容需要支持富文本排版（标题、段落、图片、视频、表格等）以提升信息传达效果
- 公告需要区分类型（通知 vs 公告），便于用户分类查看
- 公告需要控制发布状态（正常 / 关闭），未就绪的公告可暂存为关闭态
- v6: 公告发布后需要实时推送到所有在线用户的消息中心，无需用户手动刷新
- 用户可以通过消息中心快速查看公告详情，通过路由参数直接定位

### 1.3 范围

**包含：**
- 通知公告分页列表查询（支持标题、操作人员、类型的多条件搜索）
- 通知公告新增 / 修改 / 删除（含表单校验）
- 富文本编辑器集成（WangEditor next），支持图片和视频上传到 OSS
- 公告类型区分（通知 / 公告），通过字典 `sys_notice_type` 管理
- 公告状态管理（正常 / 关闭），通过字典 `sys_notice_status` 管理，表单中使用 radio-group 行内切换
- 公告详情查看（el-dialog），支持 OSS 标记解析和 HTML 安全过滤
- 详情页支持路由参数 `noticeId` 直接打开
- v6: SSE/WebSocket 实时推送 —— 新公告发布后通过 `push.ts` → `useNoticeStore` → ElNotification 桌面通知 + Navbar 消息角标更新

**不包含：**
- 消息中心独立页面（属于 010-message 模块范围）
- SSE/WebSocket 连接管理与重连机制实现细节（属于 `src/utils/push.ts` 基础设施）
- 公告的定时发布 / 过期自动归档（后端定时任务范围）

---

## 二、用户故事

### US-009-01：管理员管理公告列表
作为**管理员**，我可以在通知公告列表页面通过搜索表单筛选（标题、操作人员、类型），查看分页的公告数据表格，以便快速定位目标公告。

### US-009-02：管理员新增公告
作为**管理员**，我可以在表单中填写公告标题、选择公告类型、设置状态，并通过富文本编辑器编写公告内容（含图片、视频、格式化文本），提交后公告入库并可被用户查看。

### US-009-03：管理员修改公告
作为**管理员**，我可以选中公告后打开编辑弹窗，修改标题、类型、状态或富文本内容，提交后更新公告信息。

### US-009-04：管理员删除公告
作为**管理员**，我可以选中一个或多个公告后删除，经二次确认后移除公告及其内容。

### US-009-05：管理员查看公告详情
作为**管理员**，我可以在列表页点击"详情"按钮查看公告的完整渲染内容，包括类型标签、状态标签、创建者信息和创建时间。

### US-009-06：管理员控制公告状态
作为**管理员**，我可以在新增或编辑公告时通过 radio-group 设置公告状态为"正常"（发布）或"关闭"（暂存），以控制公告对用户的可见性。

### US-009-07：用户接收实时公告推送
作为**已登录用户**，当管理员发布新公告后，我能通过 SSE/WebSocket 实时收到 ElNotification 桌面通知，消息中心角标数字增加，点击可查看公告详情。

---

## 三、功能需求

### 3.1 公告列表与查询

| 编号 | 需求描述 | 来源文件 |
|------|---------|---------|
| FR-009-001 | 系统 MUST 在搜索区域提供公告标题（el-input）、操作人员（el-input）、类型（el-select, `sys_notice_type` 字典）三个筛选条件，支持 Enter 键触发搜索 | `index.vue` 13-39 行 |
| FR-009-002 | 系统 MUST 以分页表格展示公告列表，包含多选框、公告标题（溢出 tooltip）、公告类型（dict-tag）、状态（dict-tag）、创建者、创建时间（格式 `{y}-{m}-{d}`）和操作列 | `index.vue` 80-131 行 |
| FR-009-003 | 系统 MUST 在搜索区域支持展开/折叠切换，搜索重置后自动触发查询并回到第 1 页 | `index.vue` useSearchToggle, useSearchReset |
| FR-009-004 | 系统 MUST 在页面加载（`onMounted`）时自动获取公告列表 | `index.vue` 392-394 行 |
| FR-009-005 | 权限标识：列表查看无独立权限标识，所有拥有菜单访问权限的用户均可查看列表 | `router/index.ts` Notice 路由 |

### 3.2 公告新增

| 编号 | 需求描述 | 来源文件 |
|------|---------|---------|
| FR-009-006 | 系统 MUST 提供新增公告弹窗（宽度 780px），包含公告标题（el-input, 必填）、公告类型（el-select, 必填）、状态（el-radio-group, 默认"0"正常）、内容（Editor 富文本编辑器, min-height 192px）四个字段 | `index.vue` 142-191 行 |
| FR-009-007 | 系统 MUST 对公告标题进行必填校验（`required`），对公告类型进行必填校验（`required`） | `index.vue` 280-283 行 |
| FR-009-008 | 弹窗关闭时（`@closed`）MUST 触发 `handleDialogClosed` 重置表单到初始状态 | `index.vue` 148, 318-320 行 |
| FR-009-009 | 权限标识：`system:notice:add` | `index.vue` 52 行 v-hasPermi |

### 3.3 公告修改

| 编号 | 需求描述 | 来源文件 |
|------|---------|---------|
| FR-009-010 | 系统 MUST 支持选中单个公告后点击工具栏"修改"按钮，或通过操作列编辑按钮触发修改 | `index.vue` 55-64, 111-118 行 |
| FR-009-011 | 系统 MUST 在编辑模式下通过 `getNotice(noticeId)` 获取公告详情并回显到表单 | `index.vue` 339-345 行 |
| FR-009-012 | 系统 MUST 在编辑提交时调用 `updateNotice`（PUT `/system/notice`），新增时调用 `addNotice`（POST `/system/notice`） | `index.vue` 376 行 |
| FR-009-013 | 权限标识：`system:notice:edit` | `index.vue` 56, 113 行 v-hasPermi |

### 3.4 公告删除

| 编号 | 需求描述 | 来源文件 |
|------|---------|---------|
| FR-009-014 | 系统 MUST 支持多选公告后批量删除，或通过操作列按钮删除单个公告 | `index.vue` 65-74, 120-128 行 |
| FR-009-015 | 系统 MUST 在删除前通过 `modal.confirm` 弹出确认对话框，显示将被删除的公告编号 | `index.vue` 384-390 行 |
| FR-009-016 | 未选中任何行时删除按钮 MUST 处于 disabled 状态（`multiple` 计算属性），仅选中单行时修改按钮 MUST 可用（`single` 计算属性） | `index.vue` useTableSelection |
| FR-009-017 | 权限标识：`system:notice:remove` | `index.vue` 66, 122 行 v-hasPermi |

### 3.5 公告详情

| 编号 | 需求描述 | 来源文件 |
|------|---------|---------|
| FR-009-018 | 系统 MUST 提供公告详情弹窗（宽度 820px），展示公告标题（22px 粗体）、类型 tag、状态 tag、创建者、创建时间（精确到秒）和富文本内容 | `index.vue` 193-225 行 |
| FR-009-019 | 系统 MUST 在渲染详情内容前通过 `resolveOssContent` 将 `oss://{ossId}` 标记替换为真实 OSS URL，再通过 `sanitizeHtml` 进行 XSS 安全过滤后使用 `v-html` 渲染 | `index.vue` 224, 269, 351-356 行 |
| FR-009-020 | 系统 MUST 支持通过路由 query 参数 `noticeId` 直接打开详情弹窗（`watch` route.query.noticeId），在弹窗关闭时清理 URL 中的 `noticeId` 参数 | `index.vue` 358-370, 396-405 行 |
| FR-009-021 | 若公告内容为空，系统 SHOULD 显示默认占位文本 `<p>暂无公告内容</p>` | `index.vue` 258, 269 行 |

### 3.6 富文本编辑器

| 编号 | 需求描述 | 来源文件 |
|------|---------|---------|
| FR-009-022 | 系统 MUST 在公告表单中集成 Editor 组件（WangEditor next），类型设置为 `url` 模式，图片和视频上传到 OSS 后以 `oss://{ossId}` 标记存储 | `index.vue` 180 行, `Editor/index.vue` |
| FR-009-023 | Editor 组件 MUST 支持图片上传（JPEG/PNG/SVG, 默认限制 5MB）和视频上传（MP4/WebM/OGG, 默认限制 100MB），上传失败时显示错误提示 | `Editor/index.vue` 142-238 行 |
| FR-009-024 | Editor 组件 MUST 在上传成功后建立 `ossUrlToId` 映射，内容变更时将 OSS 真实 URL 替换为 `oss://{ossId}` 标记后通过 `emit('update:modelValue')` 向外传递 | `Editor/index.vue` 106-113, 284-292 行 |
| FR-009-025 | Editor 组件 MUST 在接收外部 `modelValue` 变更时，将 `oss://{ossId}` 标记批量解析回真实 URL 后再设置编辑器内容，避免双向绑定循环 | `Editor/index.vue` 264-282 行 |

### 3.7 v6 实时推送

| 编号 | 需求描述 | 来源文件 |
|------|---------|---------|
| FR-009-026 | 系统 MUST 在用户登录后通过 `initPush()` 建立 SSE 或 WebSocket 连接（传输方式由 `VITE_APP_MESSAGE_TRANSPORT` 环境变量控制），监听 `/resource/message` 通道 | `push.ts` 136-149 行 |
| FR-009-027 | 系统 MUST 在收到 `type=notice` 或 `source=notice` 的推送消息时，将其归类为"通知公告消息"并显示 ElNotification 桌面通知（持续 3 秒） | `push.ts` 42-47 行, `push-message.ts` 64-71, 73-82 行 |
| FR-009-028 | 推送消息 MUST 同步写入 `useNoticeStore`，消息中心未读计数增加，用户点击消息时可打开对应详情 | `push.ts` 21-30 行, `store/modules/notice.ts` |
| FR-009-029 | 系统 SHOULD 在页面初始化时通过 `initMessageBox()` 拉取历史通知公告列表，合并到 `useNoticeStore` | `push.ts` 151-161 行 |

---

## 四、关键实体

| 实体 | 说明 | 关键属性 | 对应类型 |
|------|------|---------|---------|
| NoticeVO | 公告视图对象（列表/详情返回） | noticeId, noticeTitle, noticeType, noticeContent, status, remark, createByName, createTime | `api/system/notice/types.ts` NoticeVO |
| NoticeForm | 公告表单对象（新增/编辑提交） | noticeId?, noticeTitle, noticeType, noticeContent, status, remark, createByName | `api/system/notice/types.ts` NoticeForm |
| NoticeQuery | 公告查询参数 | pageNum, pageSize, noticeTitle, createByName, status, noticeType | `api/system/notice/types.ts` NoticeQuery |
| NoticeItem | 消息中心通知项（前端 store） | messageId, title, category, type, source, message, content, data, path, read, timestamp, time | `store/modules/notice.ts` NoticeItem |
| PushMessagePayload | 推送消息解析载荷 | messageId, type, source, message, data, path, timestamp | `utils/push-message.ts` PushMessagePayload |
| MessageVO | 统一消息对象（后端返回） | messageId, category, type, source, title, message, content, data, path | `api/system/message/types.ts` MessageVO |

---

## 五、验收场景

### 场景 5.1：新增通知公告
- **Given** 管理员已登录，点击"新增"按钮
- **When** 填写公告标题为"系统升级通知"，选择类型为"通知"，状态设为"正常"，在富文本编辑器中输入格式化内容并上传配图
- **Then** 弹窗关闭，列表刷新，新公告出现在列表首位，状态显示为"正常"
- **And** 所有在线用户的消息中心收到推送通知，Navbar 消息角标 +1

### 场景 5.2：编辑公告并暂存
- **Given** 管理员选中一条已发布的公告，点击"修改"
- **When** 修改内容后将状态从"正常"改为"关闭"，点击确定
- **Then** 弹窗关闭，列表刷新，该公告状态显示为"关闭"

### 场景 5.3：删除确认取消
- **Given** 管理员选中一条公告，点击"删除"
- **When** 确认对话框弹出，点击"取消"
- **Then** 对话框关闭，不发送删除请求，列表不变

### 场景 5.4：查看公告详情
- **Given** 管理员在列表页点击某公告的"详情"按钮
- **When** 详情弹窗打开
- **Then** 弹窗展示公告标题、类型 tag、状态 tag、创建者、创建时间，以及安全渲染的富文本内容

### 场景 5.5：通过 URL 参数打开详情
- **Given** 用户在消息中心点击一条通知公告链接（URL 包含 `?noticeId=123`）
- **When** 页面加载，路由 watch 检测到 `noticeId` 参数
- **Then** 自动调用 `getNotice(123)` 并打开详情弹窗
- **And** 弹窗关闭后 URL 中的 `noticeId` 参数被移除

### 场景 5.6：搜索公告
- **Given** 管理员在搜索区域输入标题关键词"升级"，选择类型为"通知"
- **When** 点击"搜索"按钮
- **Then** 列表刷新，仅显示标题包含"升级"且类型为"通知"的公告，分页重置到第 1 页

### 场景 5.7：重置搜索条件
- **Given** 搜索表单已填写筛选条件
- **When** 点击"重置"按钮
- **Then** 所有搜索条件恢复为初始值，列表自动刷新显示全部公告

### 场景 5.8：实时推送通知
- **Given** 用户 A 已登录且 SSE 连接正常
- **When** 管理员 B 发布一条新通知公告
- **Then** 用户 A 收到 ElNotification 桌面通知，标题为"通知公告消息"，内容为公告消息摘要
- **And** Navbar 消息中心图标未读数字增加

---

## 六、非功能需求

| 编号 | 需求描述 |
|------|---------|
| NFR-009-001 | 富文本内容渲染 MUST 经过 `sanitizeHtml` 白名单过滤，仅允许安全的 HTML 标签和属性，禁止 script、iframe、object 等危险标签，禁止 `on*` 事件属性和 `javascript:` 伪协议 |
| NFR-009-002 | 富文本内容中的 OSS 标记（`oss://{ossId}`）MUST 在详情展示前通过 `resolveOssContent` 解析为真实 URL，解析失败时保留原标记不做替换 |
| NFR-009-003 | 所有删除操作 MUST 在发送请求前弹出 `modal.confirm` 确认对话框 |
| NFR-009-004 | 公告列表页面 MUST 采用 `useLoading` 组合式函数管理 loading 状态，防止并发请求导致的状态不一致 |
| NFR-009-005 | 表单弹窗 MUST 通过 `useFormDialog` 管理初始数据重置，关闭后 MUST 恢复到 `initFormData` 状态，防止数据残留 |
| NFR-009-006 | SSE/WebSocket 推送 MUST 支持自动重连（SSE 重试 5 次间隔 5s，WebSocket 重试 3 次间隔 1s，含心跳 ping/pong），连接失败后降级为静默，不影响主业务流程 |

---

## 七、依赖

| 依赖模块 | 编号 | 关联关系 | 说明 |
|---------|------|---------|------|
| 字典管理 | 007-dict | 多对一 | `useDict('sys_notice_type', 'sys_notice_status')` 获取公告类型和状态字典 |
| OSS 文件管理 | 011-oss | 多对一 | Editor 组件通过 `fetch /resource/oss/upload` 上传图片/视频，详情页通过 `listByIds` 解析 OSS 标记 |
| 统一消息推送 | 010-message | 多对一 | `initPush()` 建立 SSE/WS 连接，`initMessageBox()` 拉取历史通知，`useNoticeStore` 管理消息状态 |
| 用户认证 | - | 多对一 | `useUserStore().userId` 用于消息已读判断，`getToken()` 用于 SSE URL 鉴权 |
| 权限工具 | - | 指令依赖 | `v-hasPermi` 指令控制按钮可见性 |
| Editor 组件 | - | 组件依赖 | `components/Editor/index.vue` 提供富文本编辑能力 |

---

## 八、待澄清事项

- [NEEDS CLARIFICATION] FR-009-022: 当前 Editor 组件的 `type` 固定为 `url` 模式，若未来需要支持 base64 模式的公告内容存储（例如离线环境或无 OSS 的场景），需评估扩展方案。
- [NEEDS CLARIFICATION] FR-009-029: `initMessageBox()` 合并系统消息、通知公告和工作流消息到同一个 store，若各类型消息量差异巨大（例如工作流消息远多于公告），前端分页和性能表现需关注。
