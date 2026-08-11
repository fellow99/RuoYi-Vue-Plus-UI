# 101-工作流管理 - 实现计划 (plan.md)

**模块编号：** 101
**模块名称：** 工作流管理 (Workflow Management)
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
| Warm-Flow-UI | 独立前端应用，由后端托管在 `/warm-flow-ui/` 路径下 |

### 1.2 关键依赖

| 依赖 | 版本 | 在本模块中的作用 |
|------|------|----------------|
| Vue 3 | 3.5.40 | Composition API + `<script setup>` 语法 |
| TypeScript | ^6.0.3 | 类型定义与编译期检查 |
| Element Plus | 2.14.3 | el-table, el-tree, el-tree-select, el-tabs, el-dialog, el-switch, el-upload, el-badge, el-popover, el-date-picker 等 |
| Vue Router | 5.2.0 | 9 个 workflow 子路由 |
| Axios | 1.18.1 | HTTP 请求（通过 `@/utils/request` 封装） |
| await-to-js | 3.0.0 | `async/await` 错误捕获 `to()` |

### 1.3 v6 相比 v5 关键变更

| 变更项 | v5 | v6 | 影响 |
|--------|-----|-----|------|
| 任务管理页面 | 单页 el-tabs（待办/已办/历史） | 5 个独立路由页面（待办/已办/抄送/我的单据/全部待办） | 页面拆分，每页独立搜索和表格状态 |
| 流程设计器 | bpmn.js（可选） | iframe 嵌入后端 Warm-Flow-UI | 设计器由后端统一维护，前端仅做 iframe 桥接 |
| 流程实例 | 无追踪图 | iframe 嵌入后端流程图（含缓存破坏参数） | 增加 `flowHisTaskList` API 调用 |
| 任务操作 | 委派/转办/回退/驳回 | 委派/转办/加签/减签/终止/催办/修改办理人 | 统一 `taskOperation` API + 新增 `updateAssignee`、`urgeTask`、`terminationTask` |
| 用户选择 | 无 | UserSelect 组件弹窗多选 | 3 个页面集成（待办/实例/全部待办） |
| 请假示例 | 无 approvalButton | 集成 approvalButton / submitVerify / approvalRecord 三个共享组件 | 业务表单与审批操作解耦 |
| 抄送任务 | 无 | 独立页面 `taskCopyList` | 新增 `pageByTaskCopy` API |
| 我的单据 | 无 | 独立页面 `myDocument` | 使用 `pageByCurrent` API |
| 共享工具 | 无 | `workflowCommon.routerJump` | 从任务/实例列表跳转到业务表单 |
| 流程变量管理 | 独立页面 | 无独立视图（仅 API 存在） | 功能裁剪 |
| 租户管理 | 支持 | 移除 | 所有接口不再包含租户字段（类型中保留 `tenantId?` 但无 UI 使用） |
| 样式方案 | Tailwind CSS | UnoCSS (Wind3) | 原子类名变化 |
| 包管理器 | npm | pnpm | 无业务影响 |

---

## 二、宪法合规检查

| 宪法原则 | 状态 | 说明 |
|---------|------|------|
| 简单优于复杂 | ✅ | 每个子模块为独立的 Vue SFC，未过度抽象。任务管理拆分为 5 个独立页面使得每页职责单一 |
| 约定优于配置 | ✅ | 遵循项目目录结构：`views/workflow/{module}/index.vue` + `api/workflow/{module}/{index,types}.ts` |
| TypeScript 优先 | ✅ | 所有 API 函数、组件响应式数据均有明确类型定义 |
| Composition API 优先 | ✅ | 全部组件使用 `<script setup name="Xxx">` 语法，复用 10+ composable hooks |
| 安全优于便利 | ✅ | 设计器 iframe 通过 Bearer Token 认证；操作前二次确认对话框；switch 状态回滚保护 |
| 权限驱动 | ✅ | `v-hasPermi` 指令控制所有操作按钮，15 个权限标识覆盖全部子模块 |
| 组件化设计 | ✅ | 共享 Process 组件（approvalButton/approvalRecord/submitVerify）、TreePanel、UserSelect、TaskHandleDialog |

---

## 三、数据模型

### 3.1 核心 TypeScript 类型

详见各 `api/workflow/{module}/types.ts` 文件。以下为跨模块引用的关键类型：

```typescript
// 任务模块的 FlowTaskVO — 被 instance 模块引用 (FlwInstanceVO.flowTaskList)
export interface FlowTaskVO {
  id: string | number;
  instanceId: string;
  flowName: string;
  businessId: string;
  nodeCode: string;
  nodeName: string;
  flowCode: string;
  flowStatus: string;
  formCustom: string;
  formPath: string;
  nodeType: number;
  nodeRatio: string | number;
  version?: string;
  buttonList?: ButtonList[];     // 动态按钮列表
  copyList?: FlowCopyVo[];       // 抄送人列表
  varList?: Map<string, string>; // 流程变量
  businessCode: string;
  businessTitle: string;
}

// 任务操作参数 — 委派/转办/加签/减签 统一接口
export interface TaskOperationBo {
  userId?: string;           // 委派/转办的目标用户ID
  userIds?: string[];        // 加签/减签的用户ID列表
  taskId: string | number;   // 任务ID（必填）
  messageType?: string[];    // 消息类型
  message?: string;          // 意见/备注
}

// 流程实例 VO — 嵌入任务列表
export interface FlowInstanceVO extends BaseEntity {
  id: string | number;
  flowName: string;
  flowCode: string;
  version: string;
  businessId: string;
  flowStatus: string;
  flowStatusName: string;
  flowTaskList: FlowTaskVO[];  // 跨模块引用
  businessCode: string;
  businessTitle: string;
  createByName: string;
}

// 路由跳转参数 — 从任务/实例列表跳转业务表单
export interface RouterJumpVo {
  businessId: string;
  taskId: string | number;
  type: string;        // 'add' | 'edit' | 'view'
  formCustom: string;  // 'Y' | 'N'
  formPath: string;    // 业务表单路由路径
}

// 启动流程参数
export interface StartProcessBo {
  businessId: string | number;
  flowCode: string;
  variables: any;
  bizExt: any;
}
```

### 3.2 跨模块类型引用

| 类型 | 来源模块 | 使用场景 |
|------|---------|---------|
| `FlowTaskVO` | `api/workflow/task/types.ts` | `FlowInstanceVO.flowTaskList` 审批记录展示 |
| `CategoryTreeVO` | `api/workflow/category/types.ts` | TreePanel 组件 props，流程定义/实例/我的单据页面的左侧分类树 |
| `RouterJumpVo` | `api/workflow/workflowCommon/types.ts` | 所有任务页面点击业务编码跳转 |
| `StartProcessBo` | `api/workflow/workflowCommon/types.ts` | leaveEdit 发起流程 |

### 3.3 前端扩展字段

| 字段 | 类型 | 所在类型 | 说明 |
|------|------|---------|------|
| `buttonList` | ButtonList[] | FlowTaskVO | 流程引擎返回的该任务节点当前可用按钮列表（动态渲染操作按钮） |
| `autoPass` | boolean | FlowDefinitionForm (ext JSON) | 前端新增/编辑定义时的复选框值，序列化到 `form.ext = '{"autoPass":true}'` |
| `selectCategory` | ref | processDefinition/index.vue | 部署文件时用户选择的分类 ID，el-tree-select 绑定值 |

---

## 四、接口契约

### 4.1 流程分类 (category) — 6 个函数

| 函数 | 方法 | 端点 | 类型化 | 权限标识 |
|------|------|------|--------|---------|
| `listCategory(query?)` | GET | `/workflow/category/list` | `AxiosPromise<CategoryVO[]>` | `workflow:category:list` |
| `getCategory(categoryId)` | GET | `/workflow/category/{categoryId}` | `AxiosPromise<CategoryVO>` | `workflow:category:query` |
| `addCategory(data)` | POST | `/workflow/category` | untyped | `workflow:category:add` |
| `updateCategory(data)` | PUT | `/workflow/category` | untyped | `workflow:category:edit` |
| `delCategory(categoryId)` | DELETE | `/workflow/category/{categoryId}` | untyped | `workflow:category:remove` |
| `categoryTree(query?)` | GET | `/workflow/category/categoryTree` | `AxiosPromise<CategoryTreeVO[]>` | - |

### 4.2 流程定义 (definition) — 13 个函数

| 函数 | 方法 | 端点 | 说明 |
|------|------|------|------|
| `listDefinition(query)` | GET | `/workflow/definition/list` | 已发布列表（分页） |
| `unPublishList(query)` | GET | `/workflow/definition/unPublishList` | 未发布列表（分页） |
| `definitionXml(definitionId)` | GET | `/workflow/definition/definitionXml/{id}` | 获取定义 XML |
| `deleteDefinition(id)` | DELETE | `/workflow/definition/{id}` | 支持单/批量 |
| `active(definitionId, activityStatus)` | PUT | `/workflow/definition/active/{id}` | query param: `active` |
| `importDef(formData)` | POST | `/workflow/definition/importDef` | FormData, header `repeatSubmit: false` |
| `publish(id)` | PUT | `/workflow/definition/publish/{id}` | 发布 |
| `unPublish(id)` | PUT | `/workflow/definition/unPublish/{id}` | 取消发布 |
| `xmlString(id)` | GET | `/workflow/definition/xmlString/{id}` | 获取 XML 字符串 |
| `add(data)` | POST | `/workflow/definition` | 新增 |
| `edit(data)` | PUT | `/workflow/definition` | 修改 |
| `getInfo(id)` | GET | `/workflow/definition/{id}` | 查询详情 |
| `copy(id)` | POST | `/workflow/definition/copy/{id}` | 复制 |

### 4.3 流程实例 (instance) — 10 个函数

| 函数 | 方法 | 端点 | 说明 |
|------|------|------|------|
| `pageByRunning(query)` | GET | `/workflow/instance/pageByRunning` | 运行中实例 |
| `pageByFinish(query)` | GET | `/workflow/instance/pageByFinish` | 已完成实例 |
| `flowHisTaskList(businessId)` | GET | `/workflow/instance/flowHisTaskList/{businessId}?t={random}` | 历史流程图（缓存破坏） |
| `pageByCurrent(query)` | GET | `/workflow/instance/pageByCurrent` | 我的单据 |
| `cancelProcessApply(data)` | PUT | `/workflow/instance/cancelProcessApply` | 撤销流程 |
| `instanceVariable(instanceId)` | GET | `/workflow/instance/instanceVariable/{instanceId}` | 流程变量 |
| `deleteByInstanceIds(ids)` | DELETE | `/workflow/instance/deleteByInstanceIds/{ids}` | 删除运行中实例 |
| `deleteHisByInstanceIds(ids)` | DELETE | `/workflow/instance/deleteHisByInstanceIds/{ids}` | 删除历史实例 |
| `invalid(data)` | POST | `/workflow/instance/invalid` | 作废 |
| `updateVariable(data)` | PUT | `/workflow/instance/updateVariable` | 修改流程变量 |

### 4.4 任务管理 (task) — 16 个函数

| 函数 | 方法 | 端点 | 说明 |
|------|------|------|------|
| `pageByTaskWait(query)` | GET | `/workflow/task/pageByTaskWait` | 待办任务 |
| `pageByTaskFinish(query)` | GET | `/workflow/task/pageByTaskFinish` | 已办任务 |
| `pageByTaskCopy(query)` | GET | `/workflow/task/pageByTaskCopy` | 抄送任务 |
| `pageByAllTaskWait(query)` | GET | `/workflow/task/pageByAllTaskWait` | 全部待办 |
| `pageByAllTaskFinish(query)` | GET | `/workflow/task/pageByAllTaskFinish` | 全部已办 |
| `startWorkFlow(data)` | POST | `/workflow/task/startWorkFlow` | 启动流程 |
| `completeTask(data)` | POST | `/workflow/task/completeTask` | 办理 |
| `backProcess(data)` | POST | `/workflow/task/backProcess` | 驳回 |
| `getTask(taskId)` | GET | `/workflow/task/getTask/{taskId}` | 获取当前任务 |
| `updateAssignee(taskIdList, userId)` | PUT | `/workflow/task/updateAssignee/{userId}` | 修改办理人 |
| `terminationTask(data)` | POST | `/workflow/task/terminationTask` | 终止 |
| `getBackTaskNode(taskId, nodeCode)` | GET | `/workflow/task/getBackTaskNode/{taskId}/{nodeCode}` | 可驳回节点 |
| `taskOperation(data, operation)` | POST | `/workflow/task/taskOperation/{operation}` | 委派/转办/加签/减签 |
| `currentTaskAllUser(taskId)` | GET | `/workflow/task/currentTaskAllUser/{taskId}` | 当前办理人 |
| `getNextNodeList(data)` | POST | `/workflow/task/getNextNodeList` | 下一节点 |
| `urgeTask(data)` | POST | `/workflow/task/urgeTask` | 催办 |

### 4.5 其他模块

| 函数 | 方法 | 端点 | 模块 |
|------|------|------|------|
| `listSpel` / `getSpel` / `addSpel` / `updateSpel` / `delSpel` | GET/POST/PUT/DELETE | `/workflow/spel{/list, /{id}}` | spel |
| `listLeave` / `getLeave` / `addLeave` / `updateLeave` / `delLeave` | GET/POST/PUT/DELETE | `/workflow/leave{/list, /{id}}` | leave |
| `submitAndFlowStart(data)` | POST | `/workflow/leave/submitAndFlowStart` | leave (后端发起) |

### 4.6 外部消费接口

| 函数 | 来源 | 用途 |
|------|------|------|
| `getToken()` | `@/utils/auth` | design.vue 获取 iframe Bearer Token |
| `modal.confirm/msgSuccess/msgError` | `@/plugins/modal` | 所有页面的确认对话框和消息提示 |
| `tab.closePage/closeOpenPage/refreshPage` | `@/plugins/tab` | design.vue 关闭设计器标签页；leaveEdit 保存后刷新列表 |
| `handleTree(data, idKey, parentKey)` | `@/utils/ruoyi` | category/index.vue 将扁平列表转为树结构 |
| `parseTime()` | `@/utils/ruoyi` | leave/index.vue 日期格式化 |
| `download(url, params, filename)` | `@/utils/request` | 导出下载 |

---

## 五、实现策略

### 5.1 组件树

```
src/views/workflow/
├── category/
│   └── index.vue                           # 流程分类管理（279 行）
│       ├── el-card (search)                # 分类名称搜索
│       ├── el-card (table)                 # 树形表格
│       │   ├── right-toolbar               # 列设置
│       │   └── el-table (tree-props)       # 分类树表格
│       └── el-dialog (form)                # 新增/编辑弹窗
│           └── el-tree-select              # 上级分类选择
│
├── processDefinition/
│   ├── index.vue                           # 流程定义管理（740 行）
│   │   ├── TreePanel (left)                # 分类树筛选
│   │   ├── el-card (search)                # 流程名称/编码搜索
│   │   ├── el-card (table)                 # 定义表格 + Tab
│   │   │   ├── el-tabs (已发布/未发布)      #
│   │   │   ├── el-table                    # 定义列表
│   │   │   └── pagination                  # 分页
│   │   ├── el-dialog (upload)              # 部署文件弹窗
│   │   │   ├── el-tree-select              # 选择分类
│   │   │   └── el-upload (drag)            # JSON 文件上传
│   │   └── el-dialog (model)               # 新增/编辑定义弹窗
│   │       ├── el-tree-select (category)   # 流程类别
│   │       ├── el-radio-group (mode)       # 设计器模式
│   │       ├── el-checkbox (autoPass)      # 自动审批
│   │       └── el-radio-group (formCustom) # 动态表单
│   └── design.vue                          # 流程设计器 iframe（65 行）
│       └── iframe                          # Warm-Flow-UI 嵌入
│
├── processInstance/
│   └── index.vue                           # 流程实例管理（590 行）
│       ├── TreePanel (left)                # 分类树筛选
│       ├── el-card (search)                # UserSelect + 名称/编码搜索
│       ├── el-card (table)                 # 实例表格 + Tab
│       │   ├── el-tabs (运行中/已完成)      #
│       │   ├── el-table                    # 实例列表
│       │   └── pagination                  # 分页
│       ├── el-dialog (flowTrace)           # 流程追踪图 iframe
│       ├── el-dialog (approvalRecord)      # 审批记录时间线
│       └── el-dialog (flowChart)           # 流程图 placeholder
│
├── task/
│   ├── taskWaiting.vue                     # 待办任务（208 行）
│   │   ├── el-card (search)                # UserSelect + 名称/编码
│   │   ├── el-table                        # 任务列表
│   │   ├── pagination                      # 分页
│   │   └── TaskHandleDialog (办理弹窗)     # 审批/驳回/委派/转办/加签/减签/终止/催办
│   │
│   ├── taskFinish.vue                      # 已办任务（226 行）
│   │   ├── el-card (search)                # UserSelect + 名称/编码
│   │   ├── el-table                        # 任务列表（含结束时间）
│   │   └── pagination                      # 分页
│   │
│   ├── taskCopyList.vue                    # 抄送任务（161 行）
│   │   ├── el-card (search)                # 名称/编码搜索
│   │   ├── el-table                        # 抄送列表
│   │   └── pagination                      # 分页
│   │
│   ├── myDocument.vue                      # 我的单据（290 行）
│   │   ├── TreePanel (left)                # 分类树筛选
│   │   ├── el-card (search)                # 流程编码搜索
│   │   ├── el-card (table)                 # 实例表格 + Tab
│   │   │   ├── el-tabs (运行中/已完成)      #
│   │   │   ├── el-table                    # 实例列表
│   │   │   └── pagination                  # 分页
│   │   ├── el-dialog (flowTrace)           # 流程追踪图
│   │   └── el-dialog (approvalRecord)      # 审批记录
│   │
│   └── allTaskWaiting.vue                  # 全部待办（389 行）
│       ├── el-card (search)                # UserSelect + 名称搜索
│       ├── el-card (table)                 # 任务表格 + Tab
│       │   ├── el-tabs (待办/已办)          #
│       │   ├── el-table                    # 任务列表
│       │   └── pagination                  # 分页
│       ├── el-dialog (updateUser)          # 修改办理人弹窗
│       │   └── UserSelect                  # 新办理人选择
│       └── el-dialog (urgeTask)            # 催办确认
│
├── spel/
│   └── index.vue                           # SpEL 表达式（404 行）
│       ├── el-card (search)                # 组件名称/方法名搜索
│       ├── el-card (table)                 # 表达式表格
│       │   ├── el-table                    # 分页表格
│       │   └── pagination                  # 分页
│       └── el-dialog (form)                # 新增/编辑弹窗
│
└── leave/
    ├── index.vue                           # 请假列表（304 行）
    │   ├── el-card (search)                # 请假天数范围
    │   ├── el-card (table)                 # 请假列表 + 分页
    │   └── el-dialog (view)                # 详情弹窗
    │
    └── leaveEdit.vue                       # 请假申请/编辑/审批表单（301 行）
        ├── approvalButton                  # 审批操作按钮组
        ├── submitVerify                    # 提交前审批人/抄送人选择弹窗
        ├── approvalRecord                  # 审批记录时间线弹窗
        └── el-form                         # 流程定义/请假类型/时间/天数/原因
```

### 5.2 Composable Hooks 使用矩阵

| Hook | 来源 | 使用组件 | 解决的问题 |
|------|------|---------|-----------|
| `useLoading` | `hooks/async/useLoading` | 全部 12 个页面 | 统一管理异步操作 loading 状态，防止重复提交 |
| `useDialogState` | `hooks/dialog/useDialogState` | processDefinition (upload), processInstance (flowTrace/record/chart), myDocument (flowTrace/record), allTaskWaiting (updateUser/urge) | 弹窗 visible/title 状态管理 |
| `useFormDialog` | `hooks/dialog/useFormDialog` | category, processDefinition (model), spel | 表单弹窗状态管理，提供 open/reset/show/close 方法 |
| `useSearchReset` | `hooks/form/useSearchReset` | 全部 12 个页面 | 搜索表单重置 + 自动查询 |
| `useSearchToggle` | `hooks/form/useSearchToggle` | 全部 12 个页面 | 搜索面板折叠/展开 |
| `useTableSelection` | `hooks/table/useTableSelection` | processDefinition, processInstance, taskWaiting, taskFinish, taskCopyList, myDocument, allTaskWaiting, spel, leave | 表格多选状态管理，提供 ids/single/multiple |
| `useTreeCollapsed` | `hooks/tree/useTreeCollapsed` | processDefinition, processInstance, myDocument | 左侧分类树面板折叠/展开 |
| `useTreeTableExpand` | `hooks/tree/useTreeTableExpand` | category | 树形表格展开/折叠全部节点 |
| `useDict` | `utils/dict` | processInstance, myDocument, leave | 字典数据获取 (`wf_business_status`) |

### 5.3 关键算法

**5.3.1 分类树构建（FR-101-003）**

```typescript
// category/index.vue: 244-249 行
// 扁平列表 → 树结构
const getList = async () => {
  await withLoading(async () => {
    const res = await listCategory(queryParams.value);
    const data = handleTree<CategoryVO>(res.data, 'categoryId', 'parentId');
    if (data) categoryList.value = data;
  });
};
```

**5.3.2 请假天数自动计算（FR-101-036）**

```typescript
// leaveEdit.vue
const changeLeaveTime = () => {
  if (leaveTime.value && leaveTime.value.length === 2) {
    const start = new Date(leaveTime.value[0]).getTime();
    const end = new Date(leaveTime.value[1]).getTime();
    form.value.startDate = leaveTime.value[0];
    form.value.endDate = leaveTime.value[1];
    form.value.leaveDays = Math.ceil((end - start) / 86400000) + 1;
  }
};
```

**5.3.3 流程定义 autoPass 序列化（FR-101-007）**

```typescript
// processDefinition/index.vue: handleSubmit
const handleSubmit = async () => {
  defFormRef.value.validate(async (valid: boolean) => {
    if (valid) {
      const ext = { autoPass: autoPass.value };
      form.value.ext = JSON.stringify(ext);
      if (form.value.id) {
        await edit(form.value);
      } else {
        await add(form.value);
        activeName.value = '1'; // 切换到未发布 Tab
      }
      // ...
    }
  });
};
```

**5.3.4 Tab 状态恢复（FR-101-011）**

```typescript
// processDefinition/index.vue: getPageList
const getPageList = async () => {
  if (route.query.activeName) {
    activeName.value = route.query.activeName as string;
    const q = { ...route.query };
    delete q.activeName;
    router.replace({ path: route.path, query: q });
  }
  // ...
};
```

**5.3.5 设计器关闭通信（FR-101-014）**

```typescript
// design.vue: 19-22, 31-36 行
const onDesignerMessage = (event: MessageEvent) => {
  if (event.data?.method === 'close') {
    close();
  }
};

function close() {
  tab.closeOpenPage({
    path: '/workflow/processDefinition',
    query: { activeName: route.query.activeName }
  });
}
```

**5.3.6 路由跳转到业务表单（FR-101-028）**

```typescript
// workflowCommon/index.ts
export default {
  routerJump(routerJumpVo: RouterJumpVo) {
    tab.closePage(router.currentRoute.value);
    router.push({
      path: routerJumpVo.formPath,
      query: {
        id: routerJumpVo.businessId,
        type: routerJumpVo.type,
        taskId: routerJumpVo.taskId
      }
    });
  }
};
```

**5.3.7 任务操作路由（委派/转办/加签/减签）**

```typescript
// taskWaiting.vue
const handleTaskOperation = async (operation: string, data: TaskOperationBo) => {
  await taskOperation(data, operation);
  // operation = 'delegateTask' | 'transferTask' | 'addSignature' | 'reductionSignature'
};
```

### 5.4 权限控制映射

| 页面 | 权限标识 | 控制范围 |
|------|---------|---------|
| category | `workflow:category:add/edit/remove` | 新增/修改/删除按钮 |
| processDefinition | `workflow:definition:add/edit/remove/import/export/publish/copy/active/query` | 工具栏 + 行操作按钮 + el-switch |
| processInstance | `workflow:instance:remove/cancel/invalid` | 删除/撤销/作废按钮 |
| taskWaiting | `workflow:task:complete/delegate/transfer/addSignature/reductionSignature/termination/urge/back/reject` | 办理/委派/转办/加签/减签/终止/催办/驳回按钮 |
| taskFinish | `workflow:task:list` | 查看详情按钮 |
| taskCopyList | `workflow:task:list` | 查看详情按钮 |
| myDocument | `workflow:myDocument:list` | 页面访问 |
| allTaskWaiting | `workflow:allTask:list` | 页面访问 + 修改办理人/催办按钮 |
| spel | `workflow:spel:list/add/edit/remove` | 新增/修改/删除按钮 |
| leave | `workflow:leave:list/add/export/remove` | 新增/导出/删除按钮 |

---

## 六、文件清单

### 6.1 模块内文件

| 文件 | 用途 | 行数 | 实现需求 |
|------|------|------|---------|
| `src/views/workflow/category/index.vue` | 流程分类树形 CRUD | 279 | FR-101-001 ~ 004 |
| `src/views/workflow/processDefinition/index.vue` | 流程定义管理（列表 + Tab + 部署 + 新增/编辑弹窗） | 740 | FR-101-005 ~ 012 |
| `src/views/workflow/processDefinition/design.vue` | Warm-Flow 设计器 iframe 嵌入 | 65 | FR-101-013 ~ 015 |
| `src/views/workflow/processInstance/index.vue` | 流程实例管理（列表 + Tab + 追踪图） | 590 | FR-101-016 ~ 021 |
| `src/views/workflow/task/taskWaiting.vue` | 待办任务（办理/委派/转办/加签/减签/终止/催办） | 208 | FR-101-022 ~ 024, 028 |
| `src/views/workflow/task/taskFinish.vue` | 已办任务列表 | 226 | FR-101-022, 028 |
| `src/views/workflow/task/taskCopyList.vue` | 抄送任务列表 | 161 | FR-101-022 |
| `src/views/workflow/task/myDocument.vue` | 我的单据（实例 + Tab） | 290 | FR-101-029 |
| `src/views/workflow/task/allTaskWaiting.vue` | 全部待办/已办（批量修改办理人/催办） | 389 | FR-101-025 ~ 027 |
| `src/views/workflow/spel/index.vue` | SpEL 表达式 CRUD | 404 | FR-101-031 ~ 033 |
| `src/views/workflow/leave/index.vue` | 请假列表 | 304 | FR-101-034, 040 |
| `src/views/workflow/leave/leaveEdit.vue` | 请假申请/编辑/审批表单 | 301 | FR-101-035 ~ 039 |
| `src/api/workflow/category/index.ts` | 分类 API (6 函数) | 76 | - |
| `src/api/workflow/category/types.ts` | 分类类型 | 67 | - |
| `src/api/workflow/definition/index.ts` | 定义 API (13 函数) | 176 | - |
| `src/api/workflow/definition/types.ts` | 定义类型 | 34 | - |
| `src/api/workflow/instance/index.ts` | 实例 API (10 函数) | 126 | - |
| `src/api/workflow/instance/types.ts` | 实例类型 (引用 FlowTaskVO) | 28 | - |
| `src/api/workflow/task/index.ts` | 任务 API (16 函数) | 207 | - |
| `src/api/workflow/task/types.ts` | 任务类型 | 60 | - |
| `src/api/workflow/spel/index.ts` | SpEL API (5 函数) | 64 | - |
| `src/api/workflow/spel/types.ts` | SpEL 类型 | 105 | - |
| `src/api/workflow/leave/index.ts` | 请假 API (6 函数) | 76 | - |
| `src/api/workflow/leave/types.ts` | 请假类型 | 26 | - |
| `src/api/workflow/workflowCommon/index.ts` | 路由跳转工具 (非 HTTP) | 17 | - |
| `src/api/workflow/workflowCommon/types.ts` | 通用类型 (RouterJumpVo, StartProcessBo) | 14 | - |

### 6.2 模块内页面总计

- **12 个 Vue SFC 页面**，合计约 3,957 行
- **14 个 TypeScript API/类型文件**，合计约 976 行
- **总计约 4,933 行代码**

### 6.3 共享组件/工具（跨模块使用）

| 文件 | 用途 |
|------|------|
| `src/components/TreePanel/index.vue` | 左侧分类树面板（标题、搜索、折叠、@node-click 事件） |
| `src/components/Process/approvalButton.vue` | 业务表单审批操作按钮组（提交/审批通过/驳回等） |
| `src/components/Process/approvalRecord.vue` | 审批记录时间线弹窗 |
| `src/components/Process/submitVerify.vue` | 提交前审批人/抄送人/意见选择弹窗 |
| `src/components/Process/TaskHandleDialog.vue` | 待办任务办理弹窗（下一节点选择 + 审批意见） |
| `src/components/Process/UserNameDisplay.vue` | 办理人姓名展示组件 |
| `src/components/Selector/userSelect.vue` | 用户多选弹窗组件 |
| `src/components/RightToolbar/index.vue` | 表格列显隐控制 |
| `src/components/Pagination/index.vue` | 分页组件 |
| `src/components/DictTag/index.vue` | 字典标签渲染 |
| `src/hooks/async/useLoading.ts` | 异步 loading 状态管理 |
| `src/hooks/dialog/useDialogState.ts` | 弹窗状态管理 |
| `src/hooks/dialog/useFormDialog.ts` | 表单弹窗状态管理 |
| `src/hooks/form/useSearchReset.ts` | 搜索重置逻辑 |
| `src/hooks/form/useSearchToggle.ts` | 搜索折叠切换 |
| `src/hooks/table/useTableSelection.ts` | 表格多选管理 |
| `src/hooks/tree/useTreeCollapsed.ts` | 树面板折叠管理 |
| `src/hooks/tree/useTreeTableExpand.ts` | 树形表格展开/折叠管理 |
| `src/utils/ruoyi.ts` | `handleTree()`, `parseTime()` |
| `src/utils/permission.ts` | `checkPermi()` / `v-hasPermi` |
| `src/plugins/modal.ts` | `modal.confirm/msgSuccess/msgError` |
| `src/plugins/tab.ts` | `tab.closePage/closeOpenPage/refreshPage` |

### 6.4 路由配置

| 路由路径 | 组件 | 说明 |
|---------|------|------|
| `/workflow/category` | `views/workflow/category/index.vue` | 流程分类 |
| `/workflow/processDefinition` | `views/workflow/processDefinition/index.vue` | 流程定义 |
| `/workflow/design/index` | `views/workflow/processDefinition/design.vue` | 流程设计器 |
| `/workflow/processInstance` | `views/workflow/processInstance/index.vue` | 流程实例 |
| `/workflow/task/taskWaiting` | `views/workflow/task/taskWaiting.vue` | 待办任务 |
| `/workflow/task/taskFinish` | `views/workflow/task/taskFinish.vue` | 已办任务 |
| `/workflow/task/taskCopyList` | `views/workflow/task/taskCopyList.vue` | 抄送任务 |
| `/workflow/task/myDocument` | `views/workflow/task/myDocument.vue` | 我的单据 |
| `/workflow/task/allTaskWaiting` | `views/workflow/task/allTaskWaiting.vue` | 全部待办 |
| `/workflow/spel` | `views/workflow/spel/index.vue` | SpEL 表达式 |
| `/workflow/leave` | `views/workflow/leave/index.vue` | 请假列表 |
| `/workflow/leaveEdit/index` | `views/workflow/leave/leaveEdit.vue` | 请假表单 |

---

## 七、样式策略

- 所有页面使用 `@use '@/assets/styles/components/page-shell'` mixin 中的 `tree-table-crud-page`（有树面板的页面）或 standard page layout
- 流程定义操作列按钮组使用 `.process-action-group` flex-wrap 布局，`gap: 8px`，圆角按钮 (border-radius: 10px)，浅蓝背景 (`rgba(53, 109, 255, 0.08)`)
- 设计器 iframe 使用 `calc(100vh - 123px)` 高度，溢出隐藏
- 请假表单 `el-card` 使用 `height: 78vh; overflow-y: auto` 确保表单可滚动
- UnoCSS 原子类：`p-2` (padding), `app-container` (容器), `search-wrap` / `search-panel` (搜索区域), `table-panel` (表格区域), `content-grid` / `content-main` (树-表格布局), `tree-content-col` (树内容列)
- 深色模式通过 `html.dark` 选择器覆盖（由项目全局样式统一处理）

---

**文档版本：** 1.0
**创建日期：** 2026-08-10
**审核状态：** 待审核
