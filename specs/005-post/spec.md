# 岗位管理规格文档 (spec.md)

**模块编号：** 005-post
**模块名称：** 岗位管理 (Post Management)
**版本：** 6.0.0
**最后更新：** 2026-08-10
**技术栈：** Vue 3 + TypeScript + Element Plus + Vite

---

## 一、模块概述

### 1.1 业务定位

岗位管理是 RuoYi-Vue-Plus 系统管理域的核心模块之一，用于定义和维护组织内的岗位（职务）信息。岗位是用户身份的属性标签，与用户形成多对多关系（关联表 `sys_user_post`），在用户管理页面中用于分配用户的职务归属。

### 1.2 模块范围

本模块覆盖岗位信息的完整生命周期管理：

- 岗位的分页查询与多条件筛选（按部门、岗位编码、类别编码、岗位名称、状态）
- 岗位的新增、编辑、删除（支持单选和批量删除）
- 岗位编码的唯一性校验（后端保证）
- 岗位排序字段的维护（postSort）
- 岗位状态的启用/停用管理
- 岗位列表数据导出为 Excel
- 部门树联动筛选（左侧部门树 + 右侧岗位列表的经典布局）

### 1.3 用户故事

- 作为管理员，我可以查询所有岗位信息，并按部门、编码、名称、状态等条件筛选，以便快速找到目标岗位。
- 作为管理员，我可以新增岗位，填写岗位名称、编码、类别编码、所属部门、排序号和状态，以便定义新的职务。
- 作为管理员，我可以编辑已有岗位的信息，修改名称、所属部门、排序等属性，以便维护职务信息的准确性。
- 作为管理员，我可以删除不再使用的岗位（单个或批量），以便清理冗余数据。
- 作为管理员，我可以通过左侧部门树点击不同部门来快速筛选该部门下的岗位，以便按组织架构浏览岗位。
- 作为管理员，我可以在用户管理中为用户分配岗位，以便明确用户的职务归属。

---

## 二、功能需求 (FR)

### FR-POST-001：岗位列表查询

系统 MUST 提供岗位的分页列表查询功能，包含以下筛选条件：

| 筛选字段 | 类型 | 说明 |
|----------|------|------|
| postCode | 文本输入 | 岗位编码，模糊匹配 |
| postCategory | 文本输入 | 类别编码，模糊匹配 |
| postName | 文本输入 | 岗位名称，模糊匹配 |
| deptId | 树形下拉选择 | 部门筛选，el-tree-select 组件 |
| status | 下拉选择 | 岗位状态（0正常/1停用），字典值 `sys_normal_disable` |

查询结果以分页表格形式展示，包含以下列：

| 列 | 字段 | 说明 |
|----|------|------|
| 选择框 | — | 多选 checkbox，用于批量操作 |
| 岗位编码 | postCode | 岗位唯一编码 |
| 类别编码 | postCategory | 岗位分类编码 |
| 岗位名称 | postName | 岗位显示名称 |
| 部门 | deptName | 所属部门名称（冗余字段） |
| 排序 | postSort | 排序号（数值，升序） |
| 状态 | status | 正常/停用，以标签（Tag）形式展示 |
| 创建时间 | createTime | 创建时间（格式化显示） |
| 操作 | — | 修改、删除按钮 |

### FR-POST-002：岗位新增

系统 MUST 支持通过弹窗表单新增岗位。

**表单字段：**

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| postName | 文本输入 | 是 | 岗位名称 |
| deptId | 树形选择 (el-tree-select) | 是 | 所属部门 |
| postCode | 文本输入 | 是 | 岗位编码（唯一） |
| postCategory | 文本输入 | 否 | 类别编码 |
| postSort | 数字输入 (el-input-number) | 是 | 岗位排序，最小值 0 |
| status | 单选框组 | 是 | 岗位状态，默认 "0"（正常） |
| remark | 文本域 | 否 | 备注 |

**交互规则：**
- 点击"新增"按钮 → 弹出"添加岗位"对话框，宽度 500px
- 表单字段初始化为默认值（status = '0'，postSort = 0）
- 提交前进行前端表单校验（必填项检查）
- 提交成功后关闭对话框，刷新列表，显示"操作成功"提示

### FR-POST-003：岗位编辑

系统 MUST 支持通过弹窗表单编辑已有岗位。

**交互规则：**
- 点击行内"修改"按钮或选中单条记录后点击工具栏"修改"按钮
- 先调用 `getPost(postId)` 接口获取岗位详情
- 将接口返回数据回填到表单（Object.assign）
- 弹窗标题切换为"修改岗位"
- 提交时根据 `postId` 是否存在判断调用 addPost 还是 updatePost

### FR-POST-004：岗位删除

系统 MUST 支持岗位的单条删除和批量删除。

**交互规则：**
- 删除前弹出确认对话框：`是否确认删除岗位编号为"<postIds>"的数据项？`
- 调用 `delPost(postIds)` 接口
- 支持批量删除：表格多选后点击工具栏"删除"按钮
- 单条删除：inline 行操作按钮
- 删除成功后刷新列表，显示"删除成功"提示

### FR-POST-005：部门树筛选

系统 MUST 提供左侧部门树面板，用于按部门筛选岗位。

**交互规则：**
- 页面加载时调用 `deptTreeSelect()` 接口获取部门树数据
- 点击部门树节点时，将节点 ID 赋值给 `queryParams.belongDeptId`
- 同时清空 `queryParams.deptId`（树点击筛选用 belongDeptId，下拉选择用 deptId）
- 点击节点后自动触发列表查询
- 搜索重置时清空树选中状态（`treePanelRef.setCurrentKey(undefined)`）
- 部门树面板支持折叠/展开

### FR-POST-006：数据导出

系统 MUST 支持将岗位列表数据导出为 Excel 文件。

**交互规则：**
- 点击"导出"按钮，调用 download 工具函数
- 导出 URL：`system/post/export`
- 携带当前查询参数（queryParams）
- 导出文件名格式：`post_<timestamp>.xlsx`
- 需要 `system:post:export` 权限

### FR-POST-007：岗位编码唯一性

系统 MUST 保证岗位编码（postCode）在系统内唯一。

**交互规则：**
- 前端表单校验 postCode 为必填项
- 唯一性校验由后端 `/system/post` 接口实现
- 若提交重复的 postCode，后端返回错误（HTTP 500 业务错误）
- 前端 Axios 拦截器自动展示错误提示信息（ElMessage.error）
- 新增和编辑时均需校验（编辑时允许保持原编码不变）

### FR-POST-008：岗位状态管理

系统 MUST 支持岗位的启用/停用状态切换。

**交互规则：**
- 新增岗位默认状态为"正常"（status = '0'）
- 编辑时可通过单选框切换状态（正常/停用）
- 状态值映射来自字典 `sys_normal_disable`（0=正常，1=停用）
- 列表中状态列以 DictTag 组件渲染

---

## 三、数据模型

### 3.1 PostVO（岗位视图对象）

```typescript
interface PostVO extends BaseEntity {
  postId: number | string;     // 主键
  deptId: number | string;     // 所属部门 ID
  postCode: string;            // 岗位编码（唯一）
  postName: string;            // 岗位名称
  postCategory: string;        // 类别编码
  deptName: string;            // 部门名称（冗余字段，JOIN 查询）
  postSort: number;            // 排序号
  status: string;              // 状态（0=正常，1=停用）
  remark: string;              // 备注
}
```

继承自 `BaseEntity`：`createBy`, `createDept`, `createTime`, `updateBy`, `updateTime`

### 3.2 PostForm（岗位表单）

```typescript
interface PostForm {
  postId: number | string | undefined;
  deptId: number | string | undefined;
  postCode: string;
  postName: string;
  postCategory: string;
  postSort: number;
  status: string;
  remark: string;
}
```

### 3.3 PostQuery（岗位查询参数）

```typescript
interface PostQuery extends PageQuery {
  deptId: number | string;         // 下拉选择的部门 ID
  belongDeptId: number | string;   // 树点击的部门 ID（包含子部门）
  postCode: string;
  postName: string;
  postCategory: string;
  status: string;
}
```

继承自 `PageQuery`：`pageNum`, `pageSize`

**说明：** `deptId` 和 `belongDeptId` 互斥：
- 当用户通过部门下拉选择筛选时，传 `deptId`，清空 `belongDeptId`
- 当用户通过左侧部门树点击筛选时，传 `belongDeptId`，清空 `deptId`

---

## 四、权限控制

| 权限标识 | 控制范围 |
|----------|----------|
| `system:post:add` | 新增按钮的显示/隐藏（工具栏 + 表格上方） |
| `system:post:edit` | 修改按钮的显示/隐藏（工具栏 + 行操作） |
| `system:post:remove` | 删除按钮的显示/隐藏（工具栏 + 行操作） |
| `system:post:export` | 导出按钮的显示/隐藏 |
| `system:post:query` | 菜单可见性（由后端菜单接口控制，前端不直接使用） |

权限通过 `v-hasPermi` 指令控制，如：
```html
<el-button v-hasPermi="['system:post:add']" @click="handleAdd">新增</el-button>
<el-button v-hasPermi="['system:post:edit']" :disabled="single" @click="handleUpdate()">修改</el-button>
<el-button v-hasPermi="['system:post:remove']" :disabled="multiple" @click="handleDelete()">删除</el-button>
<el-button v-hasPermi="['system:post:export']" @click="handleExport">导出</el-button>
```

**工具栏按钮状态逻辑：**
- 修改按钮：未选中任何记录时禁用（`:disabled="single"` → `ids.length !== 1`）
- 删除按钮：未选中任何记录时禁用（`:disabled="multiple"` → `ids.length === 0`）

---

## 五、API 端点

| 方法 | 路径 | 用途 |
|------|------|------|
| GET | `/system/post/list` | 分页查询岗位列表 |
| GET | `/system/post/{postId}` | 查询单个岗位详情 |
| GET | `/system/post/optionselect` | 岗位下拉选择列表（可选参数 deptId, postIds） |
| POST | `/system/post` | 新增岗位 |
| PUT | `/system/post` | 修改岗位 |
| DELETE | `/system/post/{postIds}` | 删除岗位（支持批量，逗号分隔） |
| GET | `/system/post/deptTree` | 部门树结构（岗位管理专用） |
| POST | `/system/post/export` | 导出岗位 Excel |

---

## 六、非功能性需求

### 6.1 性能

- 岗位列表查询 SHOULD 在 2 秒内返回并展示结果（正常数据量）
- 部门树数据 SHOULD 在页面加载时一次性获取，不重复请求
- 表单弹窗打开 SHOULD 无明显延迟（编辑时含一次 API 请求）

### 6.2 可用性

- 列表数据加载时 MUST 显示 loading 状态（`v-loading`）
- 增删改操作完成后 MUST 提供明确的成功/失败提示（`modal.msgSuccess`）
- 表单提交前 MUST 进行前端必填项校验（`ElFormRules`）
- 删除操作前 MUST 弹出确认对话框（`modal.confirm`）
- 搜索区域 MUST 支持折叠/展开（`showSearch` toggle）
- 空搜索结果 MUST 显示空状态（Element Plus 表格默认行为）

### 6.3 安全性

- 所有操作按钮 MUST 受权限指令控制（`v-hasPermi`）
- 岗位编码唯一性 MUST 由后端保证
- 输入内容 MUST 通过 Vue 模板自动转义（XSS 防护）

### 6.4 响应式布局

- 页面 MUST 支持部门树面板折叠，展开时表格占 19/24 列宽，折叠时占 23/24 列宽
- 小屏幕（xs）下部门树面板自动隐藏

---

## 七、附录

### 7.1 与用户管理的关联

岗位信息在用户管理模块中被引用：

- 用户新增/编辑页面中，岗位以多选下拉框（或穿梭框）形式展示，数据来源于 `/system/post/optionselect`
- 用户详情接口返回 `postIds`（已分配的岗位 ID 列表）和 `postGroup`（岗位名称逗号拼接）
- 岗位删除时，后端应校验该岗位是否已有用户关联，如有关联应提示无法删除或自动解除关联

### 7.2 字典依赖

本模块依赖以下字典：

| 字典类型 | 字典名称 | 用途 |
|----------|----------|------|
| sys_normal_disable | 系统开关 | 岗位状态选项（正常/停用） |

---

**文档维护者：** RuoYi-Vue-Plus 开发团队
**对应计划文档：** `specs/005-post/plan.md`
**对应测试用例：** `specs/005-post/test-cases.md`
