# 004-dept 部门管理 — 技术方案 (plan.md)

**版本：** 6.0.0  
**最后更新：** 2026-08-10  
**实现文件：** `src/views/system/dept/index.vue`  
**API 文件：** `src/api/system/dept/index.ts`  
**类型文件：** `src/api/system/dept/types.ts`  

---

## 一、技术上下文

### 1.1 技术栈

| 层级 | 技术 | 版本 |
|------|------|------|
| 框架 | Vue 3 (Composition API + `<script setup>`) | 3.5.40 |
| 语言 | TypeScript | 6.0.3 |
| UI 库 | Element Plus | 2.14.3 |
| 表格 | `el-table`（树形表格 mode） | Element Plus 内置 |
| 树选择器 | `el-tree-select` | Element Plus 内置 |
| 状态管理 | 组件内部 `ref` / `reactive` | 无 Pinia Store |
| HTTP 客户端 | Axios（通过 `@/utils/request` 封装） | 1.18.1 |

### 1.2 依赖文件

| 文件 | 用途 |
|------|------|
| `src/api/system/dept/index.ts` | 部门 CRUD 的 7 个 API 函数 |
| `src/api/system/dept/types.ts` | DeptVO、DeptQuery、DeptForm 类型定义 |
| `src/api/system/user/index.ts` | `listUserByDeptId()` 查询部门下用户 |
| `src/hooks/async/useLoading.ts` | 加载状态管理 Hook |
| `src/hooks/dialog/useDialogState.ts` | 弹窗状态管理 Hook（visible / open / close / setTitle） |
| `src/hooks/form/useSearchReset.ts` | 搜索重置 Hook |
| `src/hooks/form/useSearchToggle.ts` | 搜索面板折叠 Hook |
| `src/hooks/tree/useTreeTableExpand.ts` | 树形表格展开/折叠 Hook |
| `src/utils/ruoyi.ts` | `handleTree()` 工具函数（扁平数组转树形结构） |
| `src/utils/dict.ts` | `useDict()` 获取字典数据（sys_normal_disable） |
| `src/plugins/modal.ts` | `modal.confirm()` / `modal.msgSuccess()` 全局弹窗/消息方法 |

---

## 二、组件架构

### 2.1 单文件组件结构

部门管理页面由单个 SFC（`index.vue`，381 行）承载全部功能，不拆分子组件。结构如下：

```
index.vue
├── <template> (189 行)
│   ├── 搜索筛选面板（el-card + el-form）
│   │   ├── deptName 输入框
│   │   ├── deptCategory 输入框
│   │   ├── status 下拉选择（sys_normal_disable 字典）
│   │   └── 搜索/重置按钮
│   ├── 表格面板（el-card + el-table）
│   │   ├── 工具栏：新增按钮 + 展开/折叠按钮 + RightToolbar
│   │   └── el-table（tree-props 模式）
│   │       ├── deptName 列（width: 260）
│   │       ├── deptCategory 列（width: 200）
│   │       ├── orderNum 列（width: 200）
│   │       ├── status 列（DictTag 渲染, width: 100）
│   │       ├── createTime 列（parseTime 格式化, width: 200）
│   │       └── 操作列（fixed="right"）
│   │           ├── 修改按钮（v-hasPermi: system:dept:edit）
│   │           ├── 新增按钮（v-hasPermi: system:dept:add）
│   │           └── 删除按钮（v-hasPermi: system:dept:remove）
│   └── 新增/编辑弹窗（el-dialog, width: 600px）
│       └── el-form（8 个字段，el-row + el-col 两列布局）
│           ├── parentId（el-tree-select，仅 parentId !== 0 显示）
│           ├── deptName（el-input）
│           ├── deptCategory（el-input）
│           ├── orderNum（el-input-number）
│           ├── leader（el-select，动态加载部门用户列表）
│           ├── phone（el-input，maxlength: 11）
│           ├── email（el-input，maxlength: 50）
│           └── status（el-radio-group，sys_normal_disable 字典）
│
├── <script setup lang="ts"> (184 行)
│   ├── 导入区（API 函数、Types、Hooks、Utils）
│   ├── 本地类型：DeptOptionsType（用于 el-tree-select）
│   ├── 响应式状态：
│   │   ├── deptList（表格数据，树形 DeptVO[]）
│   │   ├── loading（加载状态）
│   │   ├── showSearch（搜索面板展开状态）
│   │   ├── deptOptions（上级部门树选项）
│   │   ├── deptUserList（部门用户列表）
│   │   ├── isExpandAll（是否全部展开）
│   │   └── data（PageData<DeptForm, DeptQuery> 复合对象）
│   │       ├── form（表单数据，初始值 initFormData）
│   │       ├── queryParams（查询参数）
│   │       └── rules（表单验证规则）
│   ├── 核心方法：
│   │   ├── getList() → listDept → handleTree → deptList
│   │   ├── getDeptAllUser(deptId) → listUserByDeptId → deptUserList
│   │   ├── handleQuery() → getList()
│   │   ├── handleAdd(row?) → reset → listDept → deptOptions → openDialog
│   │   ├── handleUpdate(row) → reset → getDept → listDeptExcludeChild → getDeptAllUser → openDialog
│   │   ├── submitForm() → validate → addDept\|updateDept → msgSuccess → close → getList
│   │   └── handleDelete(row) → modal.confirm → delDept → getList → msgSuccess
│   └── 生命周期：onMounted → getList()
│
└── <style lang="scss" scoped>
    └── @use table-crud-page mixin
```

---

## 三、关键设计决策

### 3.1 数据加载策略：全量加载（Full Load）

**决策：** 部门管理采用一次性全量加载全部部门数据，不使用 Element Plus 树形表格的 lazy-load 模式。

**理由：**
1. 组织架构节点数量通常有限（多数企业 500 个节点内），全量加载性能可接受。
2. 全量加载后展开/折叠为纯前端操作，无需额外网络请求，用户体验更流畅。
3. 搜索、展开全部等功能需要全量数据支持。
4. 简化了新增/编辑时上级部门选择器的数据获取逻辑。

**数据流：**
```
listDept(query) → 后端返回扁平 DeptVO[] → handleTree(arr, 'deptId') → 前端树形 DeptVO[]
```

`handleTree()` 工具函数接受扁平数组，以 `deptId` 为 key，`parentId` 建立父子关联，生成有 `children` 字段的嵌套树形结构。

### 3.2 树形表格实现：el-table tree-props

**使用 Element Plus 内置的 el-table 树形模式**，不额外使用 el-tree 组件。

核心配置：
```html
<el-table
  :data="deptList"
  row-key="deptId"
  :tree-props="{ children: 'children', hasChildren: 'hasChildren' }"
  :default-expand-all="isExpandAll"
>
```

- `row-key="deptId"`：每行的唯一标识。
- `tree-props.children: 'children'`：指定 `children` 字段为子节点数据。
- `tree-props.hasChildren: 'hasChildren'`：指定 `hasChildren` 字段判断是否有子节点（用于懒加载模式，全量加载模式下非必需但保留兼容）。
- `default-expand-all`：通过 `isExpandAll` 响应式变量控制，由 `useTreeTableExpand` Hook 管理。

### 3.3 展开/折叠控制：useTreeTableExpand Hook

使用项目级自定义 Hook `useTreeTableExpand`：
```typescript
const { isExpandAll, handleToggleExpandAll } = useTreeTableExpand<DeptVO>({
  tableRef: deptTableRef,
  data: deptList
});
```

该 Hook 内部通过 `el-table` 的 `setTreeExpansion` 和 `toggleAllTreeExpansion` 方法控制展开状态。`handleToggleExpandAll` 在点击按钮时翻转 `isExpandAll` 并调用表格方法。

### 3.4 上级部门选择器

使用 Element Plus 的 `el-tree-select` 组件：

```html
<el-tree-select
  v-model="form.parentId"
  :data="deptOptions"
  :props="{ value: 'deptId', label: 'deptName', children: 'children' }"
  value-key="deptId"
  placeholder="选择上级部门"
  check-strictly
/>
```

- `check-strictly`：允许选择任意层级的节点（不局限于叶子节点）。
- `value-key="deptId"`：确保组件内部键值一致性。
- 数据源 `deptOptions` 在新增时来自全量 `listDept()`，编辑时来自 `listDeptExcludeChild()`。

### 3.5 编辑时的上级部门排除

编辑部门时，上级部门选择器不能包含当前部门自身及其后代节点（防止形成循环引用）。

**实现：**
1. 调用 `listDeptExcludeChild(row.deptId)` 获取排除当前节点及后代后的部门列表。
2. 将返回数据通过 `handleTree()` 转为树形结构赋值给 `deptOptions`。
3. 如果排除后结果为空（即该部门是唯一顶级部门），构造一个仅包含其父部门信息的占位选项：
```typescript
if (data.length === 0) {
  const noResultsOptions: DeptOptionsType = {
    deptId: res.data.parentId,
    deptName: res.data.parentName,
    children: []
  };
  deptOptions.value.push(noResultsOptions);
}
```

### 3.6 负责人选择器（动态用户列表）

负责人从该部门下的所有用户中选择。当打开编辑弹窗时触发：
```typescript
async function getDeptAllUser(deptId: any) {
  if (deptId !== null && deptId !== '' && deptId !== undefined) {
    const res = await listUserByDeptId(deptId);
    deptUserList.value = res.data;
  }
}
```

该 API 来自用户管理模块：`GET /system/user/list/dept/{deptId}`。

### 3.7 表单初始数据与验证规则

使用 `PageData<T, D>` 复合类型统一管理表单状态：

```typescript
const initData: PageData<DeptForm, DeptQuery> = {
  form: {
    deptId: undefined,
    parentId: undefined,
    deptName: undefined,
    deptCategory: undefined,
    orderNum: 0,
    leader: undefined,
    phone: undefined,
    email: undefined,
    status: '0'
  },
  queryParams: {
    pageNum: 1,
    pageSize: 10,
    deptName: undefined,
    deptCategory: undefined,
    status: undefined
  },
  rules: {
    parentId: [{ required: true, message: '上级部门不能为空', trigger: 'blur' }],
    deptName: [{ required: true, message: '部门名称不能为空', trigger: 'blur' }],
    orderNum: [{ required: true, message: '显示排序不能为空', trigger: 'blur' }],
    email: [{ type: 'email', message: '请输入正确的邮箱地址', trigger: ['blur', 'change'] }],
    phone: [{ pattern: /^1[3456789][0-9]\d{8}$/, message: '请输入正确的手机号码', trigger: 'blur' }]
  }
};
```

验证规则覆盖了三个必填字段（parentId、deptName、orderNum）以及两个格式校验字段（email、phone）。

### 3.8 新增与修改的统一提交

`submitForm()` 通过 `form.value.deptId` 是否存在来决定调用新增还是修改 API：
```typescript
form.value.deptId ? await updateDept(form.value) : await addDept(form.value);
```
这是常见的 CRUD 模式，新增表单 deptId 为 `undefined`，修改表单 deptId 有值。

### 3.9 弹窗状态管理：useDialogState Hook

```typescript
const { dialog, openDialog, closeDialog, setTitle } = useDialogState();
```
- `dialog.visible`：控制弹窗显隐。
- `dialog.title`：弹窗标题。
- `openDialog()`：打开弹窗并重置表单。
- `closeDialog()`：关闭弹窗并重置表单。
- `setTitle(title)`：设置弹窗标题（「添加部门」/「修改部门」）。

---

## 四、API 调用时序

### 4.1 页面加载
```
onMounted
  → getList()
    → GET /system/dept/list (带 queryParams 筛选)
    → handleTree(arr, 'deptId')
    → deptList = 树形数据 → 表格渲染
```

### 4.2 新增流程（从工具栏）
```
handleAdd()
  → reset() (清空表单)
  → GET /system/dept/list (无筛选，获取所有部门)
  → handleTree(arr, 'deptId')
  → deptOptions = 树形选项
  → form.parentId = undefined
  → setTitle('添加部门')
  → openDialog()
```

### 4.3 新增流程（从行操作）
```
handleAdd(row)
  → reset()
  → GET /system/dept/list
  → handleTree(arr, 'deptId')
  → deptOptions = 树形选项
  → form.parentId = row.deptId (预设上级)
  → setTitle('添加部门')
  → openDialog()
```

### 4.4 修改流程
```
handleUpdate(row)
  → reset()
  → GET /system/user/list/dept/{row.deptId} (查询部门用户)
  → GET /system/dept/{row.deptId} (查询部门详情)
  → form = 回填数据
  → GET /system/dept/list/exclude/{row.deptId} (查询可选上级)
  → handleTree(arr, 'deptId')
  → deptOptions = 排除后的树形选项
  → setTitle('修改部门')
  → openDialog()
```

### 4.5 提交流程
```
submitForm()
  → el-form.validate()
    → form.deptId 存在
      → PUT /system/dept
    → form.deptId 不存在
      → POST /system/dept
  → modal.msgSuccess('操作成功')
  → closeDialog()
  → getList()
```

### 4.6 删除流程
```
handleDelete(row)
  → modal.confirm('是否确认删除名称为"XXX"的数据项?')
  → DELETE /system/dept/{row.deptId}
  → getList() (刷新)
  → modal.msgSuccess('删除成功')
```

---

## 五、类型关键路径

```
DeptQuery (请求参数)
  ├── extends PageQuery
  ├── deptName?: string
  ├── deptCategory?: string
  └── status?: number

DeptVO (列表对象，从后端返回)
  ├── extends BaseEntity
  ├── deptId: string | number
  ├── parentId: string | number
  ├── parentName: string
  ├── deptName: string
  ├── deptCategory: string
  ├── orderNum: number
  ├── leader: string (userId)
  ├── phone: string
  ├── email: string
  ├── status: string
  ├── ancestors: string
  └── children: DeptVO[] (关键：递归构建树)

DeptForm (表单对象，提交到后端)
  └── 同 DeptVO 主要字段，但全部可选 (?)

DeptOptionsType (前端本地类型，el-tree-select 用)
  ├── deptId: number | string
  ├── deptName: string
  └── children: DeptOptionsType[]
```

---

## 六、权限配置

| 权限标识 | 控制元素 | 代码位置 |
|----------|----------|----------|
| `system:dept:add` | 「新增」按钮（工具栏 + 行操作） | 第 53 行，第 98-103 行 |
| `system:dept:edit` | 「修改」按钮（行操作） | 第 88-94 行 |
| `system:dept:remove` | 「删除」按钮（行操作） | 第 106-112 行 |

使用 `v-hasPermi` 自定义指令控制按钮显隐。

---

## 七、使用的公共 Hooks 汇总

| Hook | 来源 | 用途 |
|------|------|------|
| `useLoading(initialValue)` | `@/hooks/async/useLoading` | 提供 `loading` ref 和 `withLoading()` 包装器 |
| `useDialogState()` | `@/hooks/dialog/useDialogState` | 弹窗状态（visible, open, close, setTitle） |
| `useSearchToggle()` | `@/hooks/form/useSearchToggle` | 搜索面板展开/折叠（showSearch ref） |
| `useSearchReset({ queryFormRef, queryParams, afterReset })` | `@/hooks/form/useSearchReset` | 搜索条件重置 + 自动触发查询 |
| `useTreeTableExpand({ tableRef, data })` | `@/hooks/tree/useTreeTableExpand` | 树形表格全部展开/折叠控制 |

---

## 八、样式策略

使用 SCSS mixin `table-crud-page`（定义于 `src/assets/styles/components/_page-shell.scss`）统一页面布局风格：

```scss
@use '@/assets/styles/components/page-shell' as pageShell;
@include pageShell.table-crud-page;
```

该 mixin 提供搜索面板、表格面板、操作按钮区、弹窗的标准布局样式，与项目中其他 CRUD 页面保持一致。

页面使用 UnoCSS 原子工具类（如 `p-2`、`app-container`）作为补充。

---

## 九、当前限制与改进空间

1. **无拖拽排序**：当前不支持通过拖拽改变部门层级关系，仅支持通过编辑修改 parentId。
2. **无批量操作**：不支持批量删除或批量移动部门节点。
3. **无前端子部门检查**：删除部门时不检查子部门，完全依赖后端返回错误提示。可考虑前端预检查提供更好的用户体验。
4. **负责人仅限本部门**：负责人只能从当前部门下的用户中选择，不支持跨部门指定。
5. **搜索过滤为服务端过滤**：筛选条件会发送给后端重新查询，而不是在前端已加载数据中本地过滤。这对于节点数较少的场景是多余的。
