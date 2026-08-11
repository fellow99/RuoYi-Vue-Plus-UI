# 角色管理模块技术方案 (plan.md)

**模块编号：** 003-role
**版本：** 6.0.0
**最后更新：** 2026-08-10
**项目：** RuoYi-Vue-Plus-UI (plus-ui)

---

## 一、技术上下文

### 1.1 涉及的技术栈

| 技术 | 用途 |
|------|------|
| Vue 3.5 Composition API + `<script setup>` | 组件编写范式 |
| TypeScript | 类型定义与类型安全 |
| Element Plus 2.14 | UI 组件库（el-table, el-tree, el-dialog, el-form, el-tabs, el-checkbox 等） |
| Vue Router 5.2 | 页面路由（角色列表页 → 已授权用户页） |
| Pinia | 字典数据缓存（sys_normal_disable 字典） |
| Axios | HTTP API 调用 |
| @vueuse/core | useStorage 等组合式函数 |

### 1.2 源文件清单

```
src/views/system/role/
├── index.vue          # 角色列表主页面（1200 行）
├── authUser.vue       # 已授权用户页面（200 行）
└── selectUser.vue     # 选择用户弹窗组件（172 行）

src/api/system/role/
├── index.ts           # API 函数定义（160 行）
└── types.ts           # TypeScript 类型定义（52 行）
```

### 1.3 依赖的模块

| 依赖模块 | 用途 |
|----------|------|
| `@/api/system/menu` | `roleMenuTreeselect()`：获取角色关联的菜单树和已勾选权限 |
| `@/api/system/role` | 角色全部 API 函数 |
| `@/api/system/user/types` | `UserVO` 和 `UserQuery` 类型 |
| `@/enums/MenuTypeEnum` | 菜单类型枚举（M=目录, C=菜单, F=按钮） |
| `@/hooks/async/useLoading` | 统一 loading 状态管理 |
| `@/hooks/dialog/useDialogState` | 弹窗状态管理（visible, title, open/close） |
| `@/hooks/form/useDateRangeQuery` | 日期范围参数注入 |
| `@/hooks/form/useSearchReset` | 搜索重置逻辑 |
| `@/hooks/form/useSearchToggle` | 搜索区域折叠/展开 |
| `@/hooks/table/useTableSelection` | 表格多选状态管理 |
| `@/plugins/modal` | 确认弹窗（modal.confirm）和消息提示（modal.msgSuccess/msgError） |
| `@/plugins/tab` | 标签页管理（关闭当前标签页） |
| `@/utils/dict` | 字典数据获取（sys_normal_disable） |
| `@/utils/request` | 下载文件（download）和 Axios 实例 |
| `@/utils/ruoyi` | `parseTime()` 时间格式化 |
| `@/directive/permission` | `v-hasPermi` 按钮权限指令 |

---

## 二、架构设计

### 2.1 页面路由结构

```
/system/role                    → role/index.vue（角色列表主页面）
/system/role-auth/user/:roleId  → role/authUser.vue（已授权用户页面）
```

角色列表页通过 Vue Router 导航到已授权用户页：
```typescript
// index.vue: handleAuthUser()
const handleAuthUser = (row: Partial<RoleVO>) => {
  router.push('/system/role-auth/user/' + row.roleId);
};
```

已授权用户页通过 tab 插件关闭自身返回角色列表：
```typescript
// authUser.vue: handleClose()
const handleClose = () => {
  tab.closeOpenPage(obj);
};
```

### 2.2 组件树与数据流

```
index.vue（主页面）
│
├─ 搜索区域
│   ├── queryParams (reactive) ──▶ listRole(applyDateRange(queryParams))
│   │                                └── 返回 PageResult<RoleVO>
│   └── useDateRangeQuery ──▶ 拼接 params.beginTime / params.endTime
│
├─ 表格区域
│   ├── roleList (ref) ── 由 getList() 填充
│   ├── useTableSelection ──▶ ids, single（多选状态）
│   └── 操作按钮 ──▶ handleAdd / handleUpdate / handleDelete / handleDataScope / handleAuthUser
│
├─ 基础信息弹窗
│   ├── form (reactive) ──▶ addRole() / updateRole()
│   ├── useDialogState ──▶ dialog.visible, dialog.title
│   └── roleFormRef ──▶ el-form 验证
│
├─ 权限分配弹窗
│   ├── Tab: 菜单权限
│   │   ├── menuPermissionMeta (ref) ── 由 buildMenuPermissionMeta() 构建
│   │   ├── menuOptions (computed) ── 供 el-tree 渲染
│   │   ├── selectedMenuPermissionIds (ref) ── 菜单勾选状态
│   │   ├── selectedButtonPermissionIds (ref) ── 按钮勾选状态
│   │   ├── el-tree (menuRef) ── 菜单树渲染
│   │   └── 自定义渲染 slot ── 菜单名称 + 按钮 checkbox 列表
│   │
│   └── Tab: 数据权限
│       ├── form.dataScope ──▶ el-select 绑定
│       ├── deptOptions (ref) ── 由 deptTreeSelect() 填充
│       └── el-tree (deptRef) ── 部门树勾选
│
└── 分页
    └── pagination 组件 ──▶ queryParams.pageNum / pageSize

authUser.vue（已授权用户页）
│
├── 搜索区域 ──▶ queryParams ──▶ allocatedUserList()
├── 表格区域 ──▶ userList, handleSelectionChange
├── 选择用户弹窗（selectUser.vue 子组件）
│   └── unallocatedUserList() ──▶ 未分配用户列表
│   └── authUserSelectAll() ──▶ 批量分配
└── 取消授权 ──▶ authUserCancel / authUserCancelAll
```

---

## 三、关键实现细节

### 3.1 菜单权限树的构建与渲染

#### 3.1.1 数据结构转换

菜单权限树需要将后端返回的标准菜单树（`MenuTreeOption[]`）转换为带按钮权限信息的权限树（`RoleMenuPermissionOption[]`）。转换过程由 `buildMenuPermissionMeta()` 和 `buildRoleMenuPermissionOptions()` 函数完成。

**类型扩展：**
```typescript
interface RoleMenuPermissionOption extends MenuTreeOption {
  buttonPermissions: RoleMenuButtonOption[];
  disabled?: boolean;
  children?: RoleMenuPermissionOption[];
}

interface RoleMenuPermissionMeta {
  treeOptions: RoleMenuPermissionOption[];   // 供 el-tree 渲染的树数据
  buttonIds: Set<string>;                    // 所有按钮权限 ID 集合
  disabledButtonIds: Set<string>;            // 禁用的按钮权限 ID 集合
  buttonParentMap: Map<string, string>;      // 按钮 ID → 所属菜单 ID 映射
  menuAncestorMap: Map<string, Array<string|number>>;  // 菜单 ID → 祖先菜单 ID 数组
  menuButtonIdsMap: Map<string, Array<string|number>>; // 菜单 ID → 其下所有按钮 ID 数组
}
```

**构建流程：**

1. 遍历菜单树，对每个菜单节点：
   - 过滤掉按钮类型（F）的一级节点（它们作为按钮显示在父菜单下方）
   - 收集该菜单下所有 `menuType === 'F'` 的子节点作为 `buttonPermissions`
   - 标记禁用状态：当菜单状态为停用（`status === '1'`）或上级目录停用时，节点及其子按钮均标记为 `disabled: true`
2. 递归处理 children
3. 构建元数据映射（`buttonParentMap`, `menuAncestorMap`, `menuButtonIdsMap`）

**禁用传播规则：**
```
目录(M)停用 → 该目录下所有子菜单和子按钮均停用
菜单(C)停用 → 该菜单本身和其下按钮停用，但子菜单不受影响
按钮(F)停用 → 仅该按钮停用
```

#### 3.1.2 自定义树节点渲染

菜单权限树使用 Element Plus `el-tree` 的 `#default` slot 实现自定义渲染，将每个节点展示为两列布局：

```
┌──────────────────────────────────────────────────────┐
│ 节点行 (menu-tree-node-row)                          │
│ ┌───────────────────┐ ┌───────────────────────────┐  │
│ │ 菜单名称列         │ │ 按钮权限 checkbox 列表     │  │
│ │ (固定宽度 220px)   │ │ (flex:1, 自动换行)        │  │
│ │                   │ │ ☑ 新增  ☑ 修改  ☐ 删除   │  │
│ │ ☐ 系统管理 [隐藏]  │ │ ☐ 导出                    │  │
│ │     (缩进 18px)   │ │                           │  │
│ └───────────────────┘ └───────────────────────────┘  │
└──────────────────────────────────────────────────────┘
```

**缩进实现：** 通过 `getMenuNodeLabelStyle(level)` 返回 `paddingLeft: Math.max(0, level - 1) * 18px`，基于 `node.level` 属性动态计算。

**状态指示：**
- 隐藏菜单：`visible === '1'` 时显示 `Hide` 图标，文字变灰
- 停用菜单/按钮：显示 `CircleCloseFilled` 图标，文字变红

#### 3.1.3 勾选状态管理

系统使用三套独立的状态来管理权限：

| 状态 | 说明 |
|------|------|
| `selectedMenuPermissionIds` | 用户手动勾选的菜单节点 ID（不含按钮 ID） |
| `selectedButtonPermissionIds` | 用户手动勾选的按钮权限 ID |
| el-tree 内部 checked/half-checked 状态 | 由 Element Plus el-tree 组件自身管理 |

**勾选逻辑流程（handleMenuTreeCheck）：**

```
用户勾选/取消菜单节点
  │
  ├─ 比较前后菜单勾选状态差异（previousEffectiveMenuIds vs currentMenuIds）
  ├─ 更新 selectedMenuPermissionIds（合并新增 + 移除取消）
  ├─ 调用 syncButtonPermissionStateFromTree()
  │   ├─ 检测新增勾选的菜单节点 → 自动勾选其下所有按钮权限
  │   ├─ 检测已取消勾选的菜单节点 → 自动取消其下所有按钮权限
  │   └─ 更新 lastCheckedMenuKeys（防抖基准）
  └─ 调用 updateMenuCheckAllState()
      └─ 判断是否所有菜单和按钮均已勾选 → 更新 menuNodeAll 状态
```

**按钮权限变化逻辑（handleButtonPermissionChange）：**
- 选中按钮 → 加入 selectedButtonPermissionIds → 刷新树勾选状态（保证按钮所属菜单及其祖先节点显示为勾选/半选状态）
- 取消按钮 → 从 selectedButtonPermissionIds 移除 → 刷新树勾选状态

**严格模式（父子联动关闭）特殊处理：**
- `form.menuCheckStrictly = true`（即 `check-strictly = false`，父子联动开启）：按钮权限随菜单自动勾选/取消
- `form.menuCheckStrictly = false`（即 `check-strictly = true`，父子联动关闭）：按钮权限独立于菜单，但勾选按钮时仍需同步菜单树的视觉状态

名称约定说明：`menuCheckStrictly` 的语义与 `el-tree` 的 `check-strictly` 相反：
- `menuCheckStrictly === true` → 父子联动模式（`check-strictly: false`）
- `menuCheckStrictly === false` → 严格模式（`check-strictly: true`）

#### 3.1.4 权限 ID 归一化

由于后端返回的 ID 可能是 `number` 或 `string` 类型，系统通过 `normalizePermissionIds()` 使用 `Map<string, string|number>` 进行去重归一化，确保同一个 ID 不会因类型不同被重复计算。

### 3.2 数据权限范围的交互

#### 3.2.1 选项定义

```typescript
const dataScopeOptions = ref([
  { value: '1', label: '全部数据权限' },
  { value: '2', label: '自定数据权限' },
  { value: '3', label: '本部门数据权限' },
  { value: '4', label: '本部门及以下数据权限' },
  { value: '5', label: '仅本人数据权限' },
  { value: '6', label: '部门及以下或本人数据权限' }
]);
```

#### 3.2.2 部门树联动

- 数据范围下拉框选择变化时触发 `dataScopeSelectChange()`
- 选择非"自定数据权限"（`value !== '2'`）时自动清空部门树勾选
- 部门树仅在选择"自定数据权限"时渲染（`v-show="form.dataScope === '2'"`）
- 部门树复用与菜单权限树相同的控制模式：展开/折叠、全选/全不选、父子联动

#### 3.2.3 权限提交

`submitDataScope()` 统一提交菜单权限和数据权限：
```typescript
const submitDataScope = async () => {
  syncFormMenuPermissionIds();        // 同步菜单勾选到 form.menuIds
  form.value.deptIds = getDeptAllCheckedKeys();  // 同步部门勾选
  await updateRolePermission(form.value);        // 调用权限修改接口
};
```

### 3.3 用户分配机制

#### 3.3.1 页面跳转模式

从角色列表点击"分配用户"按钮 → 通过 `router.push()` 导航到 `/system/role-auth/user/:roleId`。
这使用 Vue Router 的参数传递，`authUser.vue` 通过 `route.params.roleId` 获取角色 ID。

#### 3.3.2 selectUser.vue 组件通信

`selectUser.vue` 是一个可复用的子组件，通过 props 和 emits 与父组件 `authUser.vue` 通信：

```typescript
// 父组件 (authUser.vue)
<select-user ref="selectRef" :role-id="queryParams.roleId" @ok="handleQuery" />

// 打开弹窗
const openSelectUser = () => { selectRef.value?.show(); };

// 子组件 (selectUser.vue)
const props = defineProps({ roleId: { type: [Number, String], required: true } });
const emit = defineEmits(['ok']);
defineExpose({ show });  // 暴露 show() 方法
```

#### 3.3.3 用户分配 API 调用

```
已授权用户列表    → allocatedUserList(query)     → GET  /system/role/authUser/allocatedList
未分配用户列表    → unallocatedUserList(query)    → GET  /system/role/authUser/unallocatedList
单个取消授权      → authUserCancel(data)          → PUT  /system/role/authUser/cancel
批量取消授权      → authUserCancelAll(params)      → PUT  /system/role/authUser/cancelAll
批量分配用户      → authUserSelectAll(params)      → PUT  /system/role/authUser/selectAll
```

### 3.4 基础信息弹窗与权限弹窗的分离设计

角色管理将"基础信息修改"和"权限分配"分离为两个独立弹窗：

| 弹窗 | 触发按钮 | 提交接口 | 管理内容 |
|------|----------|----------|----------|
| `dialog`（基础信息弹窗） | 新增/修改 | `addRole()` / `updateRole()` | 角色名称、权限字符、显示顺序、状态、备注 |
| `openDataScope`（权限分配弹窗） | 分配权限 | `updateRolePermission()` | 菜单权限、数据权限范围、自定义部门 |

**关键设计要点：**
- 修改角色基础信息时，通过 `getRoleMenuTreeselect(roleId)` 预先获取并填充 `form.menuIds`，避免保存基础信息时覆盖已有的菜单权限。
- 权限分配弹窗（`handleDataScope`）是独立的操作入口，加载时会重新获取菜单树、部门树和已有的勾选状态。

### 3.5 表单验证

```typescript
const rules = {
  roleName: [{ required: true, message: '角色名称不能为空', trigger: 'blur' }],
  roleKey: [{ required: true, message: '权限字符不能为空', trigger: 'blur' }],
  roleSort: [{ required: true, message: '角色顺序不能为空', trigger: 'blur' }]
};
```

### 3.6 状态切换的特殊处理

角色状态切换使用 `el-switch` 组件，`active-value="0"`（启用），`inactive-value="1"`（停用）。切换时：
1. 弹出确认对话框
2. 确认后调用 `changeRoleStatus(roleId, status)`
3. 失败时回滚 switch 状态（前端乐观更新 + 失败回滚模式）

```typescript
const handleStatusChange = async (row: Partial<RoleVO>) => {
  const text = row.status === '0' ? '启用' : '停用';
  try {
    await modal.confirm('确认要"' + text + '""' + row.roleName + '"角色吗?');
    await changeRoleStatus(row.roleId, row.status);
    modal.msgSuccess(text + '成功');
  } catch {
    row.status = row.status === '0' ? '1' : '0';  // 回滚
  }
};
```

---

## 四、API 接口清单

### 4.1 角色管理接口

| 函数 | 方法 | URL | 说明 |
|------|------|-----|------|
| `listRole` | GET | `/system/role/list` | 分页查询角色列表 |
| `optionSelect` | GET | `/system/role/optionselect?roleIds=` | 通过 roleId 数组查询角色（用于下拉选项） |
| `getRole` | GET | `/system/role/{roleId}` | 查询角色详细信息 |
| `addRole` | POST | `/system/role` | 新增角色（含菜单权限） |
| `updateRole` | PUT | `/system/role` | 修改角色基础信息 |
| `updateRolePermission` | PUT | `/system/role/permission` | 修改角色权限（菜单权限 + 数据权限） |
| `changeRoleStatus` | PUT | `/system/role/changeStatus` | 修改角色状态 |
| `delRole` | DELETE | `/system/role/{roleId}` | 删除角色（支持单个和批量） |

### 4.2 用户分配接口

| 函数 | 方法 | URL | 说明 |
|------|------|-----|------|
| `allocatedUserList` | GET | `/system/role/authUser/allocatedList` | 查询角色已授权用户列表 |
| `unallocatedUserList` | GET | `/system/role/authUser/unallocatedList` | 查询角色未授权用户列表 |
| `authUserCancel` | PUT | `/system/role/authUser/cancel` | 取消单个用户授权 |
| `authUserCancelAll` | PUT | `/system/role/authUser/cancelAll` | 批量取消用户授权 |
| `authUserSelectAll` | PUT | `/system/role/authUser/selectAll` | 批量授权用户 |

### 4.3 树数据接口

| 函数 | 方法 | URL | 说明 |
|------|------|-----|------|
| `roleMenuTreeselect` | GET | `/system/menu/roleMenuTreeselect/{roleId}` | 获取角色菜单树及已勾选权限 |
| `deptTreeSelect` | GET | `/system/role/deptTree/{roleId}` | 获取角色部门树及已勾选部门 |

### 4.4 导出接口

导出通过 `@/utils/request` 的 `download` 函数直接调用：
```typescript
requestDownload('system/role/export', { ...queryParams.value }, `role_${timestamp}.xlsx`);
```

---

## 五、Hooks 使用记录

| Hook | 来源 | 用途 | 返回值 |
|------|------|------|--------|
| `useLoading` | `@/hooks/async/useLoading` | 统一 loading 状态 | `loading` (ref), `withLoading` (fn) |
| `useDialogState` | `@/hooks/dialog/useDialogState` | 弹窗状态管理 | `dialog` (reactive), `openDialog`, `closeDialog`, `setTitle` |
| `useDateRangeQuery` | `@/hooks/form/useDateRangeQuery` | 日期范围注入 | `dateRange` (ref), `applyDateRange`, `resetDateRange` |
| `useSearchReset` | `@/hooks/form/useSearchReset` | 搜索重置逻辑 | `resetQuery` (fn) |
| `useSearchToggle` | `@/hooks/form/useSearchToggle` | 搜索折叠/展开 | `showSearch` (ref) |
| `useTableSelection` | `@/hooks/table/useTableSelection` | 表格多选 | `ids` (ref), `single` (computed), `handleSelectionChange` |
| `useDict` | `@/utils/dict` | 字典数据 | 字典对象（通过 `toRefs` 解构） |

---

## 六、样式组织

### 6.1 样式架构

角色管理页面使用 SCSS + UnoCSS 组合方案：
- **页面壳样式**：通过 `@include pageShell.table-crud-page` 混入引入统一的表格 CRUD 页面样式
- **弹窗表单**：自定义 `.dialog-grid-form` 类，设置表单项间距和输入框全宽
- **权限弹窗**：`.permission-dialog-form` 类，定义 CSS 自定义属性（`--menu-name-col-width`、`--menu-tree-leading-offset`）控制菜单树列宽和对齐

### 6.2 响应式断点

```scss
@media (max-width: 900px) {
  --menu-name-col-width: 160px;  // 窄屏幕缩小菜单名称列宽度
}
```

---

## 七、超级管理员角色保护

超级管理员角色的 roleId 为固定值 `1761300000000000001`。前端在所有操作按钮渲染时检查此值：

```html
<!-- 列表操作列按钮保护 -->
<el-tooltip v-if="scope.row.roleId !== 1761300000000000001" content="修改" placement="top">
  <el-button ... @click="handleUpdate(scope.row)"></el-button>
</el-tooltip>
```

受保护的操作：修改、删除、分配权限、分配用户（工具栏的新增、删除、导出按钮不受此限制，因为操作的是选中项而非当前行）。

---

**文档维护者：** RuoYi-Vue-Plus 开发团队
**对应 spec：** `specs/003-role/spec.md`
**对应 test-cases：** `specs/003-role/test-cases.md`
