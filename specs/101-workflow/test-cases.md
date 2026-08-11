# 101-工作流管理 - 测试用例 (test-cases.md)

**模块编号：** 101
**模块名称：** 工作流管理 (Workflow Management)
**版本：** 6.0.0 (plus-ui)
**最后更新：** 2026-08-10
**对应规格：** [spec.md](./spec.md)
**对应方案：** [plan.md](./plan.md)

---

## 测试环境说明

| 项目 | 说明 |
|------|------|
| 测试类型 | UI 功能测试（手动 / 自动化） |
| 前置条件 | 用户已登录且拥有对应权限标识（若无特别说明，默认拥有全部工作流管理权限） |
| 浏览器 | Chrome >= 87, Edge >= 88 |
| 分辨率 | 1920x1080（桌面端标准） |
| 后端依赖 | Warm-Flow 引擎已部署，测试数据库已初始化基础分类和流程定义数据 |

---

## 一、流程分类管理

### TC-101-001：页面初始化加载分类树

- **对应需求：** FR-101-001
- **Given** 管理员已登录，导航到 `/workflow/category` 页面
- **When** 页面完成挂载 (`onMounted`)
- **Then** `listCategory` API 被调用
- **And** 返回的扁平数据通过 `handleTree('categoryId', 'parentId')` 转为树结构
- **And** el-table 以树形模式展示，默认展开所有节点
- **And** 表格列包含：分类名称 (width 260) | 显示顺序 | 创建时间 | 操作

### TC-101-002：按分类名称搜索

- **对应需求：** FR-101-001
- **Given** 分类树表格已加载
- **When** 在"分类名称"输入框输入关键词，点击"搜索"或按 Enter
- **Then** 调用 `listCategory({ categoryName: keyword })`
- **And** 表格数据根据后端返回的搜索结果刷新

### TC-101-003：搜索重置

- **对应需求：** FR-101-001
- **Given** 搜索表单已填写分类名称
- **When** 点击"重置"按钮
- **Then** `queryParams.categoryName` 重置为 undefined
- **And** 自动触发 `handleQuery()` 重新加载全部数据

### TC-101-004：展开 / 折叠全部节点

- **对应需求：** FR-101-001
- **Given** 分类树表格已加载，多个节点处于折叠状态
- **When** 点击工具栏"展开/折叠"按钮 (`handleToggleExpandAll`)
- **Then** `isExpandAll` 状态切换
- **And** 所有子节点展开（再次点击则全部折叠）

### TC-101-005：新增根分类

- **对应需求：** FR-101-002, FR-101-004
- **Given** 管理员拥有 `workflow:category:add` 权限
- **When** 点击工具栏"新增"按钮
- **Then** 弹窗标题为"添加流程分类"
- **And** el-tree-select "上级分类" 可选项加载（`getTreeselect()`）
- **And** 默认 `parentId = undefined`（根分类）
- **When** 填写分类名称 "财务流程"，排序设为 1，点击"确定"
- **Then** 调用 `addCategory({ categoryName: '财务流程', parentId: undefined, orderNum: 1 })`
- **And** 成功后弹窗关闭，表格刷新，新分类出现在根级

### TC-101-006：新增子分类

- **对应需求：** FR-101-002
- **Given** 分类树中已有"人事流程"分类（categoryId=1）
- **When** 点击"人事流程"行操作列的"新增" (Plus) 图标按钮
- **Then** 弹窗打开，`form.parentId = 1`（自动设为点击行的 categoryId）
- **When** 填写分类名称 "招聘流程"，点击"确定"
- **Then** 调用 `addCategory({ ..., parentId: 1 })`
- **And** 新分类出现在"人事流程"的子节点下

### TC-101-007：修改分类

- **对应需求：** FR-101-002
- **Given** 管理员拥有 `workflow:category:edit` 权限
- **When** 点击某分类行操作列的"修改" (Edit) 按钮
- **Then** 弹窗标题为"修改流程分类"
- **And** 调用 `getCategory(categoryId)` 获取当前分类详情
- **And** 表单回显分类名称、排序、上级分类
- **When** 修改分类名称为新值，点击"确定"
- **Then** 调用 `updateCategory(form)`（`form.categoryId` 存在时）
- **And** 成功后弹窗关闭，表格刷新

### TC-101-008：删除分类（确认）

- **对应需求：** FR-101-002
- **Given** 管理员拥有 `workflow:category:remove` 权限
- **When** 点击某分类行操作列的"删除" (Delete) 按钮
- **Then** 弹出确认对话框："是否确认删除\"{categoryName}\"的分类？"
- **When** 点击"确认"
- **Then** 调用 `delCategory(categoryId)`
- **And** 成功后显示"删除成功"，表格刷新

### TC-101-009：删除分类（取消）

- **对应需求：** FR-101-002
- **Given** 删除确认对话框已弹出
- **When** 点击"取消"或按 Esc 关闭对话框
- **Then** 不发送删除请求，列表不变

### TC-101-010：新增分类表单校验

- **对应需求：** FR-101-002
- **Given** 新增分类弹窗已打开
- **When** 不填写分类名称，直接点击"确定"
- **Then** 显示"请输入分类名称"错误提示
- **And** 显示"请选择上级分类"错误提示

---

## 二、流程定义管理

### TC-101-011：页面初始化加载分类树和定义列表

- **对应需求：** FR-101-005, FR-101-006
- **Given** 管理员导航到 `/workflow/processDefinition`
- **When** 页面挂载
- **Then** `categoryTree()` 被调用，左侧 TreePanel 展示分类树
- **And** `listDefinition(queryParams)` 被调用，右侧表格显示已发布流程定义
- **And** 默认选中"已发布" Tab (activeName='0')

### TC-101-012：分类树节点点击筛选

- **对应需求：** FR-101-005
- **Given** 左侧分类树已加载
- **When** 点击某个分类节点
- **Then** `queryParams.category = data.id`
- **And** 分类 ID 为 '0' 时清空筛选
- **And** 调用 `handleQuery()`，表格刷新为仅显示该分类下的定义

### TC-101-013：已发布 / 未发布 Tab 切换

- **对应需求：** FR-101-006
- **Given** 默认"已发布" Tab 已激活
- **When** 点击"未发布" Tab
- **Then** `activeName = '1'`
- **And** 调用 `unPublishList(queryParams)` 加载未发布定义
- **When** 切回"已发布" Tab
- **Then** 调用 `listDefinition(queryParams)` 加载已发布定义

### TC-101-014：搜索流程定义

- **对应需求：** FR-101-006
- **Given** 流程定义列表已加载
- **When** 在"流程定义名称"输入框输入关键词，点击"搜索"
- **Then** `queryParams.pageNum = 1`，调用 `handleQuery()`
- **And** 表格显示匹配结果

### TC-101-015：新增流程定义

- **对应需求：** FR-101-007, FR-101-012
- **Given** 管理员拥有 `workflow:definition:add` 权限
- **When** 点击"添加"按钮
- **Then** 弹窗标题为"新增流程"
- **And** 表单默认值：`modelValue='CLASSICS'`, `formCustom='N'`, autoPass 未勾选
- **And** 如果当前左侧分类树已选中分类，`form.category` 自动填充
- **When** 填写流程编码 "leave_flow_v2"、流程名称 "请假流程 v2"、选择流程类别、表单路径 "/workflow/leaveEdit/index"，点击"保存"
- **Then** `form.ext = JSON.stringify({ autoPass: false })`
- **And** 调用 `add(form)`，成功后切换到"未发布" Tab (`activeName='1'`)

### TC-101-016：新增定义时设计器模式不可更改（编辑）

- **对应需求：** FR-101-007
- **Given** 编辑一个已有的流程定义
- **When** 弹窗打开
- **Then** el-radio-group "设计器模式" 的 `:disabled="!!form.id"` 为 true，不可点击

### TC-101-017：部署流程文件

- **对应需求：** FR-101-008
- **Given** 管理员拥有 `workflow:definition:import` 权限
- **When** 点击"部署流程文件"按钮
- **Then** 打开标题为"部署流程文件"的 el-dialog
- **And** 弹窗内包含分类选择 (el-tree-select) 和拖拽上传区域 (el-upload drag)
- **When** 不选择分类直接上传
- **Then** `handlerBeforeUpload` 返回 false，显示"请选择左侧要上传的分类！"
- **When** 选择"顶级节点"作为分类上传
- **Then** 显示"顶级节点不可作为分类！"
- **When** 选择正确分类，拖入一个 JSON 流程文件
- **Then** `handlerImportDefinition` 构建 FormData (`file` + `category`)，调用 `importDef(formData)`
- **And** header 包含 `repeatSubmit: false`
- **And** 上传成功后弹窗关闭，显示"部署成功"，切换到"未发布" Tab

### TC-101-018：发布流程定义

- **对应需求：** FR-101-009, FR-101-012
- **Given** 未发布 Tab 中有一条流程定义（flowCode='leave_flow', version=1）
- **When** 点击该行操作列的"发布流程"按钮
- **Then** 弹出确认对话框："是否确认发布流程定义编码为【leave_flow】版本为【1】的数据项？，发布后会将已发布流程定义改为失效！"
- **When** 点击确认
- **Then** 调用 `publish(row.id)`
- **And** 成功后切换到"已发布" Tab (`activeName='0'`)，表格刷新

### TC-101-019：激活 / 挂起切换

- **对应需求：** FR-101-010
- **Given** 某流程定义当前 activityStatus = 1（激活）
- **When** 点击该行的 el-switch 切换到 0（挂起）
- **Then** 弹出确认对话框："暂停后，此流程下的所有任务都不允许往后流转，您确定挂起【{flowName}】吗？"
- **When** 点击确认
- **Then** 调用 `active(row.id, false)`，成功后显示"操作成功"

### TC-101-020：激活 / 挂起切换失败回滚

- **对应需求：** FR-101-010
- **Given** 某流程定义 el-switch 当前为激活
- **When** 点击 switch 切换到挂起，确认对话框中点击"取消"
- **Then** 不发送请求，switch 状态回滚为 1 (row.activityStatus = 1)
- **When** 发送请求后服务器返回错误
- **Then** catch 分支执行 `row.activityStatus = 1`（状态回滚）

### TC-101-021：复制流程定义

- **对应需求：** FR-101-012
- **Given** 某流程定义（flowCode='leave_flow', version=1）
- **When** 点击操作列的"复制流程"按钮
- **Then** 弹出 ElMessageBox.confirm："是否确认复制【leave_flow】版本为【1】的流程定义！"
- **When** 点击确认
- **Then** 调用 `copy(row.id)`，成功后显示"操作成功"，切换到"未发布" Tab

### TC-101-022：导出流程定义

- **对应需求：** FR-101-012
- **Given** 管理员拥有 `workflow:definition:export` 权限，表格中选中一行
- **When** 点击"导出"按钮
- **Then** 调用 `requestDownload('/workflow/definition/exportDef/{id}', {}, '{flowCode}.json')`
- **And** 触发浏览器下载 JSON 文件

### TC-101-023：删除流程定义

- **对应需求：** FR-101-012
- **Given** 表格中选中或多个流程定义
- **When** 点击"删除"按钮
- **Then** 弹出确认对话框，显示将要删除的 flowCode 列表
- **When** 点击确认
- **Then** 调用 `deleteDefinition(ids)`，成功后显示"删除成功"

### TC-101-024：流程设计按钮条件显示

- **对应需求：** FR-101-013 ~ 015
- **Given** 某流程定义 isPublish = 0（未发布）
- **Then** 操作列显示"流程设计"按钮（Pointer 图标）
- **Given** isPublish = 1（已发布）
- **Then** 操作列显示"查看流程"按钮（View 图标）
- **When** 点击"流程设计"
- **Then** 路由跳转到 `/workflow/design/index?definitionId={id}&disabled=false&activeName={当前Tab}`
- **When** 点击"查看流程"
- **Then** 路由跳转到 `/workflow/design/index?definitionId={id}&disabled=true&activeName={当前Tab}`

### TC-101-025：设计器 iframe 加载

- **对应需求：** FR-101-013
- **Given** 从流程定义列表跳转到设计器页面
- **When** 页面 `onMounted`
- **Then** iframe src 格式为 `{baseUrl}/warm-flow-ui/index.html?id={definitionId}&onlyDesignShow=true&Authorization=Bearer {token}&clientid={clientId}`
- **And** `window.addEventListener('message', onDesignerMessage)` 已注册

### TC-101-026：设计器关闭返回

- **对应需求：** FR-101-014
- **Given** 设计器 iframe 已加载
- **When** 设计器内部触发关闭（postMessage `{ method: 'close' }`）
- **Then** `onDesignerMessage` 被调用
- **And** `tab.closeOpenPage({ path: '/workflow/processDefinition', query: { activeName } })` 执行
- **And** 导航回流程定义列表，恢复之前的 Tab 状态

---

## 三、流程实例管理

### TC-101-027：实例页面初始化

- **对应需求：** FR-101-016
- **Given** 管理员导航到 `/workflow/processInstance`
- **When** 页面挂载
- **Then** 左侧分类树加载 (`categoryTree`)
- **And** 默认"运行中" Tab 激活，调用 `pageByRunning(queryParams)`
- **And** 表格显示运行中实例列表

### TC-101-028：运行中 / 已完成 Tab 切换

- **对应需求：** FR-101-016
- **Given** 默认"运行中" Tab 激活
- **When** 点击"已完成" Tab
- **Then** `tab = 'finish'`，调用 `pageByFinish(queryParams)`
- **And** 表格增加"结束时间"列，隐藏"状态"列 (isSuspended)
- **When** 切回"运行中" Tab
- **Then** 调用 `pageByRunning(queryParams)`，恢复运行中表格列

### TC-101-029：用户选择器筛选申请人

- **对应需求：** FR-101-017
- **Given** 实例搜索栏中"选择申请人"按钮可见
- **When** 点击"选择申请人"
- **Then** UserSelect 弹窗打开
- **When** 选择 2 个申请人，点击确认
- **Then** el-badge 显示数字 "2"
- **And** `queryParams.createByIds = [user1, user2]`
- **When** 点击"搜索"
- **Then** 表格仅显示这些申请人发起的实例

### TC-101-030：流程追踪图查看

- **对应需求：** FR-101-018, FR-101-019
- **Given** 运行中实例列表，某行数据有 businessId
- **When** 点击操作列"流程追踪"按钮
- **Then** 打开 flowTrace 弹窗
- **And** 调用 `flowHisTaskList(businessId)`（URL 携带 `?t={random}` 缓存破坏）
- **And** iframe 加载后端返回的 `warmFlowChartUrl`

### TC-101-031：审批记录查看

- **对应需求：** FR-101-018
- **Given** 某实例行数据含 `flowTaskList` 数据
- **When** 点击"审批记录"按钮
- **Then** 打开审批记录弹窗，展示任务时间线

### TC-101-032：撤销流程实例

- **对应需求：** FR-101-020, FR-101-021
- **Given** 运行中实例列表，某行数据
- **When** 点击"撤销"按钮
- **Then** 弹出确认对话框
- **When** 点击确认
- **Then** 调用 `cancelProcessApply(data)`，成功后实例从列表移除

### TC-101-033：作废流程实例

- **对应需求：** FR-101-020
- **Given** 运行中实例列表，某行数据
- **When** 点击操作列更多下拉"作废"
- **Then** 弹出 ElMessageBox.prompt："请输入作废原因"
- **When** 输入原因，点击确认
- **Then** 调用 `invalid({ instanceId, reason })`，成功后显示操作提示

### TC-101-034：删除流程实例

- **对应需求：** FR-101-021
- **Given** 运行中 Tab，选中 2 个实例
- **When** 点击"删除"按钮，确认对话框确认
- **Then** 调用 `deleteByInstanceIds(ids)`
- **Given** 已完成 Tab，选中 1 个实例
- **When** 点击删除，确认
- **Then** 调用 `deleteHisByInstanceIds(ids)`

---

## 四、待办任务 (taskWaiting)

### TC-101-035：待办任务列表加载

- **对应需求：** FR-101-022
- **Given** 当前用户有待办任务，导航到 `/workflow/task/taskWaiting`
- **When** 页面加载
- **Then** 调用 `pageByTaskWait(queryParams)`
- **And** 表格显示：业务编码 | 业务标题 | 流程定义名称 | 流程定义编码 | 流程分类 | 任务名称 | 申请人 | 办理人 (UserNameDisplay) | 流程状态 | 启动时间 | 操作

### TC-101-036：点击业务编码跳转

- **对应需求：** FR-101-028
- **Given** 待办任务表格中某行有 `formPath`、`businessId`、`taskId`
- **When** 点击"业务编码"列链接
- **Then** 调用 `workflowCommon.routerJump({ formPath, businessId, type: 'edit', taskId })`
- **And** 当前 Tab 关闭 (`tab.closePage`)
- **And** 路由跳转到 `formPath` 带 query `{ id: businessId, type: 'edit', taskId: taskId }`

### TC-101-037：打开办理弹窗

- **对应需求：** FR-101-023
- **Given** 待办任务列表某行
- **When** 点击操作列"办理"按钮
- **Then** 打开 TaskHandleDialog
- **And** 调用 `getNextNodeList(data)` 获取下一节点列表
- **And** 弹窗显示：审批动作选择（通过 / 驳回）、审批意见 textarea、下一节点列表

### TC-101-038：审批通过

- **对应需求：** FR-101-023
- **Given** 办理弹窗已打开，选择审批动作为"通过"
- **When** 选择下一节点（多节点可选时），填写审批意见"同意"，点击提交
- **Then** 调用 `completeTask({ taskId, comment: '同意', variables: { ... } })`
- **And** 成功后弹窗关闭，任务列表刷新

### TC-101-039：审批驳回

- **对应需求：** FR-101-023
- **Given** 办理弹窗已打开，选择审批动作为"驳回"
- **When** 调用 `getBackTaskNode(taskId, nodeCode)` 加载可选驳回节点列表
- **And** 选择驳回目标节点，填写审批意见"材料不完整"，点击提交
- **Then** 调用 `backProcess({ taskId, targetNodeId, comment: '材料不完整' })`
- **And** 成功后任务列表刷新

### TC-101-040：委派任务

- **对应需求：** FR-101-024
- **Given** 待办任务列表某行，管理员拥有 `workflow:task:delegate` 权限
- **When** 点击操作列"委派"按钮
- **Then** 打开委派弹窗（UserSelect 选择目标用户）
- **When** 选择用户 "李四"，点击确认
- **Then** 调用 `taskOperation({ taskId, userId: 'lisiuserid', message: '委派给李四处理' }, 'delegateTask')`
- **And** 成功后任务从当前用户待办列表中移除

### TC-101-041：转办任务

- **对应需求：** FR-101-024
- **Given** 待办任务列表某行
- **When** 点击操作列"转办"
- **Then** 同委派流程，调用 `taskOperation(data, 'transferTask')`

### TC-101-042：加签

- **对应需求：** FR-101-024
- **Given** 待办任务列表某行
- **When** 点击操作列"加签"
- **Then** 打开加签弹窗（UserSelect 多选用户）
- **When** 选择 2 个用户，点击确认
- **Then** 调用 `taskOperation({ taskId, userIds: ['u1', 'u2'], message: '请协助审批' }, 'addSignature')`

### TC-101-043：减签

- **对应需求：** FR-101-024
- **Given** 待办任务列表某行（已有多人加签）
- **When** 点击操作列"减签"
- **Then** 打开减签弹窗，选择要移除的用户
- **When** 选择用户后确认
- **Then** 调用 `taskOperation(data, 'reductionSignature')`

### TC-101-044：终止任务

- **对应需求：** FR-101-023
- **Given** 待办任务列表某行
- **When** 点击操作列"终止"
- **Then** 弹出确认对话框
- **When** 点击确认
- **Then** 调用 `terminationTask({ taskId })`，任务从列表移除

### TC-101-045：催办任务

- **对应需求：** FR-101-023
- **Given** 待办任务列表某行
- **When** 点击操作列"催办"
- **Then** 调用 `getTask(taskId)` 获取任务信息
- **And** 调用 `urgeTask({ taskId })`
- **And** 显示"催办成功"提示

---

## 五、已办任务 (taskFinish)

### TC-101-046：已办任务列表加载

- **对应需求：** FR-101-022
- **Given** 当前用户有已办任务，导航到 `/workflow/task/taskFinish`
- **When** 页面加载
- **Then** 调用 `pageByTaskFinish(queryParams)`
- **And** 表格显示"结束时间"列

### TC-101-047：已办任务查看详情

- **对应需求：** FR-101-022
- **Given** 已办任务表格某行
- **When** 点击操作列"查看详情"或业务编码链接
- **Then** 调用 `workflowCommon.routerJump` 跳转到业务表单 (type='view')

### TC-101-048：审批记录弹窗

- **对应需求：** FR-101-022
- **Given** 已办任务表格某行有审批记录
- **When** 点击"审批记录"按钮
- **Then** 打开审批记录弹窗，展示任务流转时间线

---

## 六、抄送任务 (taskCopyList)

### TC-101-049：抄送任务列表加载

- **对应需求：** FR-101-022
- **Given** 当前用户有抄送任务
- **When** 导航到 `/workflow/task/taskCopyList`
- **Then** 调用 `pageByTaskCopy(queryParams)`
- **And** 表格显示：业务编码 | 业务标题 | 流程定义名称 | 流程定义编码 | 流程分类 | 版本号 | 任务名称 | 流程状态 (dict-tag) | 操作 (查看)

### TC-101-050：抄送任务无操作按钮

- **对应需求：** FR-101-022
- **Given** 抄送任务表格已加载
- **Then** 操作列仅显示"查看"按钮（无办理/委派/转办等操作）

---

## 七、我的单据 (myDocument)

### TC-101-051：我的单据初始化

- **对应需求：** FR-101-029
- **Given** 当前用户导航到 `/workflow/task/myDocument`
- **When** 页面挂载
- **Then** 左侧分类树加载，右侧默认"运行中" Tab
- **And** 调用 `pageByCurrent(queryParams)`（仅当前用户发起的实例）
- **And** 不调用 `pageByRunning`（与 processInstance 页面不同）

### TC-101-052：我的单据操作

- **对应需求：** FR-101-029
- **Given** 运行中 Tab 某行
- **Then** 操作列含：流程追踪 / 审批记录 / 撤销
- **When** 点击"撤销"
- **Then** 调用 `cancelProcessApply`
- **Given** 已完成 Tab
- **Then** 操作列含：流程追踪 / 删除 (历史)
- **When** 点击"删除"
- **Then** 调用 `deleteHisByInstanceIds(ids)`

---

## 八、全部待办 (allTaskWaiting)

### TC-101-053：全部待办初始化

- **对应需求：** FR-101-025
- **Given** 超级管理员导航到 `/workflow/task/allTaskWaiting`
- **When** 页面挂载
- **Then** 默认"待办任务" Tab (`tab='waiting'`)，调用 `pageByAllTaskWait(queryParams)`
- **And** 工具栏显示"修改办理人"和"催办"按钮（`v-if="tab === 'waiting'"`）

### TC-101-054：全部已办 Tab 切换

- **对应需求：** FR-101-025
- **When** 点击"已办任务" Tab
- **Then** `tab = 'finish'`，调用 `pageByAllTaskFinish(queryParams)`
- **And** 工具栏"修改办理人"和"催办"按钮隐藏

### TC-101-055：批量修改办理人

- **对应需求：** FR-101-026
- **Given** 待办任务 Tab，勾选 2 条任务
- **When** 点击"修改办理人"按钮
- **Then** 打开修改办理人弹窗（UserSelect 选择新办理人）
- **When** 选择一个新用户 "王五"，点击确认
- **Then** 调用 `updateAssignee([taskId1, taskId2], 'wangwuid')`
- **And** 成功后任务列表刷新，办理人列更新为"王五"

### TC-101-056：批量催办

- **对应需求：** FR-101-027
- **Given** 待办任务 Tab，勾选多条任务
- **When** 点击"催办"按钮
- **Then** 弹出确认对话框
- **When** 确认
- **Then** 对每条选中任务调用 `urgeTask({ taskId })`
- **And** 显示"催办成功"

### TC-101-057：未选中时按钮禁用

- **对应需求：** FR-101-025
- **Given** 全部待办表格未选中任何行（`multiple` 为 false）
- **Then** "修改办理人"按钮和"催办"按钮处于 disabled 状态

---

## 九、SpEL 表达式管理

### TC-101-058：SpEL 表达式列表加载

- **对应需求：** FR-101-031
- **Given** 管理员导航到 `/workflow/spel`
- **When** 页面挂载
- **Then** 调用 `listSpel(queryParams)` 分页加载
- **And** 表格列：选择框 | 序号 | 组件名称 | 方法名 | 参数 | 预览 SpEL 值 | 状态 | 操作

### TC-101-059：按组件名称和方法名搜索

- **对应需求：** FR-101-031
- **Given** SpEL 列表已加载
- **When** 在"组件名称"输入框输入 "workflowService"，点击搜索
- **Then** `queryParams.componentName = 'workflowService'`
- **And** 调用 `listSpel({ componentName: 'workflowService', ... })`

### TC-101-060：新增 SpEL 表达式

- **对应需求：** FR-101-032, FR-101-033
- **Given** 管理员拥有 `workflow:spel:add` 权限
- **When** 点击"新增"按钮
- **Then** 打开新增弹窗，包含：组件名称、方法名、参数 (methodParams)、预览 SpEL 值 (viewSpel)、状态 (0正常/1停用 el-switch 或 select)、备注
- **When** 填写所有字段，点击"确定"
- **Then** 调用 `addSpel(form)`，成功后列表刷新

### TC-101-061：删除 SpEL 表达式

- **对应需求：** FR-101-033
- **Given** 表格中勾选 2 条表达式
- **When** 点击"删除"按钮，确认
- **Then** 调用 `delSpel([id1, id2])`，成功后列表刷新

---

## 十、请假流程示例

### TC-101-062：请假列表加载

- **对应需求：** FR-101-034
- **Given** 导航到 `/workflow/leave`
- **When** 页面挂载
- **Then** 调用 `listLeave(queryParams)` 加载请假列表
- **And** 表格列：请假类型 (el-tag, 通过 `options` 数组映射 label) | 开始时间 (parseTime) | 结束时间 | 请假天数 | 状态 (dict-tag: `wf_business_status`) | 创建时间 | 操作

### TC-101-063：按请假天数范围搜索

- **对应需求：** FR-101-034
- **Given** 请假列表已加载
- **When** 在"请假天数"输入框输入 start=1, end=5，点击搜索
- **Then** `queryParams.startLeaveDays = 1`, `queryParams.endLeaveDays = 5`
- **And** 表格仅显示天数在 1-5 范围内的请假记录

### TC-101-064：新增请假 — 打开表单

- **对应需求：** FR-101-035, FR-101-040
- **Given** 管理员拥有 `workflow:leave:add` 权限
- **When** 在请假列表点击"新增"按钮
- **Then** 路由跳转到 `/workflow/leaveEdit/index?type=add`
- **And** 表单显示"流程定义"选择器 (el-select, `v-if="routeParams.type === 'add'"`)
- **And** `approvalButton` 组件，mode=false (前端发起模式)

### TC-101-065：新增请假 — 选择请假时间自动计算天数

- **对应需求：** FR-101-036
- **Given** 请假表单已打开 type=add
- **When** 在 el-date-picker 选择 2026-08-10 到 2026-08-12
- **Then** `changeLeaveTime()` 触发
- **And** `form.leaveDays = 3` (计算: `(2026-08-12 - 2026-08-10) / 86400000 + 1 = 3`)
- **And** `form.startDate = '2026-08-10 00:00:00'`, `form.endDate = '2026-08-12 23:59:59'`

### TC-101-066：保存请假（不发起流程）

- **对应需求：** FR-101-037
- **Given** 请假表单 type=add，已填写请假信息
- **When** 点击 approvalButton 中的"保存"按钮
- **Then** 调用 `addLeave(form)`
- **And** 成功后显示提示，路由跳回请假列表或保留在编辑页

### TC-101-067：提交请假并发起流程（前端发起）

- **对应需求：** FR-101-037, FR-101-038
- **Given** 请假表单 type=add，已填写完整信息，选择流程定义为 "leave_flow"
- **When** 点击 approvalButton 中的"提交"按钮
- **Then** `submitVerify` 弹窗打开
- **And** 弹窗支持选择审批人、选择抄送人、填写审批意见
- **When** 填写完成后点击确认提交
- **Then** 先调用 `addLeave(form)` 保存请假数据（获取 businessId）
- **And** 再调用 `startWorkFlow({ businessId, flowCode: 'leave_flow', variables: { ... }, bizExt: { ... } })`
- **And** 成功后路由跳转到编辑页 `type=edit`

### TC-101-068：审批请假

- **对应需求：** FR-101-037
- **Given** 审批人从待办任务点击业务编码跳转到请假编辑页 `type=edit`
- **When** 页面加载
- **Then** 调用 `getLeave(id)` 回显请假表单（表单 disabled = type !== 'view' 时为可编辑状态）
- **And** `approvalButton` 根据任务状态显示：审批通过 / 驳回 / 委派 / 转办 / 加签 等按钮
- **When** 点击"审批通过"
- **Then** 调用 `submitVerify` 收集审批意见 → 调用 `completeTask` 办理任务
- **And** 任务从审批人待办列表中移除

### TC-101-069：查看请假详情

- **对应需求：** FR-101-035
- **Given** 请假列表点击某行业务标题链接
- **When** 跳转到 leaveEdit `type=view`
- **Then** 表单所有字段 `:disabled="routeParams.type === 'view'"` → 全部不可编辑
- **And** approvalButton 根据 `pageType='view'` 不显示操作按钮
- **And** 可以查看 `approvalRecord` 审批记录

### TC-101-070：导出请假数据

- **对应需求：** FR-101-040
- **Given** 管理员拥有 `workflow:leave:export` 权限
- **When** 点击"导出"按钮
- **Then** 调用 `requestDownload('/workflow/leave/export', queryParams, filename)` 下载 Excel

---

## 十一、权限控制

### TC-101-071：无权限时按钮隐藏

- **对应需求：** 所有权限 FR
- **Given** 当前登录角色缺少 `workflow:definition:add` 权限
- **When** 导航到流程定义页面
- **Then** "添加"按钮不显示（`v-hasPermi` 返回 false）
- **Given** 缺少 `workflow:definition:import` 权限
- **Then** "部署流程文件"按钮不显示
- **Given** 缺少 `workflow:spel:remove` 权限
- **Then** SpEL 列表中"删除"按钮不显示

### TC-101-072：allTaskWaiting 页面权限

- **对应需求：** FR-101-030
- **Given** 当前用户没有 `workflow:allTask:list` 权限
- **When** 尝试访问 `/workflow/task/allTaskWaiting`
- **Then** 路由守卫拦截或页面不渲染（由路由 meta 权限控制）

---

## 十二、边界场景

### TC-101-073：分类树无数据

- **对应需求：** FR-101-005
- **Given** 系统中无流程分类
- **When** 流程定义页面加载
- **Then** `categoryTree()` 返回空数组，TreePanel 显示空状态

### TC-101-074：定义列表为空

- **对应需求：** FR-101-006
- **Given** 选中分类下无流程定义
- **When** 表格加载完成，`total = 0`
- **Then** 表格显示空数据状态
- **And** 分页组件隐藏 (`v-show="total > 0"`)

### TC-101-075：待办任务为空

- **对应需求：** FR-101-022
- **Given** 当前用户无待办任务
- **When** 待办任务页面加载
- **Then** `total = 0`，表格显示空状态

### TC-101-076：办理弹窗校验 — 未选审批动作

- **对应需求：** FR-101-023
- **Given** 办理弹窗已打开
- **When** 不选择审批动作（通过 / 驳回），直接点击提交
- **Then** 显示校验错误提示，不发送请求

### TC-101-077：办理弹窗校验 — 驳回未选节点

- **对应需求：** FR-101-023
- **Given** 办理弹窗已打开，选择审批动作为"驳回"
- **When** 不选择驳回节点，直接点击提交
- **Then** 显示"请选择驳回节点"校验提示

### TC-101-078：部署文件 — 未选分类上传

- **对应需求：** FR-101-008
- **Given** 部署流程文件弹窗已打开，未选择分类
- **When** 用户拖入文件
- **Then** `handlerBeforeUpload` 拦截，返回 false，显示"请选择左侧要上传的分类！"

### TC-101-079：请假表单校验 — 未选请假类型

- **对应需求：** FR-101-035
- **Given** 请假表单 type=add，未选择请假类型
- **When** 点击"保存"或"提交"
- **Then** 请假类型字段显示"请选择请假类型"校验错误

### TC-101-080：请假表单校验 — 请假天数为 0

- **对应需求：** FR-101-036
- **Given** 请假表单已选择同一天作为开始和结束日期
- **Then** `leaveDays` 计算为 1（最小 1 天）
- **When** 手动将 leaveDays 改为 0（如果可编辑的情况下）
- **Then** 提交时触发 leaveDays 的 min 校验

### TC-101-081：搜索面板折叠 / 展开

- **对应需求：** 所有搜索功能
- **Given** 任意工作流页面，搜索面板展开
- **When** 点击搜索面板 header 区域
- **Then** `showSearch` 切换为 false，搜索表单区域折叠
- **And** 搜索条件保留
- **When** 再次点击 header
- **Then** 搜索区域恢复展开

### TC-101-082：分页切换后选中清空

- **对应需求：** 所有表格
- **Given** 表格中已选中多行
- **When** 切换分页或 Tab
- **Then** 选中状态清空（由 `useTableSelection` 管理）

---

## 十三、集成测试场景

### TC-101-083：完整请假审批流程

- **Given** 系统已有已发布的请假流程定义
- **When** 员工 A 提交请假申请（type=add → 保存 → 提交）
- **Then** 请假记录创建，instanceId 生成
- **And** 审批人 B 的待办任务列表中新增一条待办
- **When** 审批人 B 点击待办 → 跳转到请假编辑页 → 点击"审批通过"
- **Then** 任务办理成功，员工 A 的请假记录状态更新
- **And** 审批人 B 的待办任务移除，转到已办任务

### TC-101-084：多节点审批委派

- **Given** 流程有 2 个审批节点，当前在节点 1
- **When** 节点 1 审批人 C 将任务委派给 D
- **Then** C 的待办移除，D 的待办新增
- **And** 委派记录在审批记录中可查

### TC-101-085：加签审批

- **Given** 审批节点当前有 1 个办理人
- **When** 办理人执行"加签"，选择 2 个额外审批人
- **Then** 任务退回等待，3 人全部审批后任务才流转
- **And** 加签记录在审批记录中显示

---

**文档版本：** 1.0
**创建日期：** 2026-08-10
**审核状态：** 待审核
