# 实施计划：012-online (Implementation Plan)

**分支：** `012-online` | **日期：** 2026-08-10 | **规格：** [spec.md](./spec.md)

---

## 一、摘要 (Summary)

在线用户模块已完整实现于 `src/views/monitor/online/index.vue`，采用 Vue 3 Composition API (`<script setup>`) + TypeScript + Element Plus 架构。本文档记录模块的技术实现方案、关键设计决策与数据流。

**技术路线：**
- Vue 3 `<script setup>` Composition API + TypeScript
- Element Plus UI 组件库 (el-card, el-form, el-table, el-tooltip)
- Sa-Token 会话管理（后端），Redis 存储
- `await-to-js` 异步错误处理模式

---

## 二、技术上下文 (Technical Context)

| 维度 | 详情 |
|------|------|
| 语言 / 版本 | TypeScript 5.x, Vue 3.4+ |
| UI 框架 | Element Plus 2.x |
| 构建工具 | Vite 5.x |
| 状态管理 | 组件内 `ref` / `reactive`（无 Pinia store） |
| HTTP 客户端 | Axios，封装于 `@/utils/request` |
| 会话管理 | Sa-Token（后端），前端 TODO 存储 |
| 样式方案 | SCSS + `@use` 模块化，共享 `page-shell` mixin |
| 权限指令 | `v-hasPermi` 自研指令 |
| 字典组件 | `dict-tag` 全局组件 |

---

## 三、项目结构 (Project Structure)

### 文档结构

```text
specs/012-online/
├── spec.md          # 功能规格
├── plan.md          # 实施计划（本文件）
└── test-cases.md    # 测试用例
```

### 源代码结构

```text
src/
├── views/monitor/online/
│   └── index.vue            # 在线用户列表页面（单文件组件，159 行）
└── api/monitor/online/
    ├── index.ts             # API 函数封装（4 个端点）
    └── types.ts             # TypeScript 类型定义（OnlineQuery, OnlineVO）
```

---

## 四、核心实现机制 (Key Mechanisms)

### 4.1 强制踢出机制 (Force Logout)

**流程：**

```
用户点击强退按钮
  → v-hasPermi 权限校验（monitor:online:forceLogout）
  → modal.confirm() 弹出二次确认
  → 用户确认
  → await-to-js 包装 forceLogout(tokenId) 请求
  → DELETE /monitor/online/{tokenId}
  → 后端通过 Sa-Token 注销 token，删除 Redis 会话
  → 前端调用 getList() 刷新列表
  → modal.msgSuccess('删除成功')
```

**关键代码模式 (Composition API)：**

```typescript
const handleForceLogout = async (row: Partial<OnlineVO>) => {
  const [err] = await to(modal.confirm('是否确认强退名称为"' + row.userName + '"的用户?') as any);
  if (!err) {
    await forceLogout(row.tokenId);
    await getList();
    modal.msgSuccess('删除成功');
  }
};
```

**设计要点：**
- `await-to-js` 的 `to()` 函数将 Promise 转为 `[error, result]` 元组，避免 try/catch 嵌套
- `modal.confirm` 返回值在用户点击"取消"或关闭时为 rejected Promise → `err` 为非空，跳过后续逻辑
- 强退成功后先刷新列表再弹提示，确保数据一致性

### 4.2 会话列表展示 (Session List Display)

**数据流：**

```
onMounted → getList()
  → loading = true
  → list(queryParams) → GET /monitor/online/list
  → onlineList = res.data.rows
  → total = res.data.total
  → loading = false

Template:
  → onlineList.slice((pageNum-1)*pageSize, pageNum*pageSize)  ← 客户端分页
```

**分页策略说明：**

当前实现采用客户端分页模式。`getList()` 一次性获取全部数据存入 `onlineList`，分页切换通过 template 中 `.slice()` 计算完成，不触发额外网络请求。

**表格列定义（11 列）：**

| 序号 | 列标签 | 字段 | 特殊处理 |
|------|--------|------|---------|
| 1 | 序号 | — | 模板计算 `(pageNum-1) * pageSize + $index + 1` |
| 2 | 会话编号 | tokenId | show-overflow-tooltip |
| 3 | 登录名称 | userName | show-overflow-tooltip |
| 4 | 客户端 | clientKey | show-overflow-tooltip |
| 5 | 设备类型 | deviceType | `dict-tag` 组件，字典 `sys_device_type` |
| 6 | 所属部门 | deptName | show-overflow-tooltip |
| 7 | 主机 | ipaddr | show-overflow-tooltip |
| 8 | 登录地点 | loginLocation | show-overflow-tooltip |
| 9 | 操作系统 | os | show-overflow-tooltip |
| 10 | 浏览器 | browser | show-overflow-tooltip |
| 11 | 登录时间 | loginTime | `parseTime()` 工具函数格式化 |
| 12 | 操作 | — | 固定列，含强退按钮 |

### 4.3 搜索与重置 (Search & Reset)

**搜索流程：**

```
handleQuery()
  → pageNum = 1（重置到第一页）
  → getList() 发起请求
```

**重置流程：**

```
resetQuery()
  → queryFormRef.resetFields() 清空表单
  → handleQuery() 重新查询
```

- 搜索框支持 Enter 键触发（`@keyup.enter="handleQuery"`）
- `clearable` 属性支持一键清空输入框
- 表单绑定 `queryFormRef` 用于 `resetFields()` 调用

### 4.4 权限控制 (Permission Control)

| 功能点 | 权限标识 | 实现方式 |
|--------|---------|---------|
| 页面访问 | `monitor:online:list` | 路由 meta 配置（非本文件内） |
| 强退按钮可见性 | `monitor:online:forceLogout` | `v-hasPermi="['monitor:online:forceLogout']"` |

---

## 五、API 端点 (API Endpoints)

| 方法 | 路径 | 用途 | 前端函数 |
|------|------|------|---------|
| GET | `/monitor/online/list` | 分页查询在线用户 | `list(query)` |
| DELETE | `/monitor/online/{tokenId}` | 强退指定会话 | `forceLogout(tokenId)` |
| GET | `/monitor/online` | 获取当前用户设备列表 | `getOnline()` |
| DELETE | `/monitor/online/myself/{tokenId}` | 删除当前用户设备 | `delOnline(tokenId)` |

> 注意：v6 当前页面仅使用了 `list` 和 `forceLogout`。`getOnline` 和 `delOnline` 已封装但未在当前页面中使用，可能预留给后续"我的设备"功能或其他页面。

---

## 六、依赖关系 (Dependencies)

### 组件依赖

- `pagination` — 全局注册的分页组件
- `dict-tag` — 全局注册的字典标签组件
- `el-card`, `el-form`, `el-input`, `el-button`, `el-table`, `el-tooltip` — Element Plus

### 工具依赖

| 导入路径 | 用途 |
|---------|------|
| `@/api/monitor/online` | `list`, `forceLogout` API 函数 |
| `@/api/monitor/online/types` | `OnlineQuery`, `OnlineVO` 类型 |
| `@/plugins/modal` | `modal.confirm`, `modal.msgSuccess` |
| `@/utils/dict` | `useDict` 字典数据 hook |
| `@/utils/ruoyi` | `parseTime` 时间格式化 |
| `await-to-js` | `to()` 异步错误包装 |

### 字典依赖

- `sys_device_type`：设备类型字典，值包括 `pc`（PC端）、`app`（移动端）、`wx`（微信）

---

## 七、v5 → v6 变更要点 (Migration Notes)

| 维度 | v5 (Options API) | v6 (Composition API) |
|------|-------------------|----------------------|
| 组件语法 | `defineComponent` + Options API | `<script setup>` + Composition API |
| 异步错误处理 | `try/catch` | `await-to-js` (`to()`) |
| 样式方案 | 全局 SCSS import | `@use` 模块化 + page-shell mixin |
| 分页方式 | 服务端分页 | 客户端分页 (slice) |
| 权限指令 | `v-hasPermi` | `v-hasPermi`（一致） |
| 字典获取 | `useDict` | `useDict` + `toRefs`（一致） |
| 新增字段 | — | `clientKey`, `deviceType`（表格展示，types.ts 待同步） |
