# 101-工作流管理 - 功能规格 (spec.md)

**模块编号：** 101
**模块名称：** 工作流管理 (Workflow Management)
**所属模块：** 系统工具 (System Tools)
**版本：** 6.0.0 (plus-ui)
**技术栈：** Warm-Flow 工作流引擎 + Vue 3 + Element Plus
**最后更新：** 2026-08-10

---

## 一、模块概述

### 1.1 定位

工作流管理模块基于 Warm-Flow 轻量级国产工作流引擎，为 RuoYi-Vue-Plus-UI 提供完整的 BPM 流程管理前端界面。该模块涵盖流程分类、流程定义、流程实例、任务管理、SpEL 表达式管理以及请假流程示例，适用于各类审批场景。

v6 版本相比 v5 的重大变化：任务管理从单一标签页拆分为 5 个独立页面（待办任务 / 已办任务 / 抄送任务 / 我的单据 / 全部待办），新增了流程实例的流程追踪图（iframe 嵌入 Warm-Flow 流程图）、用户选择器弹窗、办理人修改、催办等批量操作，以及 `approvalButton` / `submitVerify` / `approvalRecord` 三个共享流程组件。

### 1.2 解决的问题

- 管理员需要分类组织和管理流程定义，支持流程的导入、导出、发布、版本管理
- 审批人需要查看和处理待办任务，支持办理（通过 / 驳回）、委派、转办、加签、减签、终止等完整任务操作
- 发起人需要查看自己的流程单据、追踪流程进度（流程追踪图）
- 超级管理员需要监控全部待办任务，支持修改办理人和批量催办
- 需要 SpEL 表达式引擎支持流程条件节点的动态判断
- 需要请假审批完整示例作为业务参考

### 1.3 范围

**包含：**
- 流程分类管理（树形表格 CRUD，支持父子级分类）
- 流程定义管理（CRUD + 左侧分类树筛选 + 已发布 / 未发布 Tab，部署 JSON 流程文件，导出 JSON，发布 / 取消发布，激活 / 挂起，复制流程，链接到 Warm-Flow 设计器）
- Warm-Flow 流程设计器集成（iframe 嵌入后端 `/warm-flow-ui/index.html`，Token 认证，postMessage 关闭通信）
- 流程实例管理（左侧分类树 + 运行中 / 已完成 Tab，用户选择器筛选申请人，流程追踪图弹窗，撤销 / 作废 / 删除操作）
- 待办任务（用户选择器筛选申请人，办理 / 驳回弹窗含下一节点选择、审批意见）
- 已办任务（查看详情，审批记录）
- 抄送任务（查看详情）
- 我的单据（左侧分类树筛选，撤销 / 删除）
- 全部待办（待办 / 已办 Tab，修改办理人批量操作，催办批量操作）
- SpEL 表达式管理（标准 CRUD 页面）
- 请假流程示例（请假列表 + 请假申请 / 编辑表单，含 `approvalButton` 组件集成，支持前端发起模式选择流程定义）

**不包含：**
- 流程设计器的内部实现（由后端 Warm-Flow-UI 项目负责）
- 流程变量独立管理页面（API 层存在 `instanceVariable` / `updateVariable` 但无独立视图）
- 动态表单设计器（`formCustom = 'Y'` 在新增定义时为 disabled 状态，未实现）

---

## 二、子模块划分

### 2.1 流程分类 (category)

**路由：** `/workflow/category`
**页面：** `src/views/workflow/category/index.vue` (279 行)
**API：** `src/api/workflow/category/index.ts`

**功能：**
- 搜索：按分类名称模糊匹配
- 树形表格：el-table 的 tree-props 实现父子级展示，支持展开 / 折叠
- 新增：通过 `el-tree-select` 选择上级分类，支持添加根分类或子分类
- 修改：回显上级分类和表单数据
- 删除：带 confirm 确认
- 权限标识：`workflow:category:list` / `query` / `add` / `edit` / `remove`

**表格列：** 分类名称 (width 260) | 显示顺序 | 创建时间 | 操作（修改 / 新增子级 / 删除）

**Hooks:** `useLoading`, `useFormDialog`, `useSearchReset`, `useSearchToggle`, `useTreeTableExpand`

**关键实现：** `handleTree(res.data, 'categoryId', 'parentId')` 将扁平数据转为树结构

### 2.2 流程定义 (processDefinition)

**路由：** `/workflow/processDefinition`
**页面：** `src/views/workflow/processDefinition/index.vue` (740 行)
**API：** `src/api/workflow/definition/index.ts`

**功能：**
- 左侧 TreePanel 分类树：点击节点筛选右侧列表
- 搜索：流程定义名称 / 流程定义编码
- 已发布 / 未发布 Tab 切换（`/workflow/definition/list` vs `/workflow/definition/unPublishList`）
- 新增流程定义弹窗：流程类别 (tree-select)、流程编码、流程名称、设计器模式 (经典 CLASSICS / 仿钉钉 MIMIC，编辑时 disabled)、autoPass 复选框 (序列化到 ext JSON)、是否动态表单 (Y/N，Y disabled)、表单路径
- 部署流程文件弹窗：分类选择 (tree-select) + el-upload drag（仅支持 JSON，自定义 http-request 构建 FormData 上传）
- 导出：下载单个定义 `.json` 文件
- 发布流程：confirm 对话框（提示原已发布版本将失效），发布后切换到"已发布" Tab
- 激活 / 挂起：el-switch 行内操作，`active(row.id, boolean)`
- 复制流程：ElMessageBox confirm，复制后切换到"未发布" Tab
- 删除流程：支持批量 / 单行删除
- 流程设计 / 查看流程：根据发布状态路由到 `/workflow/design/index`，传 `definitionId`、`disabled`、`activeName` query 参数
- 权限标识：`workflow:definition:list` / `query` / `add` / `edit` / `remove` / `import` / `export` / `publish` / `copy` / `active`

**表格列：** 选择框 | 流程定义名称 | 标识 KEY | 流程分类 | 版本号 (vX.0) | 激活状态 (el-switch) | 发布状态 (el-tag) | 操作列

**操作列按钮：** 删除流程 / 复制流程 / 流程设计 (未发布) 或 查看流程 (已发布) / 发布流程 (未发布时)

**Hooks:** `useLoading`, `useDialogState` (upload dialog), `useFormDialog` (model dialog), `useSearchReset`, `useSearchToggle`, `useTableSelection`, `useTreeCollapsed`

### 2.3 流程设计器 (design)

**路由：** `/workflow/design/index`
**页面：** `src/views/workflow/processDefinition/design.vue` (65 行)

**功能：**
- iframe 嵌入后端 Warm-Flow-UI 设计器页面
- URL 格式：`{VITE_APP_BASE_API}/warm-flow-ui/index.html?id={definitionId}&onlyDesignShow=true&Authorization=Bearer {token}&clientid={clientId}`
- postMessage 通信：监听 `event.data.method === 'close'`，关闭当前 Tab 并导航回 `/workflow/processDefinition?activeName={原Tab}`
- 通过 `defineExpose({ open })` 暴露方法供外部调用

### 2.4 流程实例 (processInstance)

**路由：** `/workflow/processInstance`
**页面：** `src/views/workflow/processInstance/index.vue` (590 行)
**API：** `src/api/workflow/instance/index.ts`

**功能：**
- 左侧 TreePanel 分类树：点击节点筛选
- 搜索：选择申请人 (el-badge + UserSelect 弹窗)、任务名称、流程定义名称、流程定义编码
- 运行中 / 已完成 Tab 切换 (`pageByRunning` vs `pageByFinish`)
- 运行中 Tab：显示激活 / 挂起状态 (el-tag)、操作列含流程追踪 / 审批记录 / 流程图 / 撤销按钮及更多下拉菜单（作废 / 删除）
- 已完成 Tab：显示结束时间列、操作列含流程追踪 / 删除 (历史)
- 流程追踪图弹窗：iframe 嵌入后端 `warmFlowChartUrl`，显示历史任务流程图
- 审批记录弹窗：展示 `flowTaskList` 时间线
- 流程图弹窗：展示 '设计中' 占位
- 撤销流程：confirm 后调用 `cancelProcessApply`
- 作废流程：ElMessageBox.prompt 输入作废原因后调用 `invalid`
- 删除：运行中调用 `deleteByInstanceIds`，已完成调用 `deleteHisByInstanceIds`
- 权限标识：`workflow:instance:list` / `remove` / `cancel` / `invalid`

**表格列：** 选择框 | 序号 | 业务编码 | 业务标题 | 流程定义名称 (vX.0) | 流程定义编码 | 流程分类 | 任务名称 | 申请人 | 版本号 | 状态 (运行中 Tab) | 流程状态 (dict-tag: `wf_business_status`) | 启动时间 | 结束时间 (已完成 Tab) | 操作

**关键组件：** `UserSelect` 弹窗 (`@/components/Selector/userSelect.vue`)，`NameDisplay` 显示创建者名称，flow-trace iframe 弹窗

### 2.5 任务管理 (task)

任务管理在 v6 中拆分为 **5 个独立页面**，每个页面有独立路由。

#### 2.5.1 待办任务 (taskWaiting)

**路由：** `/workflow/task/taskWaiting`
**页面：** `src/views/workflow/task/taskWaiting.vue` (208 行)
**API：** `pageByTaskWait` → `GET /workflow/task/pageByTaskWait`

**功能：**
- 搜索：选择申请人 + 任务名称 + 流程定义名称 + 流程定义编码
- 表格列：业务编码 | 业务标题 | 流程定义名称 | 流程定义编码 | 流程分类 | 任务名称 | 申请人 | 办理人 (UserNameDisplay) | 流程状态 | 启动时间 | 操作
- 操作列：
  - **办理 (Handle)**：打开审批弹窗 → `getNextNodeList` 获取下一节点 → 选择审批动作（通过 / 驳回）、选择驳回节点（`getBackTaskNode`）、填写审批意见 → 调用 `completeTask` 或 `backProcess`
  - 委派 / 转办 / 加签 / 减签：通过 `taskOperation(data, 'delegateTask'|'transferTask'|'addSignature'|'reductionSignature')` 统一处理
  - 终止：`terminationTask`
  - 催办：`getTask(taskId)` → `urgeTask`
- 点击业务编码链接跳转到业务详情（通过 `routerJump` 工具）

**关键组件：** `UserSelect`, `UserNameDisplay`, `TaskHandleDialog` (审批弹窗，含下一节点选择 + 审批意见)

#### 2.5.2 已办任务 (taskFinish)

**路由：** `/workflow/task/taskFinish`
**页面：** `src/views/workflow/task/taskFinish.vue` (226 行)
**API：** `pageByTaskFinish` → `GET /workflow/task/pageByTaskFinish`

**功能：**
- 搜索：同待办任务
- 表格列增加：结束时间
- 操作列：查看详情、审批记录弹窗
- 点击业务编码链接跳转

#### 2.5.3 抄送任务 (taskCopyList)

**路由：** `/workflow/task/taskCopyList`
**页面：** `src/views/workflow/task/taskCopyList.vue` (161 行)
**API：** `pageByTaskCopy` → `GET /workflow/task/pageByTaskCopy`

**功能：**
- 当前用户的抄送任务列表
- 搜索：任务名称 + 流程定义名称 + 流程定义编码
- 表格列：业务编码 | 业务标题 | 流程定义名称 | 流程定义编码 | 流程分类 | 版本号 | 任务名称 | 流程状态 | 操作 (查看)
- 操作列：查看详情按钮

#### 2.5.4 我的单据 (myDocument)

**路由：** `/workflow/task/myDocument`
**页面：** `src/views/workflow/task/myDocument.vue` (290 行)
**API：** `pageByCurrent` → `GET /workflow/instance/pageByCurrent`

**功能：**
- 左侧 TreePanel 分类树筛选
- 搜索：流程定义编码
- 运行中 / 已完成 Tab 切换
- 表格列类似 processInstance
- 操作列：流程追踪 / 审批记录 / 撤销 (运行中) / 删除
- 点击业务编码链接跳转到业务详情
- 权限标识：`workflow:myDocument:list`

#### 2.5.5 全部待办 (allTaskWaiting)

**路由：** `/workflow/task/allTaskWaiting`
**页面：** `src/views/workflow/task/allTaskWaiting.vue` (389 行)
**API：** `pageByAllTaskWait` / `pageByAllTaskFinish` → `GET /workflow/task/pageByAllTaskWait` / `GET /workflow/task/pageByAllTaskFinish`

**功能：**
- 搜索：选择申请人 + 任务名称 + 流程定义名称
- 待办任务 / 已办任务 Tab 切换
- **待办 Tab 工具栏按钮：** 修改办理人 (`updateAssignee`) / 催办 (批量 `urgeTask`)
- **已办 Tab 工具栏按钮：** 无（只读）
- 表格列：类似待办任务 + 流程版本
- 操作列：查看详情
- 权限标识：`workflow:allTask:list`

**任务管理通用权限标识：**
`workflow:task:list` / `complete` / `delegate` / `transfer` / `addSignature` / `reductionSignature` / `termination` / `urge` / `back` / `reject`

### 2.6 SpEL 表达式 (spel)

**路由：** `/workflow/spel`
**页面：** `src/views/workflow/spel/index.vue` (404 行)
**API：** `src/api/workflow/spel/index.ts`

**功能：**
- 搜索：组件名称 (componentName) + 方法名 (methodName)
- 标准分页表格，支持多选
- 新增 / 修改弹窗：组件名称、方法名、参数 (methodParams)、预览表达式值 (viewSpel)、状态 (0 正常 / 1 停用)、备注
- 删除：支持批量
- 权限标识：`workflow:spel:list` / `add` / `edit` / `remove`

**表格列：** 选择框 | 序号 | 组件名称 | 方法名 | 参数 | 预览 SpEL 值 | 状态 (dict-tag) | 操作 (编辑 / 删除)

**Hooks:** `useLoading`, `useFormDialog`, `useSearchReset`, `useSearchToggle`, `useTableSelection`

### 2.7 请假示例 (leave)

**路由：** `/workflow/leave` (列表), `/workflow/leaveEdit/index` (申请 / 编辑)
**页面：** `src/views/workflow/leave/index.vue` (304 行), `src/views/workflow/leave/leaveEdit.vue` (301 行)
**API：** `src/api/workflow/leave/index.ts`

**功能 (列表页)：**
- 搜索：请假天数范围 (startLeaveDays ~ endLeaveDays)
- 表格列：请假类型 (el-tag) | 开始时间 | 结束时间 | 请假天数 | 状态 (dict-tag: `wf_business_status`) | 创建时间 | 操作
- 操作列：编辑 (跳转到 leaveEdit) / 删除
- 新增按钮：跳转到 leaveEdit，`type=add`
- 导出：`GET /workflow/leave/export`
- 点击业务标题链接跳转 leaveEdit，`type=view`
- 权限标识：`workflow:leave:list` / `add` / `export` / `remove`

**功能 (请假表单 leaveEdit)：**
- **模式支持：** `type=add` (新增，含流程定义选择器) / `type=edit` (编辑) / `type=view` (查看，表单 disabled)
- `approvalButton` 组件集成：提供"保存"（仅新增 / 编辑保存表单不提交流程）、"提交"（保存并启动流程）、审批操作按钮（审批通过 / 驳回等，由组件根据任务状态自动显示）
- 表单字段：流程定义 (仅 add 模式，el-select)、请假类型 (el-select: 年假 / 事假 / 病假 / 婚假 / 产假 / 丧假 等)、请假时间 (el-date-picker daterange)、请假天数 (自动计算，disabled)、请假原因 (textarea)
- `submitVerify` 组件：提交前弹窗，支持选择审批人、抄送人、填写审批意见
- `approvalRecord` 组件：审批记录时间线
- 请假天数自动计算：`changeLeaveTime()` → `(endDate - startDate) / (24*60*60*1000) + 1`
- 提交流程：`startWorkFlow({ businessId, flowCode, variables })` 或 `submitAndFlowStart(form)` (后端直接发起模式)
- 业务详情跳转：通过 `workflowCommon.routerJump({ formPath, businessId, type, taskId })`

---

## 三、用户故事

### US-101-01：管理员管理流程分类
作为**管理员**，我可以在流程分类页面通过树形表格管理分类的层级结构，以便将流程定义按业务领域分类组织。

验收标准：
- 可以新增根分类或子分类（通过 el-tree-select 选择上级）
- 可以修改分类名称和排序
- 可以删除分类（二次确认）
- 树形表格支持展开 / 折叠全部节点

### US-101-02：管理员管理流程定义
作为**管理员**，我可以在左侧分类树中选择分类，查看该分类下的已发布 / 未发布流程定义，并通过部署 JSON 文件、发布、复制等方式管理流程定义的完整生命周期。

验收标准：
- 点击分类树节点后，右侧列表自动按分类筛选
- 已发布 / 未发布 Tab 切换正确
- 部署流程文件时可选择目标分类，仅支持 JSON 格式
- 发布流程时提示原已发布版本将被标记为失效
- 激活 / 挂起状态切换时，错误时自动回滚 switch 状态
- 可以导出流程定义为 JSON 文件

### US-101-03：管理员使用流程设计器
作为**管理员**，我可以在流程定义列表中点击"流程设计"按钮，跳转到 Warm-Flow 设计器页面进行可视化流程设计，完成后关闭设计器并自动返回到之前的流程定义列表。

验收标准：
- 设计器页面正常加载，iframe 嵌入 Warm-Flow-UI
- 未发布的流程可以编辑设计，已发布的流程只能查看
- 关闭设计器时自动返回流程定义列表，且保持之前的 Tab 状态

### US-101-04：管理员查看流程实例
作为**管理员**，我可以查看系统中所有运行中和已完成的流程实例，通过分类树和申请人筛选定位特定实例，并查看流程追踪图、审批记录、撤回或作废流程。

验收标准：
- 运行中 / 已完成 Tab 切换正确加载不同数据
- 用户选择器弹窗支持多选申请人
- 流程追踪弹窗展示历史流程图
- 撤销流程后实例从运行中列表移除
- 作废流程支持输入作废原因

### US-101-05：审批人处理待办任务
作为**审批人**，我可以在待办任务列表查看分配给我的任务，执行办理（通过 / 驳回）、委派、转办、加签、减签、终止、催办等操作。

验收标准：
- 待办任务列表正确加载当前用户的任务
- 办理弹窗显示下一节点列表，支持选择审批动作
- 驳回时可以选择驳回目标节点
- 委派 / 转办时可以选择目标用户
- 操作成功后任务列表自动刷新

### US-101-06：用户查看我的单据
作为**普通用户**，我可以在"我的单据"页面查看自己发起的所有流程实例，追踪流程进度，以及在未完成时撤销流程。

验收标准：
- 左侧分类树正确筛选我发起的实例
- 运行中 / 已完成 Tab 正确切换
- 可以查看流程追踪图和审批记录
- 运行中的实例可以撤销

### US-101-07：超级管理员监控全部待办
作为**超级管理员**，我可以在"全部待办"页面查看系统中所有用户的待办任务和已办任务，并可以批量修改办理人或批量催办。

验收标准：
- 待办 / 已办 Tab 正确切换
- 待办模式下显示"修改办理人"和"催办"按钮
- 批量选择任务后可以修改办理人为指定用户
- 批量催办后可查看执行结果

### US-101-08：管理员管理 SpEL 表达式
作为**管理员**，我可以管理流程中使用的 SpEL 表达式定义，维护组件名称、方法名、参数和预览值。

验收标准：
- 支持按组件名称和方法名搜索
- 新增 / 编辑弹窗表单校验正确
- 可以批量删除表达式

### US-101-09：员工发起请假流程
作为**员工**，我可以在请假页面发起请假申请，选择请假类型和时间，系统自动计算请假天数，提交后流程自动启动并生成第一个待办任务。

验收标准：
- 新增时可以选择流程定义
- 选择请假时间范围后自动计算天数
- 提交前弹窗可以选择审批人和抄送人
- 提交成功后跳转到编辑页面 (type=edit)，显示审批按钮

### US-101-10：审批人审批请假
作为**审批人**，我可以在待办任务中看到请假审批任务，点击办理后可以通过审批按钮同意或驳回请假申请。

验收标准：
- 办理跳转到请假表单编辑页面 (type=edit)
- approvalButton 根据任务状态显示对应操作按钮
- 审批通过 / 驳回后流程正常流转
- 可以查看审批记录时间线

---

## 四、功能需求

### 4.1 流程分类

| 编号 | 需求描述 | 来源文件 |
|------|---------|---------|
| FR-101-001 | 系统 MUST 以树形表格展示流程分类列表，支持按分类名称搜索 | `category/index.vue` |
| FR-101-002 | 系统 MUST 支持新增根分类和子分类（通过 el-tree-select 选择上级分类） | `category/index.vue:145-153` |
| FR-101-003 | 系统 MUST 将 `listCategory` 返回的扁平数据通过 `handleTree(categoryId, parentId)` 转为树结构 | `category/index.vue:244-249` |
| FR-101-004 | 权限标识：`workflow:category:add` / `edit` / `remove` | `category/index.vue` v-hasPermi |

### 4.2 流程定义

| 编号 | 需求描述 | 来源文件 |
|------|---------|---------|
| FR-101-005 | 系统 MUST 使用 TreePanel 组件展示左侧流程分类树，点击节点后通过 `queryParams.category` 筛选右侧列表 | `processDefinition/index.vue` handleNodeClick |
| FR-101-006 | 系统 MUST 通过 el-tabs 切换已发布 / 未发布列表，对应调用 `listDefinition` 和 `unPublishList` 两个不同 API | `processDefinition/index.vue:461-463` |
| FR-101-007 | 系统 MUST 在新增流程定义时，默认设置 `modelValue='CLASSICS'`、`formCustom='N'`，`autoPass` 默认 false 并序列化到 `form.ext` 的 JSON 中 | `processDefinition/index.vue` handleAdd / handleSubmit |
| FR-101-008 | 系统 MUST 支持通过 el-upload 上传 JSON 流程文件部署，自定义 `http-request` 构建 FormData（file + category）调用 `importDef` | `processDefinition/index.vue` handlerImportDefinition |
| FR-101-009 | 系统 MUST 在发布流程时弹出 confirm 提示"发布后会将已发布流程定义改为失效" | `processDefinition/index.vue` handlePublish |
| FR-101-010 | 系统 MUST 在激活 / 挂起切换取消或失败时将 el-switch 状态回滚 | `processDefinition/index.vue` handleProcessDefState catch 分支 |
| FR-101-011 | 系统 MUST 通过 `activeName` 路由 query 恢复 Tab 状态，并在设计器返回时保持 | `processDefinition/index.vue` getPageList |
| FR-101-012 | 权限标识：`workflow:definition:add` / `edit` / `remove` / `import` / `export` / `publish` / `copy` / `active` / `query` | `processDefinition/index.vue` v-hasPermi |

### 4.3 流程设计器

| 编号 | 需求描述 | 来源文件 |
|------|---------|---------|
| FR-101-013 | 系统 MUST 通过 iframe 嵌入后端 Warm-Flow-UI 设计器，URL 携带 `Authorization=Bearer {token}` 认证 | `design.vue:27-28` |
| FR-101-014 | 系统 MUST 监听 `postMessage` 的 `method === 'close'` 事件，关闭当前 Tab 并导航回流程定义列表 | `design.vue:19-22, 31-36` |
| FR-101-015 | 系统 MUST 通过 `defineExpose({ open })` 暴露公开方法 | `design.vue:39-41` |

### 4.4 流程实例

| 编号 | 需求描述 | 来源文件 |
|------|---------|---------|
| FR-101-016 | 系统 MUST 通过 el-tabs 切换运行中 / 已完成，对应调用 `pageByRunning` / `pageByFinish` | `processInstance/index.vue:75-77` |
| FR-101-017 | 系统 MUST 支持通过 UserSelect 组件选择申请人（`createByIds`），el-badge 显示选中人数 | `processInstance/index.vue:29-33` |
| FR-101-018 | 系统 MUST 在操作列提供流程追踪 / 审批记录 / 流程图 / 撤销 (运行中) / 更多 (作废 / 删除) | `processInstance/index.vue` 操作列 |
| FR-101-019 | 系统 MUST 通过 iframe 嵌入后端流程图 URL 展示流程追踪图 | `processInstance/index.vue` warmFlowChartUrl |
| FR-101-020 | 系统 MUST 在撤销流程时调用 `cancelProcessApply`，作废流程时调用 `invalid` 并支持输入原因 | `processInstance/index.vue` |
| FR-101-021 | 权限标识：`workflow:instance:list` / `remove` / `cancel` / `invalid` | `processInstance/index.vue` v-hasPermi |

### 4.5 任务管理

| 编号 | 需求描述 | 来源文件 |
|------|---------|---------|
| FR-101-022 | 系统 MUST 将任务管理拆分为 5 个独立路由页面：待办 / 已办 / 抄送 / 我的单据 / 全部待办 | `task/*.vue` 各自独立 |
| FR-101-023 | 系统 MUST 在待办任务中提供办理弹窗，包含下一节点选择 (`getNextNodeList`)、审批动作选择（通过 / 驳回）、驳回节点选择 (`getBackTaskNode`)、审批意见 | `taskWaiting.vue` TaskHandleDialog |
| FR-101-024 | 系统 MUST 通过 `taskOperation(data, operation)` 统一处理委派 / 转办 / 加签 / 减签，`operation` 参数区分操作类型 | `taskWaiting.vue` |
| FR-101-025 | 系统 MUST 在全部待办的待办 Tab 下显示"修改办理人"和"催办"批量操作按钮 | `allTaskWaiting.vue:36-57` |
| FR-101-026 | 系统 MUST 支持通过 `updateAssignee(taskIdList, userId)` 批量修改任务办理人 | `allTaskWaiting.vue` handleUserOpen |
| FR-101-027 | 系统 MUST 支持通过 `urgeTask` 批量催办 | `allTaskWaiting.vue` handleUrgeTaskOpen |
| FR-101-028 | 系统 MUST 通过 `workflowCommon.routerJump` 从任务列表点击业务编码跳转到对应业务表单页面 | `taskWaiting.vue` 等 handleView |
| FR-101-029 | 我的单据页面 MUST 使用 `pageByCurrent` API（而非 `pageByRunning`），仅显示当前用户发起的实例 | `myDocument.vue` |
| FR-101-030 | 权限标识：`workflow:task:list` / `complete` / `delegate` / `transfer` / `addSignature` / `reductionSignature` / `termination` / `urge` / `back` / `reject` / `workflow:myDocument:list` / `workflow:allTask:list` | `task/*.vue` v-hasPermi / checkPermi |

### 4.6 SpEL 表达式

| 编号 | 需求描述 | 来源文件 |
|------|---------|---------|
| FR-101-031 | 系统 MUST 支持按组件名称和方法名搜索 SpEL 表达式 | `spel/index.vue:11-26` |
| FR-101-032 | 系统 MUST 在表单中包含组件名称、方法名、参数、预览值、状态、备注字段 | `spel/index.vue` 表单 |
| FR-101-033 | 权限标识：`workflow:spel:list` / `add` / `edit` / `remove` | `spel/index.vue` v-hasPermi |

### 4.7 请假示例

| 编号 | 需求描述 | 来源文件 |
|------|---------|---------|
| FR-101-034 | 请假列表 MUST 支持按请假天数范围搜索 | `leave/index.vue:11-27` |
| FR-101-035 | 请假表单 MUST 在新增模式下显示流程定义选择器，编辑 / 查看模式下不显示 | `leaveEdit.vue:26-30` v-if |
| FR-101-036 | 请假表单 MUST 在选择请假时间范围后自动计算请假天数 = `(endDate - startDate) / 86400000 + 1` | `leaveEdit.vue` changeLeaveTime |
| FR-101-037 | 请假表单 MUST 集成 `approvalButton` 组件，根据 `pageType` 和 `status` 自动显示相应操作按钮（保存 / 提交 / 审批通过 / 驳回等） | `leaveEdit.vue:6-15` |
| FR-101-038 | 系统 MUST 在提交申请前通过 `submitVerify` 弹窗收集审批人、抄送人、审批意见 | `leaveEdit.vue:57` submitVerify |
| FR-101-039 | 系统 MUST 支持两种发起模式：前端发起 (`startWorkFlow`) 和后端发起 (`submitAndFlowStart`)，通过 approvalButton 的 `mode` prop 控制 | `leaveEdit.vue:14` mode |
| FR-101-040 | 权限标识：`workflow:leave:list` / `add` / `export` / `remove` | `leave/index.vue` v-hasPermi |

---

## 五、关键实体

| 实体 | 说明 | 关键属性 | 对应类型 |
|------|------|---------|---------|
| CategoryVO | 流程分类视图对象 | categoryId, parentId, categoryName, orderNum, children | `api/workflow/category/types.ts` CategoryVO |
| CategoryForm | 流程分类表单 | categoryId?, parentId?, categoryName?, orderNum? | `api/workflow/category/types.ts` CategoryForm |
| FlowDefinitionVo | 流程定义列表 VO | id, flowName, flowCode, formPath, version, isPublish, activityStatus, categoryName | `api/workflow/definition/types.ts` FlowDefinitionVo |
| FlowDefinitionForm | 流程定义表单 | id, flowName, flowCode, category, ext (JSON), formPath, formCustom, modelValue | `api/workflow/definition/types.ts` FlowDefinitionForm |
| FlowInstanceVO | 流程实例 VO | id, flowName/flowCode/version, businessId/businessCode/businessTitle, flowStatus/flowStatusName, flowTaskList (FlowTaskVO[]), createByName | `api/workflow/instance/types.ts` FlowInstanceVO |
| FlowTaskVO | 流程任务 VO | id, instanceId, nodeCode/nodeName, flowName, businessId/businessCode/businessTitle, formCustom/formPath, nodeType, buttonList (ButtonList[]), copyList (FlowCopyVo[]), varList | `api/workflow/task/types.ts` FlowTaskVO |
| TaskOperationBo | 任务操作参数 | userId? (委派/转办), userIds? (加签/减签), taskId (必填), messageType?, message? | `api/workflow/task/types.ts` TaskOperationBo |
| SpelVO | SpEL 表达式 VO | id, componentName, methodName, methodParams, viewSpel, status, remark | `api/workflow/spel/types.ts` SpelVO |
| LeaveVO | 请假业务 VO | id, leaveType, startDate, endDate, leaveDays, remark, status | `api/workflow/leave/types.ts` LeaveVO |
| RouterJumpVo | 路由跳转参数 | businessId, taskId, type, formCustom, formPath | `api/workflow/workflowCommon/types.ts` RouterJumpVo |
| StartProcessBo | 启动流程参数 | businessId, flowCode, variables, bizExt | `api/workflow/workflowCommon/types.ts` StartProcessBo |

---

## 六、业务规则

1. **流程定义唯一性**：流程定义 Key (flowCode) 在系统中必须唯一
2. **版本管理**：同一 flowCode 可以有多个版本，发布时自动生成新版本号，原已发布版本标记为失效
3. **发布状态**：流程定义发布状态：0-未发布 / 1-已发布；激活状态：0-挂起 / 1-激活
4. **挂起限制**：挂起后该流程下的所有任务不允许往后流转
5. **实例关联**：流程实例必须关联业务 ID (businessId)，便于业务系统追踪
6. **任务权限**：用户只能查看和操作分配给自己的任务（待办 / 已办 / 抄送）
7. **办理意见**：任务办理时必须填写办理意见
8. **审批节点选择**：驳回时需选择驳回目标节点（通过 `getBackTaskNode` 获取可选节点列表）
9. **流程取消**：只有流程发起人或管理员可以撤销流程实例
10. **请假天数**：自动计算 = (结束时间 - 开始时间) / 86400000 + 1 天
11. **设计器模式**：经典模式 (CLASSICS) 和仿钉钉模式 (MIMIC)，新增后不可更改
12. **部署文件分类**：部署 JSON 流程文件时必须选择目标分类，顶级节点不可作为分类

---

## 七、非功能需求

| 编号 | 需求描述 |
|------|---------|
| NFR-101-001 | 流程设计器 iframe 嵌入 MUST 通过 Authorization Bearer Token 进行认证 |
| NFR-101-002 | 所有删除、发布、挂起等破坏性操作 MUST 在发送请求前弹出确认对话框 |
| NFR-101-003 | 流程定义激活 / 挂起 el-switch 在请求失败或用户取消时 MUST 回滚状态 |
| NFR-101-004 | 流程追踪图请求 MUST 携带 `t=Math.random()` 缓存破坏参数，防止浏览器缓存旧图 |
| NFR-101-005 | 任务管理各页面 MUST 独立管理 loading 状态，Tab 切换时清空选中状态 |
| NFR-101-006 | 请假表单提交前 MUST 校验请假时间和天数，确保数据一致性 |
| NFR-101-007 | 全部待办的批量操作 MUST 校验至少选中一条记录后才可执行 |

---

## 八、依赖

| 依赖模块 | 编号 | 关联关系 | 说明 |
|---------|------|---------|------|
| Warm-Flow 后端 | - | 多对一 | 所有工作流 API (`/workflow/*`) 由后端 Warm-Flow 引擎提供 |
| Warm-Flow-UI 设计器 | - | iframe 嵌入 | `/warm-flow-ui/index.html` 独立前端应用，由后端托管 |
| 用户管理 | 002-user | 多对一 | UserSelect 组件选择申请人 / 办理人 / 审批人 |
| 系统字典 | 007-dict | 多对一 | `wf_business_status` 字典用于流程状态标签渲染 |
| 组件库 | - | 项目内依赖 | `components/Process/approvalButton.vue` / `approvalRecord.vue` / `submitVerify.vue` / `TaskHandleDialog.vue` |
| 选择器 | - | 项目内依赖 | `components/Selector/userSelect.vue` 用户选择弹窗 |
| TreePanel | - | 项目内依赖 | `components/TreePanel/index.vue` 左侧分类树面板 |
| 路由工具 | - | 项目内依赖 | `plugins/tab.ts` (tab.closePage / closeOpenPage) 多标签页管理 |
| 权限工具 | - | 指令依赖 | `v-hasPermi` 指令、`checkPermi` 函数控制按钮可见性 |

---

## 九、待澄清事项

- [NEEDS CLARIFICATION] 动态表单 (formCustom='Y') 的完整实现方案尚未确定，当前 UI 中选择"是"的 radio 按钮为 disabled 状态
- [NEEDS CLARIFICATION] SpEL 表达式"测试"功能在 API 层定义了 `testSpel` 端点但前端页面未实现测试交互 UI
- [NEEDS CLARIFICATION] 流程变量 (`instanceVariable` / `updateVariable`) 有 API 但无独立管理页面，是否需要在实例详情中展示
- [NEEDS CLARIFICATION] 头像上传是否需要添加审核功能

---

**文档版本：** 1.0
**创建日期：** 2026-08-10
**审核状态：** 待审核
