# 102-demo - 功能规格 (spec.md)

**模块编号：** 102
**模块名称：** 演示案例 (Demo)
**所属模块：** 演示案例 (Demo)
**版本：** 6.0.0 (plus-ui)
**最后更新：** 2026-08-10

---

## 一、模块概述

### 1.1 定位

演示案例模块为 RuoYi-Vue-Plus v6 系统提供开发参考和功能演示页面，展示框架内置的业务能力（缓存、分布式锁、限流、数据加解密、脱敏、短信、邮件等）的具体使用方式。同时提供测试单 CRUD 和测试树组件两个基础示例页面，作为代码生成器和自定义页面开发的参考模板。

在 v6 版本中，演示案例模块延续了 v5 的结构和功能，保持了标准的 CRUD 页面模式和树形组件演示。

### 1.2 解决的问题

- 开发者需要一个功能参考，了解框架内置能力的实际用法（缓存操作、加解密、脱敏等）
- 新项目开发需要一个标准的 CRUD 页面模板作为起步参考
- 树形组件（Tree Table, Tree Select）的使用需要一个可运行的演示
- 测试单和测试树提供了真实的数据库交互示例（查询、新增、修改、删除、导出）

### 1.3 范围

**包含：**
- 测试单（Demo）CRUD 页面：列表查询、搜索筛选、新增、修改、删除、批量删除、导出 Excel
- 测试树（Tree）管理页面：树形列表展示、展开/折叠切换、新增子节点、修改、删除
- 后端功能演示入口（缓存、锁、限流、加密、脱敏、短信、邮件等）
- 权限控制（v-hasPermi 指令）在演示页面中的标准用法
- 标准化的表单验证、分页、loading 状态管理
- 通用 Hook 的使用示例（useLoading, useFormDialog, useSearchReset, useSearchToggle, useTableSelection, useTreeTableExpand）

**不包含：**
- 后端功能演示的具体实现逻辑（缓存操作、加解密算法等由后端接口处理）
- 实际业务数据的管理
- 演示案例的后端 API 开发（由 RuoYi-Vue-Plus 后端提供）

---

## 二、用户故事

### US-102-01：开发者查看测试单 CRUD 示例
作为**开发者**，我可以通过菜单"演示案例"下的"测试单"入口，查看一个完整的 CRUD 页面实现，包括搜索筛选、分页列表、新增/修改表单、删除确认、权限控制和导出 Excel 功能，作为开发新业务页面的参考模板。

### US-102-02：开发者查看树形组件演示
作为**开发者**，我可以通过菜单"演示案例"下的"测试树"入口，查看树形表格的完整实现，包括树形数据加载（handleTree 工具）、树节点展开/折叠、el-tree-select 选择父节点、层级数据管理等功能。

### US-102-03：管理员体验框架功能演示
作为**管理员**，我可以进入演示案例模块，通过后端提供的演示接口，体验框架内置的业务能力，包括缓存读写、分布式锁、接口限流、数据加解密、敏感数据脱敏、短信发送、邮件发送等。

---

## 三、功能需求

### 3.1 测试单 CRUD（demo/demo）

| 编号 | 需求描述 | 来源文件 |
|------|---------|---------|
| FR-102-001 | 系统 MUST 提供测试单列表页面，以 el-table 展示 `id`、`deptId`、`userId`、`orderNum`、`testKey`、`value` 字段 | `index.vue` 63-99 行 |
| FR-102-002 | 系统 MUST 支持通过 `testKey` 和 `value` 字段进行搜索筛选 | `index.vue` 10-21 行 |
| FR-102-003 | 系统 MUST 在列表顶部操作栏提供"新增"按钮（权限标识 `demo:demo:add`）、"修改"按钮（`demo:demo:edit`）、"删除"按钮（`demo:demo:remove`）、"导出"按钮（`demo:demo:export`） | `index.vue` 32-57 行 |
| FR-102-004 | 系统 MUST 支持表格行多选（el-table-column type="selection"），修改和删除按钮在单选/多选状态下动态禁用 | `index.vue` 70, 40, 50 行 |
| FR-102-005 | 系统 MUST 通过 el-dialog 弹窗提供新增/修改测试单的表单，包含 `deptId`、`userId`、`orderNum`、`testKey`、`value` 五个输入字段，均为必填（required） | `index.vue` 110-134, 177-184 行 |
| FR-102-006 | 系统 MUST 在表单提交时进行 validate 校验，通过后根据 `form.id` 是否存在决定调用 addDemo 或 updateDemo API | `index.vue` 246-260 行 |
| FR-102-007 | 系统 MUST 支持分页查询，默认每页 10 条，通过 Pagination 组件切换页码和每页条数 | `index.vue` 101-107, 168-170 行 |
| FR-102-008 | 系统 MUST 支持导出 Excel 功能，调用 `requestDownload` 工具函数导出当前查询条件下的数据为 xlsx 文件 | `index.vue` 272-280 行 |
| FR-102-009 | 系统 MUST 在删除操作前通过 `modal.confirm` 弹出二次确认对话框 | `index.vue` 263-269 行 |
| FR-102-010 | 系统 MUST 在页面加载时自动调用 getList 获取列表数据 | `index.vue` 282-284 行 |

### 3.2 测试树管理（demo/tree）

| 编号 | 需求描述 | 来源文件 |
|------|---------|---------|
| FR-102-011 | 系统 MUST 提供测试树列表页面，以 el-table 的 tree-props 模式展示层级树形数据，列包含 `parentId`、`deptId`、`userId`、`treeName` | `tree/index.vue` 42-81 行 |
| FR-102-012 | 系统 MUST 在数据加载后通过 `handleTree()` 工具函数将扁平数据转为树形结构 | `tree/index.vue` 125, 188-193 行 |
| FR-102-013 | 系统 MUST 支持通过 `treeName` 字段进行搜索筛选 | `tree/index.vue` 10-25 行 |
| FR-102-014 | 系统 MUST 在操作栏提供"新增"按钮（`demo:tree:add`），支持在任意节点下新增子节点 | `tree/index.vue` 34-35 行 |
| FR-102-015 | 系统 MUST 提供"展开/折叠"按钮，通过 `useTreeTableExpand` Hook 统一控制所有树节点展开或折叠 | `tree/index.vue` 37, 142-145 行 |
| FR-102-016 | 系统 MUST 在每行操作列提供"新增"、"修改"（`demo:tree:edit`）、"删除"（`demo:tree:remove`）按钮 | `tree/index.vue` 56-79 行 |
| FR-102-017 | 系统 MUST 在新增/修改弹窗中使用 el-tree-select 组件提供父节点选择，下拉数据通过 `getTreeselect()` 获取，包含"顶级节点"虚拟根节点 | `tree/index.vue` 87-95, 197-203 行 |
| FR-102-018 | 系统 MUST 在新增时自动设置 `form.parentId` 为当前选中行 ID 或 0（顶级） | `tree/index.vue` 225-233 行 |
| FR-102-019 | 系统 MUST 在删除前通过 `modal.confirm` 弹出二次确认对话框 | `tree/index.vue` 265-271 行 |

### 3.3 功能演示入口集合

| 编号 | 需求描述 |
|------|---------|
| FR-102-020 | 系统 SHALL 提供功能演示入口集合页面，包含至少以下演示功能入口：缓存操作演示（Cache）、分布式锁演示（Lock）、接口限流演示（RateLimit）、数据加解密演示（Encrypt）、敏感数据脱敏演示（Sensitive）、短信发送演示（SMS）、邮件发送演示（Mail） |
| FR-102-021 | 各功能演示入口 SHALL 通过后端 API 完成实际功能（如 `/demo/cache/*`、`/demo/rateLimit/*` 等），前端负责请求触发和结果展示 |

> 注：FR-102-020 和 FR-102-021 的功能演示入口页面在 v6 版本中主要由后端返回的功能菜单列表动态生成，前端 demo 模块的核心是 CRUD 示例页面。

---

## 四、关键实体

| 实体 | TypeScript 类型 | 核心字段 | 说明 |
|------|----------------|---------|------|
| TestDemo | `DemoVO` | id, deptId, userId, orderNum, testKey, value | 测试单实体，用于演示标准 CRUD 操作 |
| TestDemoForm | `DemoForm` (extends BaseEntity) | id?, deptId?, userId?, orderNum?, testKey?, value? | 测试单表单模型，所有字段可选（用于新增/修改） |
| TestDemoQuery | `DemoQuery` (extends PageQuery) | deptId?, userId?, orderNum?, testKey?, value?, pageNum, pageSize | 测试单查询参数，支持分页 |
| TestTree | `TreeVO` | id, parentId, deptId, userId, treeName, children[] | 测试树实体，包含 children 字段用于树形结构 |
| TestTreeForm | `TreeForm` (extends BaseEntity) | id?, parentId?, deptId?, userId?, treeName? | 测试树表单模型 |
| TestTreeQuery | `TreeQuery` | parentId?, deptId?, userId?, treeName? | 测试树查询参数 |

### API 端点

| 端点 | 方法 | 说明 | 权限标识 |
|------|------|------|---------|
| `/demo/demo/list` | GET | 查询测试单分页列表 | demo:demo:list |
| `/demo/demo/{id}` | GET | 查询测试单详情 | demo:demo:query |
| `/demo/demo` | POST | 新增测试单 | demo:demo:add |
| `/demo/demo` | PUT | 修改测试单 | demo:demo:edit |
| `/demo/demo/{id}` | DELETE | 删除测试单（支持批量） | demo:demo:remove |
| `/demo/demo/export` | GET | 导出测试单 Excel | demo:demo:export |
| `/demo/tree/list` | GET | 查询测试树列表 | demo:tree:list |
| `/demo/tree/{id}` | GET | 查询测试树详情 | demo:tree:query |
| `/demo/tree` | POST | 新增测试树节点 | demo:tree:add |
| `/demo/tree` | PUT | 修改测试树节点 | demo:tree:edit |
| `/demo/tree/{id}` | DELETE | 删除测试树节点 | demo:tree:remove |

---

## 五、验收场景

### 场景 5.1：测试单列表查询与搜索
- **Given** 系统中存在测试单数据
- **When** 管理员进入"测试单"页面
- **Then** 列表自动加载，分页显示数据
- **When** 在搜索栏输入 `testKey` 值并点击搜索
- **Then** 列表按条件筛选刷新，页码重置为第 1 页
- **When** 点击重置按钮
- **Then** 搜索条件清空，列表恢复默认查询

### 场景 5.2：新增测试单
- **Given** 管理员拥有 `demo:demo:add` 权限
- **When** 点击"新增"按钮
- **Then** 弹出新增弹窗，标题为"添加测试单"，表单为空
- **When** 填写所有必填字段并点击"确定"
- **Then** 表单通过 validate 校验，调用 addDemo API
- **And** 成功后显示"修改成功"消息，弹窗关闭，列表刷新

### 场景 5.3：修改测试单
- **Given** 管理员选中了一条测试单数据
- **When** 点击"修改"按钮（或行操作中的修改图标）
- **Then** 弹出修改弹窗，表单回显当前数据
- **When** 修改字段值并点击"确定"
- **Then** 调用 updateDemo API，成功后刷新列表

### 场景 5.4：删除测试单（含二次确认）
- **Given** 管理员选中了一条或多条数据
- **When** 点击"删除"按钮
- **Then** 弹出二次确认对话框，显示"是否确认删除测试单编号为'{ids}'的数据项？"
- **When** 确认删除
- **Then** 调用 delDemo API，成功后刷新列表

### 场景 5.5：导出 Excel
- **Given** 管理员拥有 `demo:demo:export` 权限
- **When** 点击"导出"按钮
- **Then** 触发文件下载，下载文件名格式为 `demo_{timestamp}.xlsx`
- **And** 导出内容为当前查询条件下的数据

### 场景 5.6：测试树展开/折叠
- **Given** 测试树页面已加载，树默认全部展开
- **When** 点击"展开/折叠"按钮
- **Then** 所有树节点切换为折叠状态
- **When** 再次点击
- **Then** 所有树节点切换为展开状态

### 场景 5.7：测试树新增子节点
- **Given** 管理员在树表格中选择了一个节点行
- **When** 点击该行的"新增"按钮
- **Then** 弹出新增弹窗，`parentId` 自动设置为选中的节点 ID
- **And** el-tree-select 下拉框已加载树形选项，默认选中当前父节点

### 场景 5.8：搜索面板折叠
- **Given** 测试单页面或测试树页面已加载
- **When** 点击搜索面板标题栏"筛选条件"
- **Then** 搜索面板折叠，隐藏筛选表单
- **When** 再次点击
- **Then** 搜索面板展开

---

## 六、非功能需求

| 编号 | 需求描述 |
|------|---------|
| NFR-102-001 | 列表查询的 loading 状态 MUST 通过 `useLoading` Hook 管理（`withLoading` 包装异步操作），在请求期间显示 el-table 的 v-loading 遮罩 |
| NFR-102-002 | 表单提交的按钮 loading 状态 MUST 通过 `buttonLoading` ref 控制，防止重复提交 |
| NFR-102-003 | 多选删除 MUST 支持批量操作，一次请求传入多个 ID 数组 |
| NFR-102-004 | 树形数据转换 MUST 使用项目统一的 `handleTree()` 工具函数（位于 `@/utils/ruoyi`） |
| NFR-102-005 | 所有权限按钮 MUST 使用 `v-hasPermi` 指令进行控制，确保无权限用户不可见 |
| NFR-102-006 | 分页参数命名 MUST 遵循项目约定：`pageNum`（页码）、`pageSize`（每页条数） |

---

## 七、依赖

| 依赖项 | 编号 | 类型 | 说明 |
|--------|------|------|------|
| demo/demo API | `src/api/demo/demo/index.ts` | API 依赖 | 测试单 CRUD 接口（listDemo, getDemo, addDemo, updateDemo, delDemo） |
| demo/tree API | `src/api/demo/tree/index.ts` | API 依赖 | 测试树 CRUD 接口（listTree, getTree, addTree, updateTree, delTree） |
| TypeScript 类型 | `src/api/demo/demo/types.ts`, `src/api/demo/tree/types.ts` | 类型依赖 | DemoVO/DemoForm/DemoQuery, TreeVO/TreeForm/TreeQuery |
| useLoading Hook | `src/hooks/async/useLoading.ts` | Hook 依赖 | 管理 loading 状态和 withLoading 包装 |
| useFormDialog Hook | `src/hooks/dialog/useFormDialog.ts` | Hook 依赖 | 管理弹窗状态（visible, title）、表单重置、打开/关闭 |
| useSearchReset Hook | `src/hooks/form/useSearchReset.ts` | Hook 依赖 | 管理搜索表单的重置逻辑 |
| useSearchToggle Hook | `src/hooks/form/useSearchToggle.ts` | Hook 依赖 | 管理搜索面板的折叠/展开状态 |
| useTableSelection Hook | `src/hooks/table/useTableSelection.ts` | Hook 依赖 | 管理表格多选（ids, single, multiple） |
| useTreeTableExpand Hook | `src/hooks/tree/useTreeTableExpand.ts` | Hook 依赖 | 管理树形表格的展开/折叠状态 |
| handleTree 工具 | `src/utils/ruoyi.ts` | 工具依赖 | 将扁平数组转为树形结构 |
| modal 插件 | `src/plugins/modal.ts` | 工具依赖 | 提供 msgSuccess 和 confirm 方法 |
| requestDownload 工具 | `src/utils/request.ts` | 工具依赖 | 文件下载功能 |
| Pagination 组件 | `src/components/Pagination/` | 组件依赖 | 通用分页组件 |
| RightToolbar 组件 | `src/components/RightToolbar/` | 组件依赖 | 表格右侧工具栏 |
| v-hasPermi 指令 | `src/directive/permission/` | 指令依赖 | 权限按钮控制 |
| 路由/菜单系统 | 后端动态路由 | 路由依赖 | "测试单"和"测试树"菜单通过后端 getRouters() 返回 |

---

## 八、待澄清事项

- [NEEDS CLARIFICATION] FR-102-020: v6 版本中功能演示入口（缓存/锁/限流/加密等）的具体页面实现方式是否与 v5 一致？当前 v6 前端 demo 目录仅包含 `demo` 和 `tree` 两个子页面。
- [NEEDS CLARIFICATION] FR-102-008: 导出功能的 URL 路径 `demo/demo/export` 是否与后端实际路径一致？是否需要在导出前传递完整的查询参数？
