# 岗位管理技术方案 (plan.md)

**模块编号：** 005-post
**模块名称：** 岗位管理 (Post Management)
**版本：** 6.0.0
**最后更新：** 2026-08-10
**对应规格：** `specs/005-post/spec.md`

---

## 一、技术上下文

### 1.1 运行时依赖

本模块为 RuoYi-Vue-Plus-UI 前端项目的子模块，复用项目全局技术栈：

| 技术 | 版本 | 用途 |
|------|------|------|
| Vue | 3.5.40 | Composition API + `<script setup>` |
| TypeScript | 6.0.3 | 类型定义 |
| Element Plus | 2.14.3 | UI 组件库（el-table, el-form, el-dialog, el-tree-select 等） |
| Pinia | 4.0.2 | 字典 Store（useDict） |
| Sass | 1.102.0 | 样式预处理器 |
| UnoCSS | 66.7.5 | 原子化 CSS（Wind3 预设） |

### 1.2 模块文件清单

```
src/
├── views/system/post/
│   └── index.vue          (406 行) — 岗位管理主页面
├── api/system/post/
│   ├── index.ts            (70 行)  — API 函数定义
│   └── types.ts            (31 行)  — TypeScript 类型定义
```

**说明：** 岗位管理模块结构简洁，仅包含一个主页面文件（`index.vue`）和一个 API/类型模块（`api/system/post/`）。没有子组件拆分，所有逻辑集中在 `index.vue` 中。

---

## 二、宪法合规检查

| 原则 | 状态 | 说明 |
|------|------|------|
| 简单优于复杂 | ✅ | 单文件实现，无过度拆分。标准 CRUD 表格模式。 |
| TypeScript 优先 | ✅ | PostVO、PostForm、PostQuery 类型完整定义，`<script setup lang="ts">` |
| Composition API | ✅ | 全部使用 Composition API + `<script setup>` 语法 |
| 组件化设计 | ⚠️ | 单文件 406 行，超过 250 LOC 建议阈值。TreePanel 为共享组件，其余逻辑内聚。 |
| 权限驱动 | ✅ | 4 个操作按钮均通过 `v-hasPermi` 指令控制 |
| 依赖管理 | ✅ | 依赖精确版本锁定（pnpm-lock.yaml） |
| 安全优先 | ✅ | 输入校验、确认弹窗、权限控制、Token 自动注入 |

---

## 三、实现策略

### 3.1 页面布局：Tree-Table 双栏模式

岗位管理页面采用若依项目标准化的 **TreePanel + Table** 双栏布局，通过 `@/components/TreePanel` 共享组件实现。

```
┌──────────────────────────────────────────────────────────┐
│  <el-row :gutter="20">                                    │
│                                                           │
│  ┌──────────────┐  ┌──────────────────────────────────┐  │
│  │  TreePanel   │  │  Search Panel (el-card)          │  │
│  │  (部门结构)   │  │  ├─ postCode 搜索框              │  │
│  │              │  │  ├─ postCategory 搜索框           │  │
│  │  部门名称     │  │  ├─ postName 搜索框              │  │
│  │  搜索框       │  │  ├─ deptId 树形下拉             │  │
│  │              │  │  ├─ status 下拉                  │  │
│  │  Dept Tree   │  │  └─ 搜索 / 重置 按钮              │  │
│  │  (节点点击)   │  │                                   │  │
│  │              │  │  Table Panel (el-card)            │  │
│  │              │  │  ├─ 工具栏 (新增/修改/删除/导出)  │  │
│  │              │  │  ├─ el-table (8 列数据)           │  │
│  │              │  │  └─ Pagination                    │  │
│  └──────────────┘  │                                   │  │
│                    │  Dialog (el-dialog)                │  │
│                    │  └─ el-form (7 个字段)            │  │
│                    └──────────────────────────────────┘  │
└──────────────────────────────────────────────────────────┘
```

**响应式布局：**
- `treeCollapsed = true` 时：TreePanel 隐藏，表格区 `el-col` 占 23/24 列宽
- `treeCollapsed = false` 时：TreePanel 占 5/24，表格区占 19/24
- XS 断点下（`:xs="24"`）：表格区占满全宽

### 3.2 搜索筛选面板

**实现位置：** `index.vue` 模板第 21-82 行

**筛选字段与表单绑定：**

| 表单字段 | v-model 绑定 | 组件类型 | 触发方式 |
|----------|-------------|----------|----------|
| postCode | `queryParams.postCode` | el-input | Enter 键 / 点击搜索 |
| postCategory | `queryParams.postCategory` | el-input | Enter 键 / 点击搜索 |
| postName | `queryParams.postName` | el-input | Enter 键 / 点击搜索 |
| deptId | `queryParams.deptId` | el-tree-select | Change / 点击搜索 |
| status | `queryParams.status` | el-select | Change / 点击搜索 |

**搜索逻辑：**

```typescript
const handleQuery = () => {
  queryParams.value.pageNum = 1;
  // deptId 和 belongDeptId 互斥处理
  if (queryParams.value.deptId) {
    queryParams.value.belongDeptId = undefined;
  }
  getList();
};
```

**搜索面板折叠：** 通过 `useSearchToggle` composable 管理 `showSearch` 状态。

### 3.3 数据表格（el-table）

**实现位置：** `index.vue` 模板第 128-174 行

**表格列配置：**

| 序号 | 列类型 | 标签 | prop | 宽度 | 对齐 | 特殊渲染 |
|------|--------|------|------|------|------|----------|
| 1 | selection | — | — | 55 | center | 多选 checkbox |
| 2 | hidden | 岗位编号 | postId | — | center | `v-if="false"` 隐藏 |
| 3 | 文本 | 岗位编码 | postCode | — | center | 搜索高亮 |
| 4 | 文本 | 类别编码 | postCategory | — | center | — |
| 5 | 文本 | 岗位名称 | postName | — | center | — |
| 6 | 文本 | 部门 | deptName | — | center | — |
| 7 | 数字 | 排序 | postSort | — | center | — |
| 8 | 标签 | 状态 | status | — | center | `<dict-tag>` 组件 |
| 9 | 时间 | 创建时间 | createTime | 180 | center | `parseTime()` 格式化 |
| 10 | 操作 | 操作 | — | 180 | center | 修改、删除按钮 |

**工具栏按钮状态逻辑：**

```typescript
const { ids, single, multiple, handleSelectionChange } = useTableSelection<PostVO>(item => item.postId);
// single = true → ids.length !== 1，即选中 0 条或多条 → 修改按钮禁用
// multiple = true → ids.length === 0，即未选中任何记录 → 删除按钮禁用
```

**数据获取：**

```typescript
const getList = async () => {
  await withLoading(async () => {
    const res = await listPost(queryParams.value);
    postList.value = res.data?.rows;
    total.value = res.data?.total;
  });
};
```

使用 `useLoading` composable 管理表格 loading 状态。

### 3.4 新增/编辑弹窗 (Dialog + Form)

**实现位置：** `index.vue` 模板第 186-227 行

**弹窗配置：**

| 属性 | 值 | 说明 |
|------|-----|------|
| v-model | `dialog.visible` | useFormDialog composable 管理 |
| title | `dialog.title` | "添加岗位" / "修改岗位" |
| width | 500px | 固定宽度 |
| append-to-body | true | 挂载到 body，避免层级和 overflow 问题 |
| center | false | 标题左对齐（默认） |

**表单字段与校验规则：**

```typescript
const initFormData: PostForm = {
  postId: undefined,
  deptId: undefined,
  postCode: '',
  postName: '',
  postCategory: '',
  postSort: 0,
  status: '0',
  remark: ''
};

const rules: ElFormRules = {
  postName: [{ required: true, message: '岗位名称不能为空', trigger: 'blur' }],
  postCode: [{ required: true, message: '岗位编码不能为空', trigger: 'blur' }],
  deptId: [{ required: true, message: '部门不能为空', trigger: 'blur' }],
  postSort: [{ required: true, message: '岗位顺序不能为空', trigger: 'blur' }]
};
```

**提交逻辑（新增/编辑判断）：**

```typescript
const submitForm = () => {
  postFormRef.value?.validate(async (valid: boolean) => {
    if (valid) {
      // 根据 postId 是否存在判断走新增还是编辑
      form.value.postId ? await updatePost(form.value) : await addPost(form.value);
      modal.msgSuccess('操作成功');
      closeDialog();
      await getList();
    }
  });
};
```

**编辑时的数据回填：**

```typescript
const handleUpdate = async (row?: Partial<PostVO>) => {
  resetForm();                                       // 先重置表单
  const postId = row?.postId || ids.value[0];        // 获取要编辑的 ID
  const res = await getPost(postId);                  // 调用详情接口
  Object.assign(form.value, res.data);                // 回填数据
  showDialog('修改岗位');                             // 弹窗
};
```

### 3.5 删除逻辑

**实现位置：** `index.vue` 第 377-383 行

```typescript
const handleDelete = async (row?: Partial<PostVO>) => {
  const postIds = row?.postId || ids.value;           // 单条删除用 row.postId，批量用 ids
  await modal.confirm('是否确认删除岗位编号为"' + postIds + '"的数据项？');
  await delPost(postIds);
  await getList();
  modal.msgSuccess('删除成功');
};
```

**删除按钮动态禁用：**
- 工具栏删除按钮：`multiple` 为 true（未选中任何记录）时禁用
- 行内删除按钮：始终可用（直接传 `scope.row`）

### 3.6 部门树联动

**实现位置：** `index.vue` 第 313-347 行

**树面板组件：** 使用共享组件 `@/components/TreePanel/index.vue`

```typescript
// 获取部门树数据
const getTreeSelect = async () => {
  const res = await deptTreeSelect();
  deptOptions.value = res.data;  // DeptTreeVO[]
};

// 节点点击事件
const handleNodeClick = (data: DeptVO) => {
  queryParams.value.belongDeptId = data.id;   // 树点击用 belongDeptId（包含子部门）
  queryParams.value.deptId = undefined;        // 清空下拉选择的 deptId
  handleQuery();                               // 立即查询
};
```

**重置时清除树选中：**

```typescript
const { resetQuery } = useSearchReset({
  queryFormRef,
  queryParams,
  pageNumKey: 'pageNum',
  resetExtras: () => {
    queryParams.value.deptId = undefined;
    treePanelRef.value?.setCurrentKey(undefined);  // 清除树高亮
    queryParams.value.belongDeptId = undefined;
  },
  afterReset: () => {
    handleQuery();
  }
});
```

### 3.7 导出

**实现位置：** `index.vue` 第 386-394 行

```typescript
const handleExport = () => {
  requestDownload(
    'system/post/export',
    { ...queryParams.value },
    `post_${new Date().getTime()}.xlsx`
  );
};
```

`requestDownload` 来自 `@/utils/request`，配置：
- Content-Type: `application/x-www-form-urlencoded`
- responseType: `blob`
- 自动创建 `<a>` 标签触发下载

### 3.8 使用到的 Composables（Hooks）

本模块通过 5 个 composables 实现关注点分离：

| Composable | 来源 | 用途 | 返回 |
|------------|------|------|------|
| `useLoading` | `@/hooks/async/useLoading` | 表格 loading 状态管理 | `{ loading, withLoading }` |
| `useFormDialog` | `@/hooks/dialog/useFormDialog` | 弹窗生命周期（打开/关闭/重置） | `{ dialog, add, edit, cancel, resetForm, ... }` |
| `useSearchReset` | `@/hooks/form/useSearchReset` | 搜索表单重置逻辑 | `{ resetQuery }` |
| `useSearchToggle` | `@/hooks/form/useSearchToggle` | 搜索面板折叠状态 | `{ showSearch }` |
| `useTableSelection` | `@/hooks/table/useTableSelection` | 表格多选状态 | `{ ids, single, multiple, handleSelectionChange }` |
| `useTreeCollapsed` | `@/hooks/tree/useTreeCollapsed` | 树面板折叠状态 | `{ treeCollapsed }` |

`useFormDialog` 详细配置：

```typescript
const { dialog, resetForm, openDialog, showDialog, closeDialog } = useFormDialog({
  form,                   // Ref<PostForm>
  formRef: postFormRef,   // Ref<ElFormInstance>
  initialFormData: initFormData
});

// openDialog(title) → 新增模式：重置表单 → 弹窗
// showDialog(title) → 编辑模式：不重置 → 弹窗（数据已回填）
// closeDialog()    → 关闭弹窗
```

### 3.9 字典数据获取

```typescript
const { sys_normal_disable } = toRefs<any>(useDict('sys_normal_disable'));
// 返回 [{ label: '正常', value: '0' }, { label: '停用', value: '1' }]

// 在搜索和表单中作为下拉选项：
// <el-option v-for="dict in sys_normal_disable" :key="dict.value" :label="dict.label" :value="dict.value" />
// 在表格中作为标签渲染：
// <dict-tag :options="sys_normal_disable" :value="scope.row.status" />
```

字典数据通过 Pinia `useDictStore` 缓存，首次加载后不重复请求。

---

## 四、数据流

### 4.1 页面初始化

```
onMounted()
  ├─ getTreeSelect()          → GET /system/post/deptTree  → deptOptions
  └─ getList()                 → GET /system/post/list      → postList + total
       └─ withLoading(true)     → loading = true → API 完成 → loading = false
```

### 4.2 搜索/筛选流程

```
用户操作                    代码流程
────────────────────────────────────────
点击搜索按钮           → handleQuery()
                          ├─ pageNum = 1
                          ├─ deptId 存在 → belongDeptId = undefined
                          └─ getList()

点击重置按钮           → resetQuery()
                          ├─ 清空 queryParams
                          ├─ 重置 treePanelRef.setCurrentKey(undefined)
                          └─ handleQuery()

回车键触发             → @keyup.enter="handleQuery"

点击部门树节点         → handleNodeClick(data)
                          ├─ belongDeptId = data.id
                          ├─ deptId = undefined
                          └─ handleQuery()
```

### 4.3 CRUD 操作流程

```
新增：handleAdd()
  → openDialog('添加岗位')
      └─ 重置表单 → 弹窗显示
          └─ submitForm()
              └─ validate() → valid → addPost(form) → closeDialog → getList()

编辑：handleUpdate(row)
  → resetForm()
  → getPost(postId)
  → Object.assign(form, res.data)
  → showDialog('修改岗位')
      └─ submitForm()
          └─ validate() → valid → updatePost(form) → closeDialog → getList()

删除：handleDelete(row?)
  → postIds = row?.postId || ids
  → modal.confirm()
  → delPost(postIds)
  → getList()
  → modal.msgSuccess('删除成功')
```

### 4.4 权限数据流

```
用户登录
  → useUserStore.getInfo()
      → GET /system/user/getInfo → permissions[] (含 system:post:*)
          ↓
  v-hasPermi 指令
      → 读取 useUserStore().permissions
      → 匹配 'system:post:add' / 'system:post:edit' 等
      → 控制按钮显隐
```

---

## 五、样式方案

**实现位置：** `index.vue` 第 402-406 行

```scss
<style lang="scss" scoped>
@use '@/assets/styles/components/page-shell' as pageShell;
@include pageShell.tree-table-crud-page;
</style>
```

通过 Sass `@use` 引入全局页面布局 mixin `tree-table-crud-page`，该 mixin 提供：

- 双栏布局的栅格样式
- 搜索面板折叠动画
- 表格面板的卡片样式
- 工具栏的 flex 布局
- 响应式断点适配

**页面使用的 UnoCSS 原子类（模板中）：**

| 原子类 | 作用 |
|--------|------|
| `p-2` | 页面内边距 |
| `app-container` | 主容器（全局定义） |
| `content-grid` | 内容栅格布局 |
| `content-main` | 主内容区 |
| `tree-content-col` | 树表格联动列 |
| `is-tree-collapsed` | 树折叠时样式 |

---

## 六、潜在改进点

### 6.1 代码行数

当前 `index.vue` 为 406 行（含模板、脚本、样式），超过项目中提倡的 250 LOC 建议阈值。可考虑拆分：

- `PostTable.vue` — 表格区域（模板 + 选择逻辑）
- `PostFormDialog.vue` — 新增/编辑弹窗（模板 + 表单逻辑）
- `index.vue` — 页面编排（布局 + 数据流协调）

**但当前不强制拆分**，因为模块复杂度低（标准 CRUD 无特殊业务逻辑），保持单文件便于快速理解。

### 6.2 类型严格度

部分代码使用了 `any` 类型（如 `toRefs<any>(useDict('sys_normal_disable'))`），是为兼容 Element Plus 组件 Props 的类型约束。建议后续在字典 composable 层面提供泛型支持。

---

**文档维护者：** RuoYi-Vue-Plus 开发团队
**对应规格文档：** `specs/005-post/spec.md`
**对应测试用例：** `specs/005-post/test-cases.md`
