# 009-通知公告 - 技术方案 (plan.md)

**模块编号：** 009
**模块名称：** 通知公告 (Notice Management)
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
| 后端 API | RuoYi-Vue-Plus v6.0.0, 基础路径由 `VITE_APP_BASE_API` 环境变量指定 |
| SSE/WS 端点 | `${VITE_APP_BASE_API}${VITE_APP_MESSAGE_PATH}` (默认 `/resource/message`) |

### 1.2 关键依赖

| 依赖 | 版本 | 在本模块中的作用 |
|------|------|----------------|
| Vue 3 | 3.5.40 | Composition API + `<script setup>` 语法 |
| TypeScript | ^6.0.3 | 类型定义与编译期检查 |
| Element Plus | 2.14.3 | el-table, el-form, el-dialog, el-select, el-input, el-radio-group, el-card |
| @wangeditor-next/editor | latest | 富文本编辑器内核 |
| @wangeditor-next/editor-for-vue | latest | Vue 3 包装组件 |
| Pinia | 4.0.2 | `useNoticeStore` 消息状态管理 |
| Vue Router | 5.2.0 | `/system/notice` 主路由 + `noticeId` query 参数联动 |
| Axios | 1.18.1 | HTTP 请求（通过 `@/utils/request` 封装） |
| @vueuse/core | 14.3.0 | `useEventSource`, `useWebSocket` (push.ts 中使用) |

### 1.3 v6 相比 v5 关键变更

| 变更项 | v5 | v6 | 影响 |
|--------|-----|-----|------|
| 消息推送 | 无 | SSE/WebSocket 实时推送 | 公告发布后通过 `push.ts` → `useNoticeStore` 实时通知用户 |
| 样式方案 | Tailwind CSS | UnoCSS (Wind3) | 原子类名变化，page-shell mixin 重构 |
| 代码检查 | ESLint | oxlint | 无业务影响 |
| 弹窗管理 | 手动 el-dialog | `useDialogState` / `useFormDialog` hooks | 弹窗状态统一管理，关闭自动重置表单 |
| 富文本编辑器 | WangEditor v5 | @wangeditor-next/editor | OSS 上传方式统一，`oss://` 标记编解码逻辑内聚 Editor 组件 |

---

## 二、宪法合规检查

| 宪法原则 | 状态 | 说明 |
|---------|------|------|
| 简单优于复杂 | ✅ | 公告 CRUD 通过单一页面 + 两个弹窗（编辑/详情）实现，未过度抽象 |
| 约定优于配置 | ✅ | 遵循项目目录结构、命名规范、API 函数命名前缀（`list`/`get`/`add`/`update`/`del`） |
| TypeScript 优先 | ✅ | 所有 API 函数、组件 props、响应式数据均有明确类型定义 |
| Composition API 优先 | ✅ | 组件使用 `<script setup name="Notice">` 语法，5 个 composable hooks 复用逻辑 |
| 安全优于便利 | ✅ | 富文本 XSS 过滤、OSS 标记安全解析、二次确认对话框 |
| 权限驱动 | ✅ | `v-hasPermi` 指令控制所有操作按钮，权限标识与后端一致 |
| 组件化设计 | ✅ | Editor 组件独立封装，OSS 编解码逻辑内聚，详情弹窗独立管理 |

---

## 三、数据模型

### 3.1 核心 TypeScript 类型

详见 `src/api/system/notice/types.ts`（26 行）。以下为关键类型摘要：

```typescript
// 公告列表/详情返回 — 实现 FR-009-001 ~ FR-009-005, FR-009-018~021
interface NoticeVO extends BaseEntity {
  noticeId: number;
  noticeTitle: string;
  noticeType: string;      // 字典: sys_notice_type ('1'=通知, '2'=公告)
  noticeContent: string;   // HTML 富文本，含 oss://{ossId} 标记
  status: string;          // 字典: sys_notice_status ('0'=正常, '1'=关闭)
  remark: string;
  createByName: string;
}

// 公告查询参数 — 实现 FR-009-001 ~ FR-009-005
interface NoticeQuery extends PageQuery {
  noticeTitle: string;
  createByName: string;
  status: string;
  noticeType: string;
}

// 公告表单 — 实现 FR-009-006 ~ FR-009-013
interface NoticeForm {
  noticeId: number | string | undefined;
  noticeTitle: string;
  noticeType: string;
  noticeContent: string;
  status: string;          // 默认 '0'（正常）
  remark: string;
  createByName: string;
}
```

### 3.2 跨模块类型引用

| 类型 | 来源模块 | 使用场景 |
|------|---------|---------|
| `NoticeItem` | `store/modules/notice.ts` | 消息中心存储推送的公告通知项 |
| `PushMessagePayload` | `utils/push-message.ts` | SSE/WS 原始消息解析为目标载荷 |
| `MessageVO` | `api/system/message/types.ts` | `initMessageBox()` 拉取历史消息时的响应类型 |
| `BaseEntity` | `types/global.d.ts` | NoticeVO 的基类型（createTime, createBy 等） |
| `PageQuery` | `types/global.d.ts` | NoticeQuery 的基类型（pageNum, pageSize） |
| `PageResult<T>` | `api/types.ts` | `listNotice` 的分页返回类型 |

### 3.3 字典依赖

| 字典键 | 用途 | 数据格式 |
|--------|------|---------|
| `sys_notice_type` | 公告类型下拉选项和 Tag 渲染 | `{ label, value }` — `'1'`=通知, `'2'`=公告 |
| `sys_notice_status` | 公告状态下拉选项和 Tag 渲染 | `{ label, value }` — `'0'`=正常, `'1'`=关闭 |

---

## 四、接口契约

### 4.1 API 函数清单

全部定义在 `src/api/system/notice/index.ts`（46 行）。

| 函数 | 方法 | 端点 | 实现需求 |
|------|------|------|---------|
| `listNotice(query)` | GET | `/system/notice/list` | FR-009-001~005 |
| `getNotice(noticeId)` | GET | `/system/notice/{noticeId}` | FR-009-011, FR-009-018~020 |
| `addNotice(data)` | POST | `/system/notice` | FR-009-006~009 |
| `updateNotice(data)` | PUT | `/system/notice` | FR-009-010~013 |
| `delNotice(noticeId)` | DELETE | `/system/notice/{noticeId}` | FR-009-014~017 |

### 4.2 消费的外部 API

| 函数 | 来源模块 | 用途 |
|------|---------|------|
| `useDict('sys_notice_type', 'sys_notice_status')` | `utils/dict` | 获取公告类型和状态字典，渲染 el-select 选项和 dict-tag |
| `listByIds(ossIds)` | `api/system/oss` | 详情页和 Editor 加载时将 `oss://{ossId}` 批量解析为真实 URL |
| `resolveOssContent(html)` | `utils/ossContent` | 详情页展示前将 OSS 标记替换为可访问 URL |
| `sanitizeHtml(html)` | `utils/sanitize` | 详情页展示前对 HTML 进行 XSS 安全过滤 |
| `parseTime(time, format)` | `utils/ruoyi` | 列表创建时间和详情创建时间格式化 |
| `modal.confirm(msg)` | `plugins/modal` | 删除操作的二次确认 |
| `modal.msgSuccess(msg)` | `plugins/modal` | 操作成功提示 |
| `useNoticeStore()` | `store/modules/notice` | 推送消息写入消息中心 store |
| `initPush()` | `utils/push` | 建立 SSE/WebSocket 连接，监听实时推送 |
| `initMessageBox()` | `utils/push` | 页面初始化时拉取历史通知列表 |

### 4.3 API 请求/响应格式

```
GET /system/notice/list?pageNum=1&pageSize=10&noticeTitle=升级&noticeType=1
→ { code: 200, data: { total: 25, rows: [NoticeVO, ...] } }

GET /system/notice/123
→ { code: 200, data: { noticeId: 123, noticeTitle: "...", noticeContent: "<p>...<img src='oss://abc'/>...</p>", ... } }

POST /system/notice  (Body: NoticeForm)
→ { code: 200, msg: "操作成功" }

PUT /system/notice   (Body: NoticeForm, 含 noticeId)
→ { code: 200, msg: "操作成功" }

DELETE /system/notice/123
→ { code: 200, msg: "删除成功" }
```

---

## 五、实现策略

### 5.1 组件树

```
views/system/notice/
└── index.vue                         # 公告列表主页面（~460 行）
    ├── el-card (search-wrap)        # 搜索筛选区域（可折叠）
    │   └── el-form (query)          # 三个筛选条件 + 搜索/重置按钮
    ├── el-card (table-panel)        # 表格区域
    │   ├── toolbar-actions          # 新增/修改/删除按钮 + RightToolbar
    │   ├── el-table                 # 公告列表（多选 + 6 列 + 操作列）
    │   └── Pagination               # 分页组件
    ├── el-dialog (form)             # 新增/编辑公告弹窗（780px）
    │   └── el-form                  # 标题 + 类型 + 状态 + Editor(富文本)
    └── el-dialog (detail)           # 公告详情弹窗（820px）
        └── notice-detail            # 标题 + meta 信息 + 渲染内容

依赖组件:
├── components/Editor/index.vue      # WangEditor 富文本编辑器（~345 行）
├── components/DictTag/index.vue     # 字典标签渲染（类型/状态列）
├── components/Pagination/index.vue  # 分页组件
└── components/RightToolbar/index.vue # 表格工具栏
```

### 5.2 Composable Hooks 使用矩阵

| Hook | 来源 | 解决的问题 |
|------|------|-----------|
| `useLoading` | `hooks/async/useLoading` | 统一管理异步操作 loading 状态，`withLoading` 包装 `getList`，防止重复请求（NFR-009-004） |
| `useDialogState` | `hooks/dialog/useDialogState` | 详情弹窗的 visible/title 状态管理，提供 `openDialog`/`closeDialog` 方法 |
| `useFormDialog` | `hooks/dialog/useFormDialog` | CRUD 弹窗的 visible/title/表单重置管理，提供 `openDialog`/`showDialog`/`closeDialog`/`resetForm`，关闭自动恢复 `initFormData`（NFR-009-005） |
| `useSearchReset` | `hooks/form/useSearchReset` | 搜索表单重置 + 查询参数恢复 + 自动触发查询 |
| `useSearchToggle` | `hooks/form/useSearchToggle` | 搜索区域折叠/展开状态管理 |
| `useTableSelection` | `hooks/table/useTableSelection` | 表格多选状态管理，提供 `ids`/`single`/`multiple` 响应式计算属性，控制工具栏按钮 disabled 状态 |

### 5.3 关键算法

**5.3.1 OSS 标记编解码（Editor 组件内聚）**

```
【编码（存储方向）】Editor content → emit
  content 中的真实 OSS URL → ossUrlToId Map 查找 ossId
  → replaceAll(url, `oss://${ossId}`) → emit('update:modelValue', encoded)

【解码（编辑/展示方向）】modelValue → Editor content
  modelValue 中的 oss://{ossId} → 调用 listByIds 批量解析为真实 URL
  → replaceAll(`oss://{ossId}`, url) → content.value = resolved
  → ossUrlToId.set(url, id)  // 建立反向映射供后续编码使用
```

防循环机制：`isResolvingContent` 标记解码阶段跳过 content watch 的 emit；`lastEncodedValue` 缓存上一次 emit 的值，跳过 modelValue watch 中由自身回传的变更。

**5.3.2 详情页 OSS 内容解析流程**

```
handleDetail(row) → getNotice(noticeId) → NoticeVO.noticeContent (含 oss://{ossId})
  → resolveOssContent(html): 正则提取所有 ossId → listByIds 批量解析 → replaceAll 替换
  → sanitizeHtml(html): TreeWalker 遍历 DOM → 移除危险标签(script/iframe等)
    → 过滤 on* 事件属性 → 校验 href/src URL 白名单 → 过滤 style 属性
  → safeNoticeContent (computed) → v-html 渲染
```

**5.3.3 路由参数联动详情弹窗**

```typescript
// index.vue: 396-405 行
watch(
  () => route.query.noticeId,
  async noticeId => {
    if (routeDetailSyncing.value || !noticeId) return;
    await openDetail(String(noticeId));
  },
  { immediate: true }
);
// 弹窗关闭时清理路由参数（防止路由守卫循环）
const handleDetailDialogClosed = async () => {
  routeDetailSyncing.value = true;
  await router.replace({ path: route.path, query: { ...route.query, noticeId: undefined } });
  routeDetailSyncing.value = false;
};
```

`routeDetailSyncing` 标志位防止"关闭弹窗 → 清理参数 → watch 再次触发 → 再次打开弹窗"的无限循环。

**5.3.4 推送消息分类与存储**

```typescript
// push-message.ts
const resolveNoticeGroup = (payload) => {
  if (payload.type === 'notice' || payload.source === 'notice') return 'notice';
  if (payload.source === 'workflow') return 'workflow';
  return 'system';
};

// push.ts: appendNotice()
parsePushMessage(raw) → shouldAppendNotice 检查 type ∈ {message, notice}
  → resolveNoticeTitle → "通知公告消息" (notice 类型)
  → useNoticeStore().addNotice({ messageId, title, type, source, message, content, ... })
  → ElNotification({ title, message, type: 'success', duration: 3000 })
```

### 5.4 错误处理策略

| 场景 | 策略 | 实现 |
|------|------|------|
| API 请求失败 | 统一 Axios 响应拦截器处理，显示错误提示 | `@/utils/request` 全局错误处理 |
| 删除确认取消 | `modal.confirm` 返回 err 被忽略，不发送请求 | `index.vue` 386 行: `await modal.confirm(...)` |
| OSS 内容解析失败 | `resolveOssContent` catch 返回原 HTML，不阻塞渲染 | `utils/ossContent.ts` 28-30 行 |
| SSE 连接失败 | `useEventSource` 自动重连 5 次，失败后静默降级 | `push.ts` 91-96 行 |
| WebSocket 心跳超时 | 10s 间隔 ping，2s pong 超时触发重连 | `push.ts` 121-125 行 |
| 表单校验失败 | Element Plus el-form 校验，显示行内错误提示 | `index.vue` rules 配置 |

### 5.5 权限控制实现

所有操作按钮通过 `v-hasPermi` 指令控制可见性：

| 权限标识 | 控制范围 |
|---------|---------|
| `system:notice:add` | 工具栏"新增"按钮 |
| `system:notice:edit` | 工具栏"修改"按钮 + 操作列"修改"按钮 |
| `system:notice:remove` | 工具栏"删除"按钮 + 操作列"删除"按钮 |

注意：工具栏"修改"和"删除"按钮除权限控制外，还受表格选中状态约束（`single`/`multiple` 计算属性），未选中时 disabled。

---

## 六、文件清单

### 6.1 模块内文件（绝对路径）

| 文件 | 用途 | 行数 | 实现需求 |
|------|------|------|---------|
| `src/views/system/notice/index.vue` | 公告列表主页面：搜索、表格、CRUD 弹窗、详情弹窗、路由联动 | 460 | FR-009-001 ~ FR-009-021 |
| `src/api/system/notice/index.ts` | 公告管理 API 封装（5 个函数） | 46 | 所有 FR 的 API 调用层 |
| `src/api/system/notice/types.ts` | 公告管理 TypeScript 类型定义 | 26 | 所有类型契约 |

### 6.2 跨模块使用的共享组件/工具

| 文件 | 用途 |
|------|------|
| `src/components/Editor/index.vue` | 富文本编辑器（WangEditor + OSS 上传 + 标记编解码） |
| `src/components/DictTag/index.vue` | 字典标签渲染（类型列、状态列、详情 meta） |
| `src/components/Pagination/index.vue` | 分页组件 |
| `src/components/RightToolbar/index.vue` | 表格右侧工具栏（搜索折叠/刷新） |
| `src/hooks/async/useLoading.ts` | 异步 loading 状态管理 |
| `src/hooks/dialog/useDialogState.ts` | 弹窗状态管理（详情弹窗） |
| `src/hooks/dialog/useFormDialog.ts` | 表单弹窗状态管理（CRUD 弹窗 + 自动重置） |
| `src/hooks/form/useSearchReset.ts` | 搜索重置逻辑 |
| `src/hooks/form/useSearchToggle.ts` | 搜索折叠切换 |
| `src/hooks/table/useTableSelection.ts` | 表格多选管理（ids / single / multiple） |
| `src/utils/dict.ts` | `useDict()` 字典数据获取 |
| `src/utils/ossContent.ts` | `resolveOssContent()` OSS 标记批量解析 |
| `src/utils/sanitize.ts` | `sanitizeHtml()` HTML XSS 安全过滤 |
| `src/utils/ruoyi.ts` | `parseTime()` 时间格式化 |
| `src/utils/push.ts` | `initPush()` / `initMessageBox()` SSE/WS 推送初始化 |
| `src/utils/push-message.ts` | `parsePushMessage()` / `resolveNoticeGroup()` 推送消息解析与分类 |
| `src/store/modules/notice.ts` | `useNoticeStore()` 消息中心状态管理 |
| `src/plugins/modal.ts` | `modal.confirm()` 二次确认 + `modal.msgSuccess()` 操作提示 |

### 6.3 路由配置

| 路由路径 | 组件 | 说明 |
|---------|------|------|
| `/system/notice` | `views/system/notice/index.vue` | 通知公告列表页（layout 内） |

路由 query 参数：`noticeId` — 直接定位并打开指定公告的详情弹窗。

---

## 七、样式策略

- 主页面使用 `@use '@/assets/styles/components/page-shell'` mixin 中的 `table-crud-page`，统一表格-CRUD 弹窗布局（无树面板，与 002-user 不同）
- 搜索区域和表格区域各包裹在 `el-card` 中，使用 `shadow="hover"` 悬浮阴影
- 详情弹窗内容区样式内联在 `<style lang="scss" scoped>` 中：
  - `notice-detail__title`：22px 粗体，`--el-text-color-primary`
  - `notice-detail__meta`：flex wrap 布局，13px 辅助色文字
  - `notice-detail__content`：`max-height: 60vh`，`overflow: auto`，`word-break: break-word`
- Editor 组件样式内聚，`editor-shell` 使用 `--el-border-color` 边框和 `--el-bg-color` 背景，适配暗色模式
- 暗色模式通过 CSS 变量自动适配（`--el-*` 变量跟随 Element Plus 主题）
