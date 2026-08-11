# 菜单管理实施计划文档 (plan.md)

**模块编号：** 006-menu
**版本：** 6.0.0
**最后更新：** 2026-08-10

---

## 一、技术架构

### 1.1 技术栈

| 维度 | 选型 | 版本 |
|------|------|------|
| 前端框架 | Vue 3 (Composition API + `<script setup>`) | 3.5.40 |
| 类型系统 | TypeScript | 6.0.3 |
| UI 组件库 | Element Plus | 2.14.3 |
| HTTP 客户端 | Axios (通过 `@/utils/request` 封装) | 1.18.1 |
| 样式方案 | UnoCSS (Wind3 preset) + SCSS | 66.7.5 / 1.102.0 |
| 路由框架 | Vue Router | 5.2.0 |
| 状态管理 | Pinia | 4.0.2 |
| 图标方案 | @iconify/vue + vite-plugin-svg-icons-ng | 5.0.1 / 1.9.2 |

### 1.2 组件树

```
views/system/menu/index.vue (Menu)
├── <el-card search-panel>                 ← 筛选区（可折叠）
│   └── <el-form> :model="queryParams"
│       ├── <el-input> menuName            ← 菜单名称搜索
│       ├── <el-select> status             ← 状态下拉（sys_normal_disable 字典）
│       └── <el-button> 搜索 / 重置
│
├── <el-card table-panel>                  ← 数据展示区
│   ├── #header
│   │   ├── 标题区（菜单列表）
│   │   ├── <el-button> 新增              ← v-hasPermi="['system:menu:add']"
│   │   ├── <el-button> 级联删除          ← v-hasPermi="['system:menu:remove']"
│   │   └── <RightToolbar>                ← 搜索切换 + 刷新
│   │
│   └── <el-table> :data="menuList"       ← 树形表格
│       ├── lazy + :load="getChildrenList" ← 懒加载子节点
│       ├── :tree-props="{ children: 'children', hasChildren: 'hasChildren' }"
│       ├── row-key="menuId"
│       ├── columns:
│       │   ├── menuName → <svg-icon> + 名称
│       │   ├── menuType → <el-tag> (目录/菜单/按钮/外链)
│       │   ├── orderNum
│       │   ├── perms
│       │   ├── component
│       │   ├── status → <dict-tag>
│       │   └── operations → 修改/新增子/删除 (v-hasPermi)
│       └── :default-expand-all="false"
│
├── <el-dialog> dialog.visible            ← 新增/编辑弹窗 (750px)
│   └── <el-form> :model="form" :rules="rules"
│       ├── <el-tree-select> parentId     ← 上级菜单（menuOptions）
│       ├── <el-radio-group> menuType     ← M目录 / C菜单 / F按钮
│       ├── <IconSelect> icon             ← v-if="form.menuType !== 'F'"
│       ├── <el-input> menuName
│       ├── <el-input-number> orderNum
│       ├── <el-radio-group> isFrame      ← v-if="form.menuType !== 'F'"
│       ├── <el-input> path               ← v-if="form.menuType !== 'F'"
│       ├── <el-input> component          ← v-if="form.menuType === 'C'"
│       ├── <el-input> perms              ← v-if="form.menuType !== 'M'"
│       ├── <el-input> queryParam         ← v-if="form.menuType === 'C'"
│       ├── <el-radio-group> isCache      ← v-if="form.menuType === 'C'"
│       ├── <el-radio-group> visible      ← v-if="form.menuType !== 'F'"
│       ├── <el-input> activeMenu         ← v-if="form.visible !== '0'"
│       ├── <el-radio-group> status
│       └── <el-input> remark
│
└── <el-dialog> deleteDialog.visible      ← 级联删除弹窗 (750px)
    └── <el-tree> :data="menuOptions"     ← 带复选框的菜单树
        ├── show-checkbox
        ├── node-key="menuId"
        ├── :check-strictly="false"       ← 父子联动勾选
        └── :default-expanded-keys="[0]"
```

---

## 二、文件清单

### 2.1 页面文件

| 文件 | 路径 | 说明 |
|------|------|------|
| 菜单管理主页 | `src/views/system/menu/index.vue` | 单文件组件，654 行，包含模板、脚本和样式 |

### 2.2 API 文件

| 文件 | 路径 | 说明 |
|------|------|------|
| 菜单 CRUD API | `src/api/system/menu/index.ts` | 8 个接口函数（listMenu、getMenu、treeselect、roleMenuTreeselect、addMenu、updateMenu、delMenu、cascadeDelMenu） |
| 菜单路由 API | `src/api/menu.ts` | `getRouters()` 获取动态路由数据 |
| 菜单类型定义 | `src/api/system/menu/types.ts` | MenuVO、MenuForm、MenuQuery、MenuTreeOption、RoleMenuTree 等 TypeScript 接口 |

### 2.3 依赖组件

| 组件 | 导入路径 | 用途 |
|------|----------|------|
| IconSelect | `@/components/IconSelect` | 图标选择器，在新增/编辑弹窗中使用 |
| SvgIcon | `@/components/SvgIcon` | SVG 图标渲染，在表格菜单名列中使用 |
| DictTag | `@/components/DictTag` | 字典标签渲染，在状态列中使用 |
| RightToolbar | `@/components/RightToolbar` | 表格右侧工具栏，控制搜索面板显示和刷新 |

### 2.4 依赖 Composables

| Hook | 导入路径 | 用途 |
|------|----------|------|
| useLoading | `@/hooks/async/useLoading` | loading 状态管理，包裹异步操作 |
| useDialogState | `@/hooks/dialog/useDialogState` | 弹窗状态管理（visible、title、open/close） |
| useSearchReset | `@/hooks/form/useSearchReset` | 搜索重置逻辑 |
| useSearchToggle | `@/hooks/form/useSearchToggle` | 搜索面板展开/折叠状态 |

### 2.5 依赖工具/插件

| 工具 | 导入路径 | 用途 |
|------|----------|------|
| handleTree | `@/utils/ruoyi` | 将扁平数组转换为树形结构 |
| useDict | `@/utils/dict` | 获取系统字典数据 |
| modal | `@/plugins/modal` | 弹窗确认和消息提示 |
| MenuTypeEnum | `@/enums/MenuTypeEnum` | 菜单类型枚举（M/C/F） |

---

## 三、核心实现逻辑

### 3.1 数据流

```
页面挂载 (onMounted)
  │
  └─▶ getList()
       │
       ├─▶ listMenu(queryParams)  ← API: GET /system/menu/list
       │     │
       │     └─▶ res.data: MenuVO[]  ← 扁平菜单数组
       │           │
       │           ├─▶ 按 parentId 分组 → menuChildrenListMap
       │           │     { parentId → [child1, child2, ...] }
       │           │
       │           ├─▶ 计算 hasChildren 属性
       │           │     menu.hasChildren = menuChildrenListMap[menu.menuId]?.length > 0
       │           │
       │           ├─▶ 找出顶层菜单（parentId 不在当前数据中）
       │           │     menuList = res.data.filter(menu => !menuIdSet.has(menu.parentId))
       │           │
       │           └─▶ refreshAllExpandMenuData()
       │                 遍历 menuExpandMap 中已展开节点，重新加载子数据
       │
       └─▶ 模板渲染：<el-table> :data="menuList"
```

### 3.2 懒加载树形表格

元素 Plus 的 `<el-table>` 通过以下配置实现懒加载的树形表格：

```typescript
// 表格配置
<el-table
  :data="menuList"
  row-key="menuId"
  lazy                           // 启用懒加载
  :load="getChildrenList"        // 展开时触发的加载函数
  :tree-props="{ children: 'children', hasChildren: 'hasChildren' }"
  :default-expand-all="false"    // 默认不展开
>
```

**懒加载流程：**

1. 用户点击某行的展开箭头，Element Plus 调用 `getChildrenList(row, treeNode, resolve)`。
2. 将当前节点的 `{ row, treeNode, resolve }` 存入 `menuExpandMap`，后续 CRUD 操作后可据此刷新。
3. 从 `menuChildrenListMap` 中读取该 `menuId` 的子节点数组。
4. 如果子节点为空（全部被删除），调用 `menuTableRef.updateKeyChildren()` 关闭该节点的展开状态。
5. 调用 `resolve(children)` 将子节点数据交给 Element Plus 渲染。

**刷新机制：**

当新增、修改或删除节点后，需要刷新受影响的已展开节点：

```typescript
// 刷新指定父节点的子数据
const refreshLoadTree = (parentId: string | number) => {
  if (menuExpandMap.value[parentId]) {
    const { row, treeNode, resolve } = menuExpandMap.value[parentId];
    if (row) {
      getChildrenList(row, treeNode, resolve);  // 重新加载直接子节点
      if (row.parentId) {
        // 同时刷新祖父节点（确保 hasChildren 正确）
        const grandpaMenu = menuExpandMap.value[row.parentId];
        getChildrenList(grandpaMenu.row, grandpaMenu.treeNode, grandpaMenu.resolve);
      }
    }
  }
};
```

### 3.3 菜单类型枚举与标签映射

```typescript
import { MenuTypeEnum } from '@/enums/MenuTypeEnum';
// MenuTypeEnum.M = 'M'  (目录)
// MenuTypeEnum.C = 'C'  (菜单)
// MenuTypeEnum.F = 'F'  (按钮)

const getMenuTypeMeta = (menu: Partial<MenuVO>): { label: string; type: MenuTagType } => {
  if (menu.menuType === MenuTypeEnum.F) {
    return { label: '按钮', type: 'warning' };      // 橙色标签
  }
  if (menu.isFrame === 'Y') {
    return { label: '外链', type: 'danger' };        // 红色标签
  }
  if (menu.menuType === MenuTypeEnum.M) {
    return { label: '目录', type: 'primary' };       // 蓝色标签
  }
  return { label: '菜单', type: 'success' };         // 绿色标签
};
```

注意：外链判断优先级高于菜单类型，即即使 `menuType` 为 C，若 `isFrame === 'Y'`，也显示为"外链"标签。

### 3.4 图标可见性判断

```typescript
const isMenuIconVisible = (icon?: string) => {
  const normalizedIcon = icon?.trim();
  return !!normalizedIcon && normalizedIcon !== '#';
};
```

仅当 `icon` 字段有值且不等于 `#` 时才渲染 `<svg-icon>` 组件。`#` 值通常来自后端默认值或空图标占位。

### 3.5 表单字段条件渲染

新增/编辑弹窗中的表单字段根据 `form.menuType` 的值动态显示或隐藏：

```
form.menuType === 'M' (目录)：
  显示: parentId, menuType, icon, menuName, orderNum, isFrame, path, visible, activeMenu?, status, remark
  隐藏: component, perms, queryParam, isCache

form.menuType === 'C' (菜单)：
  显示: parentId, menuType, icon, menuName, orderNum, isFrame, path, component, perms, queryParam, isCache, visible, activeMenu?, status, remark
  隐藏: 无（所有字段均可配）

form.menuType === 'F' (按钮)：
  显示: parentId, menuType, menuName, orderNum, perms, status, remark
  隐藏: icon, isFrame, path, component, queryParam, isCache, visible, activeMenu
```

### 3.6 权限指令绑定

页面中所有敏感操作按钮均通过 `v-hasPermi` 指令控制：

| 按钮 | 权限标识 | 指令写法 |
|------|---------|----------|
| 工具栏"新增" | `system:menu:add` | `v-hasPermi="['system:menu:add']"` |
| 工具栏"级联删除" | `system:menu:remove` | `v-hasPermi="['system:menu:remove']"` |
| 行操作"修改" | `system:menu:edit` | `v-hasPermi="['system:menu:edit']"` |
| 行操作"新增子" | `system:menu:add` | `v-hasPermi="['system:menu:add']"` |
| 行操作"删除" | `system:menu:remove` | `v-hasPermi="['system:menu:remove']"` |

### 3.7 级联删除实现

级联删除使用独立的弹窗组件，包含一棵带复选框的完整菜单树：

```typescript
// 打开级联删除弹窗
const handleCascadeDelete = () => {
  menuTreeRef.value?.setCheckedKeys([]);   // 清空上次勾选
  getTreeselect();                          // 加载完整菜单树
  openDeleteDialog();                       // 打开弹窗
};

// 提交级联删除
const submitDeleteForm = async () => {
  const menuIds = menuTreeRef.value?.getCheckedKeys();
  if (menuIds.length < 0) {
    modal.msgWarning('请选择要删除的菜单');
    return;
  }
  deleteLoading.value = true;
  await cascadeDelMenu(menuIds)             // API: DELETE /system/menu/cascade/{ids}
    .finally(() => (deleteLoading.value = false));
  await getList();                          // 刷新列表
  modal.msgSuccess('删除成功');
  closeDeleteDialog();
};
```

菜单树的 `check-strictly` 设为 `false`（默认值），实现父子联动：勾选父节点时子节点自动全选，取消父节点时子节点自动取消。

### 3.8 菜单选项树构建

上级菜单选择器和级联删除树的数据源通过 `getTreeselect()` 构建：

```typescript
const getTreeselect = async () => {
  menuOptions.value = [];
  const response = await listMenu();                    // 获取扁平菜单数组
  const menu: MenuOptionsType = {
    menuId: 0,
    menuName: '主类目',
    children: []
  };
  // handleTree 将扁平数组转为树形结构，根节点 parentId=0
  menu.children = handleTree<MenuOptionsType>(response.data, 'menuId');
  menuOptions.value.push(menu);                         // 包装为虚拟根"主类目"
};
```

`handleTree` 工具函数通过 `parentId` 字段将扁平数据构建成嵌套的树形结构，使得 `<el-tree-select>` 和 `<el-tree>` 可以直接渲染。

---

## 四、从菜单到 Vue Router 的映射

### 4.1 整体流程

菜单管理配置的数据最终通过以下流程转化为前端路由：

```
1. 用户登录成功
2. permissionStore.generateRoutes()
   ├─▶ getRouters() → 后端返回过滤后的菜单 JSON
   │   返回格式示例：
   │   [
   │     {
   │       "name": "System",
   │       "path": "/system",
   │       "component": "Layout",
   │       "meta": { "title": "系统管理", "icon": "system" },
   │       "children": [
   │         {
   │           "name": "Menu",
   │           "path": "menu",
   │           "component": "system/menu/index",
   │           "meta": { "title": "菜单管理" }
   │         }
   │       ]
   │     }
   │   ]
   │
   └─▶ filterAsyncRouter() 递归转换
        ├─ component === "Layout"      → import Layout from '@/layout/index.vue'
        ├─ component === "ParentView"  → import ParentView from '@/components/ParentView'
        ├─ component === "InnerLink"   → import InnerLink from '@/components/iFrame'
        └─ 其他 component               → loadView(componentPath)
                                           └─▶ viewModuleMap[componentPath]
                                               viewModuleMap 由 import.meta.glob 预建：
                                               {
                                                 'system/menu/index': () => import('@/views/system/menu/index.vue'),
                                                 ...
                                               }
```

### 4.2 loadView 实现原理

```typescript
// Vite 的 import.meta.glob 在构建时静态分析所有 .vue 文件
const modules = import.meta.glob('./../../views/**/*.vue');

// 构建路径 → 组件懒加载函数的映射
// 示例映射：
// 'system/menu/index' → () => import('./../../views/system/menu/index.vue')
// 'system/user/index' → () => import('./../../views/system/user/index.vue')

function loadView(view: string) {
  // view 参数即菜单管理 component 字段值
  // 如 "system/menu/index" → 查找模块 → 返回懒加载组件
  for (const path in modules) {
    if (path.includes(view)) {
      return modules[path];
    }
  }
}
```

### 4.3 菜单字段到路由 Meta 的映射

| 菜单字段 | 路由 meta 字段 | 说明 |
|----------|---------------|------|
| menuName | meta.title | 侧边栏和面包屑标题 |
| icon | meta.icon | 侧边栏图标 |
| isCache === 'N' | meta.noCache: true | 不加入 `<keep-alive>` 缓存 |
| visible === '1' | hidden: true | 不在侧边栏显示 |
| activeMenu | meta.activeMenu | 高亮指定菜单项 |
| orderNum | — | 控制同层级菜单的排序 |
| isFrame === 'Y' | — | 使用 InnerLink 组件，iframe 加载外链 |

---

## 五、表单校验规则

### 5.1 前端校验

```typescript
const rules = {
  menuName: [
    { required: true, message: '菜单名称不能为空', trigger: 'blur' }
  ],
  orderNum: [
    { required: true, message: '菜单顺序不能为空', trigger: 'blur' }
  ],
  path: [
    { required: true, message: '路由地址不能为空', trigger: 'blur' }
  ]
};
```

### 5.2 字段级条件

- `menuName`：所有类型必填。
- `orderNum`：所有类型必填，使用 `<el-input-number>` 组件，最小值 0。
- `path`：仅在 `menuType !== 'F'` 时显示且必填。对于外链，路径需以 `http(s)://` 开头。
- `component`：仅在 `menuType === 'C'` 时显示，非必填（前端不强校验，后端可能校验）。
- `perms`：仅在 `menuType !== 'M'` 时显示，非必填，最大长度 100。推荐格式 `模块:实体:操作`。

### 5.3 初始值

```typescript
const initFormData = {
  path: '',
  menuId: undefined,
  parentId: 0,           // 默认挂在虚拟根"主类目"下
  menuName: '',
  icon: '',
  menuType: MenuTypeEnum.M,  // 默认选"目录"
  orderNum: 1,
  isFrame: 'N',          // 默认内部路由
  isCache: 'Y',          // 默认缓存
  visible: '0',          // 默认显示
  status: '0',           // 默认启用
  activeMenu: '',
  remark: ''
};
```

---

## 六、字典数据依赖

菜单管理页面使用以下系统字典：

| 字典类型 | 用途 | 选项 |
|----------|------|------|
| `sys_show_hide` | 显示状态 radio | 0=显示、1=隐藏 |
| `sys_normal_disable` | 菜单状态 radio / 查询条件下拉 | 0=正常、1=停用 |
| `sys_yes_no` | 是否外链 radio | Y=是、N=否 |

字典数据通过 `useDict()` 获取：

```typescript
const { sys_show_hide, sys_normal_disable, sys_yes_no } = toRefs<any>(
  useDict('sys_show_hide', 'sys_normal_disable', 'sys_yes_no')
);
```

---

## 七、样式实现

### 7.1 页面样式架构

页面使用项目统一的 `table-crud-page` SCSS mixin：

```scss
@use '@/assets/styles/components/page-shell' as pageShell;
@include pageShell.table-crud-page;
```

该 mixin 提供搜索面板、表格面板、弹窗等标准布局样式（圆角、阴影、间距等）。

### 7.2 自定义样式

```scss
.data-table {
  .menu-name-cell {
    display: inline-flex;
    align-items: center;
    gap: 8px;
    min-width: 0;
  }

  .menu-name-text {
    min-width: 0;  // 配合 show-overflow-tooltip 实现文字溢出省略
  }
}

.tree-border {
  height: 300px;
  overflow: auto;  // 级联删除的树区域限制高度并滚动
}
```

---

## 八、关键实现细节

### 8.1 展开状态管理

`menuExpandMap` 是一个 `ref<Record<string, { row, treeNode, resolve }>>()`，键为 `menuId`。它的作用是：

- **记录已展开节点：** 当用户展开某个节点时，`getChildrenList` 被调用，`{ row, treeNode, resolve }` 被存入 map。
- **支持懒刷新：** CRUD 操作后，通过 `refreshLoadTree(parentId)` 重新调用该 `menuId` 的 resolve 函数，无需重新加载整棵树。
- **清理展开状态：** 当用户收起节点时，`expandMenuHandle` 将对应 `menuId` 的条目设为 `undefined`。

### 8.2 子节点数据管理

`menuChildrenListMap` 是一个 `ref<Record<string, MenuVO[]>>()`，键为 `parentId`，值为该父节点的直接子节点数组。数据来源于 `listMenu` 返回的扁平菜单数组按 `parentId` 分组。

### 8.3 顶层菜单识别

首次加载时，需要找出哪些菜单是"顶层"菜单（即直接在根节点下的菜单）。判断逻辑：

```typescript
const menuIdSet = new Set(res.data.map(m => m.menuId));
// parentId 不在当前数据集中的菜单即为顶层菜单
menuList.value = res.data.filter(menu => !menuIdSet.has(menu.parentId));
```

这比简单地 `parentId === 0` 更健壮，可以处理后端返回部分子树数据的场景。

### 8.4 TypeScript 类型约束

```typescript
interface MenuOptionsType {
  menuId: number;
  menuName: string;
  children: MenuOptionsType[] | undefined;
}

type MenuTagType = 'warning' | 'primary' | 'success' | 'danger';

// PageData 泛型（全局定义）
interface PageData<F, Q> {
  form: F;
  queryParams: Q;
  rules: FormRules;
}
```

### 8.5 响应式数据声明模式

页面使用 Vue 3 的 Composition API 模式组织数据：

```typescript
// 表单/查询参数使用 reactive + toRefs 模式
const data = reactive<PageData<MenuForm, MenuQuery>>({ form, queryParams, rules });
const { queryParams, form, rules } = toRefs(data);

// 弹窗状态使用 useDialogState hook
const { dialog, openDialog, closeDialog, setTitle } = useDialogState();

// 表格/树引用使用 Element Plus 类型
const menuTableRef = ref<ElTableInstance>();
const menuTreeRef = ref<ElTreeInstance>();
```

---

## 九、错误与边界情况处理

| 场景 | 处理方式 |
|------|----------|
| 菜单列表为空 | 表格显示"暂无数据" |
| 删除有子节点的菜单 | 后端拒绝并返回错误，前端展示错误信息，引导用户使用级联删除 |
| 级联删除未选择任何节点 | 前端 `modal.msgWarning('请选择要删除的菜单')` 拦截 |
| 表单提交时校验失败 | `<el-form>` validate 回调 `valid=false`，高亮错误字段 |
| 网络异常 | `request.ts` 响应拦截器统一处理，显示错误提示 |
| 图标值为 `#` 或空 | `isMenuIconVisible` 返回 false，不渲染图标 |

---

## 十、v6 与 v5 的差异

| 变更项 | v5 | v6 |
|--------|-----|-----|
| 组件结构 | Options API | Composition API (`<script setup>`) + Composables 拆分 |
| 类型系统 | 部分 any 类型 | 完整的 TypeScript 类型定义（MenuVO、MenuForm、MenuQuery 等接口） |
| 弹窗管理 | 手动管理 visible/loading | useDialogState + useLoading hooks 统一管理 |
| 搜索面板 | 内联样式控制 | useSearchToggle hook + SCSS mixin 统一布局 |
| 样式方案 | Tailwind CSS | UnoCSS (Wind3 preset) + SCSS |
| 代码检查 | ESLint + Prettier | oxlint + oxfmt |

---

## 十一、文件依赖关系图

```
src/views/system/menu/index.vue
├──▶ src/api/system/menu/index.ts
│    ├──▶ src/api/system/menu/types.ts
│    │    └──▶ src/enums/MenuTypeEnum.ts
│    └──▶ src/utils/request.ts (Axios instance)
│
├──▶ src/api/menu.ts
│    └──▶ src/utils/request.ts
│
├──▶ src/components/IconSelect/index.vue
├──▶ src/components/SvgIcon/index.vue
├──▶ src/components/DictTag/index.vue
├──▶ src/components/RightToolbar/index.vue
│
├──▶ src/hooks/async/useLoading.ts
├──▶ src/hooks/dialog/useDialogState.ts
├──▶ src/hooks/form/useSearchReset.ts
├──▶ src/hooks/form/useSearchToggle.ts
│
├──▶ src/utils/ruoyi.ts (handleTree)
├──▶ src/utils/dict.ts (useDict)
├──▶ src/plugins/modal.ts (modal)
│
└──▶ store/modules/permission.ts (generateRoutes)
     └──▶ menu 数据 → Vue Router 路由注册
```
