# 011-登录日志 - 技术方案 (plan.md)

**模块编号：** 011
**模块名称：** 登录日志 (Login Log Management)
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
| 模式 | 纯查询模式 (Query-only)，无新增/编辑表单 |

### 1.2 关键依赖

| 依赖 | 版本 | 在本模块中的作用 |
|------|------|----------------|
| Vue 3 | 3.5.40 | Composition API + `<script setup>` 语法 |
| TypeScript | ^6.0.3 | 类型定义与编译期检查 |
| Element Plus | 2.14.3 | el-table, el-form, el-select, el-input, el-date-picker, el-card, el-button |
| Axios | 1.18.1 | HTTP 请求（通过 `@/utils/request` 封装） |

### 1.3 v6 相比 v5 关键变更

| 变更项 | v5 | v6 | 影响 |
|--------|-----|-----|------|
| 组件语法 | Options API (`data`, `methods`, `computed`) | Composition API (`<script setup name="LoginInfo">`) | 逻辑组织方式变化，hooks 替代 mixins |
| 样式方案 | Tailwind CSS | UnoCSS (Wind3) | 原子类名变化，page-shell mixin 重构 |
| 代码检查 | ESLint | oxlint | 无业务影响 |
| 加载状态 | 手动 `this.loading = true/false` | `useLoading` composable | 统一 `withLoading` 包装异步操作 |
| 日期范围 | 手动管理 `dateRange` → `params.beginTime/endTime` | `useDateRangeQuery` composable | 自动映射日期范围到查询参数 |
| 表格排序 | 手动 `el-table` sort-change 事件处理 | `useTableSortQuery` composable | 排序参数自动注入 `queryParams` |
| 搜索重置 | 手动重置各字段 | `useSearchReset` composable | 统一重置逻辑，支持 `resetExtras` |
| 表格选择 | 手动 `selection-change` 事件处理 | `useTableSelection` composable | 提供 `ids`, `single`, `multiple` 响应式计算属性 |

---

## 二、宪法合规检查

| 宪法原则 | 状态 | 说明 |
|---------|------|------|
| 简单优于复杂 | ✅ | 纯查询模式，单页面，无表单弹窗，无路由参数联动。逻辑通过 6 个 composable hooks 复用 |
| 约定优于配置 | ✅ | 遵循项目目录结构、API 命名前缀（`list`/`del`/`clean`/`unlock`），导出使用 `requestDownload` 内联调用 |
| TypeScript 优先 | ✅ | 所有 API 函数、响应式数据均有明确类型定义（`LoginInfoVO`, `LoginInfoQuery`） |
| Composition API 优先 | ✅ | 组件使用 `<script setup name="LoginInfo">` 语法，6 个 composable hooks 复用逻辑 |
| 安全优于便利 | ✅ | 所有删除/清空/解锁操作均有 `modal.confirm` 二次确认 |
| 权限驱动 | ✅ | `v-hasPermi` 指令控制所有操作按钮（删除、清空、解锁、导出），权限标识与后端一致 |
| 组件化设计 | ✅ | 通过 hooks 将查询/选择/排序/日期逻辑从组件中分离 |

---

## 三、数据模型

### 3.1 核心 TypeScript 类型

详见 `src/api/monitor/loginInfo/types.ts`（20 行）。以下为关键类型摘要：

```typescript
// 登录日志列表返回 — 实现 FR-011-001 ~ FR-011-010
interface LoginInfoVO {
  infoId: string | number;     // 访问编号
  tenantId: string | number;   // 租户编号
  userName: string;             // 用户名称
  status: string;               // 登录状态 ('0'=成功, '1'=失败)
  ipaddr: string;               // 登录 IP 地址
  loginLocation: string;        // 登录地点（后端 IP 库解析）
  browser: string;              // 浏览器名称 + 版本（后端 User-Agent 解析）
  os: string;                   // 操作系统名称 + 版本（后端 User-Agent 解析）
  clientKey: string;            // 客户端标识（注：类型定义中暂缺，运行时由后端返回）
  deviceType: string;           // 设备类型（注：类型定义中暂缺，运行时由后端返回）
  msg: string;                  // 描述信息（如失败原因）
  loginTime: string;            // 登录时间
}

// 登录日志查询参数 — 实现 FR-011-001 ~ FR-011-006
interface LoginInfoQuery extends PageQuery {
  ipaddr: string;               // IP 地址筛选
  userName: string;             // 用户名称筛选
  status: string;               // 登录状态筛选
  orderByColumn: string;        // 排序字段（默认 'loginTime'）
  isAsc: string;                // 排序方向（默认 'descending'）
}
```

### 3.2 字典依赖

| 字典键 | 用途 | 数据格式 | 加载方式 |
|--------|------|---------|---------|
| `sys_common_status` | 登录状态下拉选项 + 表格列 Tag 渲染 | `{ label, value }` — `'0'`=成功, `'1'`=失败 | `useDict('sys_common_status')` |
| `sys_device_type` | 设备类型列 Tag 渲染 | `{ label, value }` — 如 `'pc'`=电脑, `'mobile'`=移动端 | `useDict('sys_device_type')` |

### 3.3 跨模块类型引用

| 类型 | 来源模块 | 使用场景 |
|------|---------|---------|
| `PageQuery` | `types/global.d.ts` | LoginInfoQuery 的基类型（pageNum, pageSize） |
| `PageResult<T>` | `api/types.ts` | `list()` 的分页返回类型 |
| `AxiosPromise<T>` | `utils/api-types.ts` | API 函数的返回值类型包装 |

---

## 四、接口契约

### 4.1 API 函数清单

全部定义在 `src/api/monitor/loginInfo/index.ts`（37 行）。

| 函数 | 方法 | 端点 | 实现需求 |
|------|------|------|---------|
| `list(query)` | GET | `/monitor/loginInfo/list` | FR-011-001~006 |
| `delLoginInfo(infoId)` | DELETE | `/monitor/loginInfo/{infoId}` | FR-011-011~014 |
| `cleanLoginInfo()` | DELETE | `/monitor/loginInfo/clean` | FR-011-012~013 |
| `unlockLoginInfo(userName)` | GET | `/monitor/loginInfo/unlock/{userName}` | FR-011-015~018 |

### 4.2 消费的外部工具函数

| 函数 | 来源 | 用途 |
|------|------|------|
| `useDict('sys_common_status', 'sys_device_type')` | `utils/dict` | 获取登录状态和设备类型字典，渲染 el-select 选项和 dict-tag |
| `parseTime(time)` | `utils/ruoyi` | 表格登录时间列格式化 |
| `requestDownload(url, params, filename)` | `utils/request` | 导出 Excel 文件下载 |
| `modal.confirm(msg)` | `plugins/modal` | 删除、清空、解锁操作的二次确认 |
| `modal.msgSuccess(msg)` | `plugins/modal` | 操作成功提示 |

### 4.3 API 请求/响应格式

```
GET /monitor/loginInfo/list?pageNum=1&pageSize=10&ipaddr=192.168.1.100&status=0&beginTime=2026-08-01&endTime=2026-08-10&orderByColumn=loginTime&isAsc=descending
→ { code: 200, data: { total: 256, rows: [LoginInfoVO, ...] } }

DELETE /monitor/loginInfo/1,2,3
→ { code: 200, msg: "删除成功" }

DELETE /monitor/loginInfo/clean
→ { code: 200, msg: "清空成功" }

GET /monitor/loginInfo/unlock/zhangsan
→ { code: 200, msg: "解锁成功" }

GET /monitor/loginInfo/export?ipaddr=...&userName=...&status=...
→ Response: blob (application/vnd.openxmlformats-officedocument.spreadsheetml.sheet)
```

---

## 五、实现策略

### 5.1 组件树

```
views/monitor/logininfo/
└── index.vue                         # 登录日志列表主页面（275 行）
    ├── el-card (search-wrap)        # 搜索筛选区域（可折叠）
    │   └── el-form (query)          # 四个筛选条件 + 搜索/重置按钮
    │       ├── el-input (ipaddr)    # 登录地址
    │       ├── el-input (userName)  # 用户名称
    │       ├── el-select (status)   # 状态（sys_common_status 字典）
    │       ├── el-date-picker (dateRange)  # 登录时间范围
    │       └── el-button × 2        # 搜索 + 重置
    ├── el-card (table-panel)        # 表格区域
    │   ├── toolbar-actions          # 删除/清空/解锁/导出按钮 + RightToolbar
    │   ├── el-table                 # 登录日志列表（多选 + 11 列）
    │   └── Pagination               # 分页组件
    └── (无弹窗 — 纯查询模式)

依赖组件:
├── components/DictTag/index.vue     # 字典标签渲染（状态列、设备类型列）
├── components/Pagination/index.vue  # 分页组件
└── components/RightToolbar/index.vue # 表格右侧工具栏（搜索折叠）
```

### 5.2 Composable Hooks 使用矩阵

| Hook | 来源 | 解决的问题 |
|------|------|-----------|
| `useLoading` | `hooks/async/useLoading` | 统一管理异步操作 loading 状态，`withLoading` 包装 `getList`，防止重复请求（NFR-011-002） |
| `useDateRangeQuery` | `hooks/form/useDateRangeQuery` | 将 `dateRange` 自动映射为 `queryParams.params.beginTime` 和 `queryParams.params.endTime`，提供 `applyDateRange` 和 `resetDateRange`（NFR-011-004） |
| `useSearchReset` | `hooks/form/useSearchReset` | 搜索表单重置 + 查询参数恢复 + 自动触发查询（NFR-011-003） |
| `useSearchToggle` | `hooks/form/useSearchToggle` | 搜索区域折叠/展开状态管理 |
| `useTableSelection` | `hooks/table/useTableSelection` | 表格多选状态管理，提供 `ids`/`selectedRows`/`single`/`multiple` 响应式计算属性（NFR-011-006） |
| `useTableSortQuery` | `hooks/table/useTableSortQuery` | 表格排序管理，`defaultSort` 默认按 `loginTime` 降序，`handleSortChange` 更新 `queryParams.orderByColumn` 和 `queryParams.isAsc`（NFR-011-005） |

### 5.3 关键算法

**5.3.1 日期范围查询映射（useDateRangeQuery）**

```
dateRange: [string, string] | []    ← 用户选择或重置
        ↓ applyDateRange(queryParams)
queryParams.params.beginTime = dateRange[0]   // "YYYY-MM-DD HH:mm:ss"  开始时间 00:00:00
queryParams.params.endTime   = dateRange[1]   // "YYYY-MM-DD HH:mm:ss"  结束时间 23:59:59
        ↓
GET /monitor/loginInfo/list?beginTime=...&endTime=...

重置时: resetDateRange() → dateRange = [] → beginTime/endTime 为空，后端返回全部数据
```

**5.3.2 表格排序映射（useTableSortQuery）**

```
el-table @sort-change → handleSortChange({ prop, order })
        ↓
若 order 有值:  queryParams.orderByColumn = prop
               queryParams.isAsc = order               // 'ascending' | 'descending'
若 order 为 null (取消排序): 不附加排序参数

defaultSort = { prop: 'loginTime', order: 'descending' }  ← 传给 el-table 的 :default-sort
        ↓
onMounted → getList() → list(queryParams) 请求中携带 orderByColumn=loginTime&isAsc=descending
```

**5.3.3 搜索重置流程（useSearchReset）**

```
handleQuery() → queryParams.pageNum = 1 → getList()

resetQuery() → queryFormRef.resetFields()
            → 恢复 queryParams 初始值
            → resetExtras():  resetDateRange()   ← 清空日期选择器
            → afterReset():   resetSort()         ← 恢复默认排序
            → getList()
```

**5.3.4 删除操作流程**

```
handleDelete(row?) →
  1. infoIds = row?.infoId || ids.value          ← 单行删除 / 批量删除
  2. await modal.confirm('是否确认删除...')
  3. await delLoginInfo(infoIds)                 ← DELETE /monitor/loginInfo/{infoIds}
  4. await getList()                             ← 刷新列表
  5. modal.msgSuccess('删除成功')
```

**5.3.5 解锁操作流程**

```
handleUnlock() →
  1. username = selectedRows.value.map(item => item.userName)  ← 收集所有选中用户名
  2. await modal.confirm('是否确认解锁用户"' + username + '"数据项?')
  3. await unlockLoginInfo(username)             ← GET /monitor/loginInfo/unlock/{username}
  4. modal.msgSuccess('用户' + username + '解锁成功')
```

**5.3.6 导出操作流程**

```
handleExport() →
  requestDownload(
    'monitor/loginInfo/export',                 ← 导出端点
    { ...queryParams.value },                   ← 携带当前查询条件
    `logininfo_${new Date().getTime()}.xlsx`    ← 文件名含时间戳
  )
```

### 5.4 错误处理策略

| 场景 | 策略 | 实现 |
|------|------|------|
| API 请求失败 | 统一 Axios 响应拦截器处理，显示错误提示 | `@/utils/request` 全局错误处理 |
| 删除确认取消 | `modal.confirm` 返回 err 被忽略，不发送请求 | `index.vue` 236 行: `await modal.confirm(...)` |
| 清空确认取消 | 同上 | `index.vue` 243 行 |
| 解锁确认取消 | 同上 | `index.vue` 251 行 |
| 字典加载失败 | `useDict` 内部 catch，dict 为空数组，下拉选项不渲染 | `utils/dict.ts` |
| 导出请求失败 | Axios blob 拦截器处理，显示错误提示 | `utils/request.ts` download 函数 |

### 5.5 权限控制实现

所有操作按钮通过 `v-hasPermi` 指令控制可见性：

| 权限标识 | 控制范围 |
|---------|---------|
| `monitor:logininfo:remove` | 工具栏"删除"按钮 + 工具栏"清空"按钮 |
| `monitor:logininfo:unlock` | 工具栏"解锁"按钮 |
| `monitor:logininfo:export` | 工具栏"导出"按钮 |

注意：工具栏"删除"和"解锁"按钮除权限控制外，还受表格选中状态约束：
- **删除按钮**: `:disabled="multiple"` — `multiple` 为 true 时（未选中任何行时）禁用
- **解锁按钮**: `:disabled="single"` — `single` 为 true 时（未选中行时）禁用

---

## 六、文件清单

### 6.1 模块内文件（绝对路径）

| 文件 | 用途 | 行数 | 实现需求 |
|------|------|------|---------|
| `src/views/monitor/logininfo/index.vue` | 登录日志列表主页面：搜索、表格、删除/清空/解锁/导出 | 275 | FR-011-001 ~ FR-011-021 |
| `src/api/monitor/loginInfo/index.ts` | 登录日志 API 封装（4 个函数） | 37 | 所有 FR 的 API 调用层 |
| `src/api/monitor/loginInfo/types.ts` | 登录日志 TypeScript 类型定义 | 20 | 所有类型契约 |

### 6.2 跨模块使用的共享组件/工具

| 文件 | 用途 |
|------|------|
| `src/components/DictTag/index.vue` | 字典标签渲染（状态列、设备类型列） |
| `src/components/Pagination/index.vue` | 分页组件 |
| `src/components/RightToolbar/index.vue` | 表格右侧工具栏（搜索折叠/刷新） |
| `src/hooks/async/useLoading.ts` | 异步 loading 状态管理 |
| `src/hooks/form/useDateRangeQuery.ts` | 日期范围→查询参数映射 |
| `src/hooks/form/useSearchReset.ts` | 搜索重置逻辑 |
| `src/hooks/form/useSearchToggle.ts` | 搜索折叠切换 |
| `src/hooks/table/useTableSelection.ts` | 表格多选管理（ids / single / multiple） |
| `src/hooks/table/useTableSortQuery.ts` | 表格排序管理（defaultSort / handleSortChange / resetSort） |
| `src/utils/dict.ts` | `useDict()` 字典数据获取 |
| `src/utils/ruoyi.ts` | `parseTime()` 时间格式化 |
| `src/utils/request.ts` | `requestDownload()` 文件导出下载 |
| `src/plugins/modal.ts` | `modal.confirm()` 二次确认 + `modal.msgSuccess()` 操作提示 |
| `src/directive/permission/hasPermi.ts` | `v-hasPermi` 权限指令 |

### 6.3 路由配置

| 路由路径 | 组件 | 说明 |
|---------|------|------|
| `/monitor/logininfo` | `views/monitor/logininfo/index.vue` | 登录日志列表页（layout 内） |

无路由 query 参数联动。纯列表页，无详情弹窗。

---

## 七、样式策略

- 主页面使用 `@use '@/assets/styles/components/page-shell'` mixin 中的 `table-crud-page`，统一表格页面布局
- 搜索区域和表格区域各包裹在 `el-card` 中，使用 `shadow="hover"` 悬浮阴影
- 搜索面板标题区域（`.panel-heading`）支持点击折叠/展开切换，折叠状态下添加 `is-collapsed` class
- 工具栏使用 `.toolbar-shell` 弹性布局，左侧为表格标题和统计信息（`.table-heading`），右侧为操作按钮组（`.toolbar-actions`）
- 表格列文本过长时使用 `show-overflow-tooltip="true"` 属性，鼠标悬停显示完整内容
- 暗色模式通过 Element Plus CSS 变量自动适配
