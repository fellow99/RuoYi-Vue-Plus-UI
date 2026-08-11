# 102-demo - 技术方案 (plan.md)

**模块编号：** 102
**模块名称：** 演示案例 (Demo)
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
| 后端依赖 | RuoYi-Vue-Plus v6 后端服务（提供 RESTful API） |
| 集成方式 | 标准 SPA 页面，通过 Axios 调用 RESTful API |

### 1.2 关键依赖

| 依赖 | 版本 | 在本模块中的作用 |
|------|------|----------------|
| Vue 3 | 3.5.40 | Composition API + `<script setup>` + ref/reactive/toRefs |
| TypeScript | ^6.0.3 | 类型定义（DemoVO, TreeVO, DemoForm 等） |
| Element Plus | 2.14.0 | el-table, el-form, el-dialog, el-card, el-button, el-input, el-tree-select, el-pagination |
| VueUse | — | useEventSource（在 push.ts 中，非本模块直接使用） |
| Pinia | 4.0.2 | 状态管理（本模块不直接使用 Store，依赖权限 Store） |
| Axios | — | HTTP 请求（通过 request 封装） |
| UnoCSS | 66.7.5 | 原子类样式（p-2, app-container 等） |
| Sass | 1.102.0 | scoped 样式 |

### 1.3 v6 相比 v5 关键变更

| 变更项 | v5 (5.X) | v6 (6.X) | 影响 |
|--------|----------|----------|------|
| 样式方案 | Tailwind CSS | UnoCSS (Wind3) | 原子类名变化，功能一致 |
| TypeScript | 5.x | 6.0.3 | 类型系统更严格 |
| 构建工具 | Vite 5.x | Vite 8.1.5 (Rolldown) | 构建速度提升，API 无变化 |
| demo 模块结构 | 与 v5 一致 | 与 v5 一致 | 无变更 |
| Hook 使用模式 | 同 v6 | Composition API + 自定义 Hooks | 与 v5 模式相同 |

---

## 二、宪法合规检查

| 宪法原则 | 状态 | 说明 |
|---------|------|------|
| 简单优于复杂 | ✅ | 测试单页面为标准 CRUD 模板，树形页面为标准树表模板，无冗余抽象 |
| 约定优于配置 | ✅ | API 命名、路由命名、权限标识遵循项目统一约定（`{module}:{entity}:{action}` 格式） |
| 实用优于完美 | ✅ | 使用项目内已建立的 Hook 模式（useLoading, useFormDialog, useTableSelection 等），复用度极高 |
| 安全优于便利 | ✅ | 权限按钮通过 v-hasPermi 指令控制；后端 API 进行权限校验；前端仅做展示层控制 |
| TypeScript 优先 | ✅ | 所有 API 调用使用明确的类型定义（DemoVO, DemoForm, DemoQuery, TreeVO 等） |
| Composition API 优先 | ✅ | 使用 `<script setup lang="ts">` 语法 |
| 权限驱动 | ✅ | 新增/修改/删除/导出按钮通过 v-hasPermi 指令按权限控制显示 |
| 组件化设计 | ✅ | 复用 Pagination、RightToolbar、el-table、el-dialog 等通用组件 |

---

## 三、数据模型

### 3.1 测试单（Demo）

```typescript
// src/api/demo/demo/types.ts

export interface DemoVO {
  id: string | number;        // 主键
  deptId: string | number;    // 部门id
  userId: string | number;    // 用户id
  orderNum: number;           // 排序号
  testKey: string;            // key键
  value: string;              // 值
}

export interface DemoForm extends BaseEntity {
  id?: string | number;
  deptId?: string | number;
  userId?: string | number;
  orderNum?: number;
  testKey?: string;
  value?: string;
}

export interface DemoQuery extends PageQuery {
  deptId?: string | number;
  userId?: string | number;
  orderNum?: number;
  testKey?: string;
  value?: string;
}
```

### 3.2 测试树（Tree）

```typescript
// src/api/demo/tree/types.ts

export interface TreeVO {
  id: string | number;          // 主键
  parentId: string | number;    // 父id
  deptId: string | number;      // 部门id
  userId: string | number;      // 用户id
  treeName: string;             // 值（树节点名）
  children: TreeVO[];           // 子节点（树形结构）
}

export interface TreeForm extends BaseEntity {
  id?: string | number;
  parentId?: string | number;
  deptId?: string | number;
  userId?: string | number;
  treeName?: string;
}

export interface TreeQuery {
  parentId?: string | number;
  deptId?: string | number;
  userId?: string | number;
  treeName?: string;
}
```

### 3.3 页面内部状态（PageData 泛型）

```typescript
// 测试单页面
const data = reactive<PageData<DemoForm, DemoQuery>>({
  form: { ...initFormData },
  queryParams: { pageNum: 1, pageSize: 10, ... },
  rules: { /* validation rules */ }
});
// test tree 同理，使用 TreeForm / TreeQuery
```

`PageData` 是项目定义的泛型接口，统一管理 form、queryParams、rules 三个核心响应式对象。

---

## 四、实现策略

### 4.1 组件树

```
views/demo/
├── demo/
│   └── index.vue                          # 测试单页面（285 行）
│       ├── <el-card class="search-wrap">  # 搜索面板（可折叠）
│       │   └── <el-form :inline="true">   # 搜索表单
│       │       ├── el-input (testKey)
│       │       ├── el-input (value)
│       │       ├── el-button (搜索)
│       │       └── el-button (重置)
│       ├── <el-card class="table-panel">  # 数据表格面板
│       │   ├── toolbar-actions            # 操作按钮组
│       │   │   ├── 新增 (v-hasPermi)
│       │   │   ├── 修改 (v-hasPermi, :disabled="single")
│       │   │   ├── 删除 (v-hasPermi, :disabled="multiple")
│       │   │   ├── 导出 (v-hasPermi)
│       │   │   └── RightToolbar           # 搜索折叠/刷新
│       │   ├── el-table                   # 数据表格
│       │   │   ├── selection 列
│       │   │   ├── 数据列 (id, deptId, userId, orderNum, testKey, value)
│       │   │   └── 操作列 (修改/删除图标按钮)
│       │   └── Pagination                 # 分页组件
│       └── <el-dialog>                    # 新增/修改弹窗
│           └── <el-form>
│               ├── el-input × 5
│               └── footer: 确定 + 取消
│
└── tree/
    └── index.vue                          # 测试树页面（276 行）
        ├── <el-card class="search-wrap">  # 搜索面板
        │   └── <el-form>
        │       ├── el-input (treeName)
        │       ├── el-button (搜索)
        │       └── el-button (重置)
        ├── <el-card class="table-panel">  # 树形表格面板
        │   ├── toolbar-actions
        │   │   ├── 新增 (v-hasPermi)
        │   │   ├── 展开/折叠
        │   │   └── RightToolbar
        │   └── el-table                   # 树形表格
        │       ├── row-key="id"
        │       ├── tree-props="{ children, hasChildren }"
        │       ├── default-expand-all
        │       ├── 数据列 × 4
        │       └── 操作列 (修改/新增/删除)
        └── <el-dialog>
            └── <el-form>
                ├── el-tree-select (parentId)
                ├── el-input × 3
                └── footer: 确定 + 取消
```

### 4.2 关键算法

**4.2.1 CRUD 标准模式（useFormDialog + useTableSelection）**

```typescript
// 1. 初始化表单与弹窗
const { dialog, resetForm: reset, openDialog, showDialog, closeDialog } =
  useFormDialog({ form, formRef, initialFormData: initFormData });

// 2. 多选管理
const { ids, single, multiple, handleSelectionChange } =
  useTableSelection<DemoVO>(item => item.id);

// 3. 新增：打开空白表单
const handleAdd = () => openDialog('添加测试单');

// 4. 修改：回显数据后打开表单
const handleUpdate = async (row) => {
  reset();
  const res = await getDemo(row.id);
  Object.assign(form.value, res.data);
  showDialog('修改测试单');
};

// 5. 提交：validate → addDemo / updateDemo
const submitForm = () => {
  formRef.value?.validate(async valid => {
    if (valid) {
      form.value.id ? await updateDemo(form.value) : await addDemo(form.value);
      modal.msgSuccess('修改成功');
      closeDialog();
      await getList();
    }
  });
};
```

**4.2.2 树形数据转换（handleTree）**

```typescript
// handleTree 将扁平数组转为嵌套树结构
const res = await listTree(queryParams.value);
const data = handleTree<TreeVO>(res.data, 'id', 'parentId');
// 输入: [{ id:1, parentId:0, ... }, { id:2, parentId:1, ... }]
// 输出: [{ id:1, parentId:0, children: [{ id:2, parentId:1, children:[] }] }]
```

**4.2.3 搜索重置模式**

```typescript
const { resetQuery } = useSearchReset({
  queryFormRef,
  queryParams,
  pageNumKey: 'pageNum',
  afterReset: () => { handleQuery(); }
});
```

**4.2.4 Loading 状态管理**

```typescript
const { loading, setLoading, withLoading } = useLoading(true);

// withLoading 自动设置 loading 状态
const getList = async () => {
  await withLoading(async () => {
    const res = await listDemo(queryParams.value);
    demoList.value = res.data?.rows;
    total.value = res.data?.total;
  });
};
```

**4.2.5 导出 Excel 文件下载**

```typescript
const handleExport = () => {
  requestDownload(
    'demo/demo/export',           // API 路径
    { ...queryParams.value },     // 查询参数（不含分页）
    `demo_${new Date().getTime()}.xlsx`  // 文件名
  );
};
```

### 4.3 错误处理策略

| 场景 | 策略 | 实现 |
|------|------|------|
| API 请求失败 | Axios 拦截器统一处理，显示错误消息 | `src/utils/request.ts` |
| 表单验证失败 | Element Plus el-form validate 显示错误提示 | `el-form :rules` |
| 删除前确认 | modal.confirm 二次确认弹窗 | `src/plugins/modal.ts` |
| 加载状态 | withLoading 包装，请求期间显示表格 loading | `useLoading` Hook |
| 提交按钮防重复 | buttonLoading ref 控制按钮 loading 状态 | `el-button :loading="buttonLoading"` |

### 4.4 权限控制机制

```
v-hasPermi 指令 → 检查用户权限列表 → 控制元素渲染
    ↓
'["demo:demo:add"]'  →  useUserStore().permissions.includes("demo:demo:add")
    ↓
true  → 显示按钮
false → 移除 DOM 元素
```

每个操作按钮独立绑定权限标识：`demo:demo:add` / `demo:demo:edit` / `demo:demo:remove` / `demo:demo:export`。

---

## 五、路由配置

| 属性 | 值 |
|------|-----|
| 路由路径 | 由后端 `getRouters()` 动态下发（预期为 `/demo/demo` 和 `/demo/tree`） |
| 路由组件 | `views/demo/demo/index.vue` 和 `views/demo/tree/index.vue` |
| 菜单归属 | 演示案例 (Demo) |
| 权限标识 | 由后端菜单权限系统控制，前端通过 v-hasPermi 指令控制按钮 |

---

## 六、文件清单

### 6.1 模块内文件

| 文件 | 用途 | 行数 |
|------|------|------|
| `src/views/demo/demo/index.vue` | 测试单 CRUD 页面（搜索+列表+弹窗表单） | 285 |
| `src/views/demo/tree/index.vue` | 测试树管理页面（树形表格+树选择器+弹窗表单） | 276 |
| `src/api/demo/demo/index.ts` | 测试单 API 函数（listDemo, getDemo, addDemo, updateDemo, delDemo） | 63 |
| `src/api/demo/demo/types.ts` | 测试单类型定义（DemoVO, DemoForm, DemoQuery） | 90 |
| `src/api/demo/tree/index.ts` | 测试树 API 函数（listTree, getTree, addTree, updateTree, delTree） | 62 |
| `src/api/demo/tree/types.ts` | 测试树类型定义（TreeVO, TreeForm, TreeQuery） | 80 |

### 6.2 共享依赖

| 文件 | 用途 |
|------|------|
| `src/hooks/async/useLoading.ts` | Loading 状态管理 |
| `src/hooks/dialog/useFormDialog.ts` | 弹窗表单状态管理 |
| `src/hooks/form/useSearchReset.ts` | 搜索重置逻辑 |
| `src/hooks/form/useSearchToggle.ts` | 搜索面板折叠/展开 |
| `src/hooks/table/useTableSelection.ts` | 表格多选管理 |
| `src/hooks/tree/useTreeTableExpand.ts` | 树形表格展开/折叠 |
| `src/utils/ruoyi.ts` | handleTree 树形转换工具 |
| `src/utils/request.ts` | HTTP 请求 + 文件下载（requestDownload） |
| `src/plugins/modal.ts` | 消息提示和确认弹窗 |
| `src/components/Pagination/` | 通用分页组件 |
| `src/components/RightToolbar/` | 表格工具栏 |
| `src/directive/permission/` | v-hasPermi / v-hasRole 权限指令 |
