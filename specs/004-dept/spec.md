# 004-部门管理 - 功能规格

**模块编号：** 004  
**模块名称：** 部门管理 (Department Management)  
**版本：** 5.5.3 (plus-ui)  
**最后更新：** 2026-03-17

---

## 一、功能概述

部门管理用于管理企业的组织机构树形结构，支持多层级部门管理。

### 1.1 核心功能

- **部门 CRUD**：新增、查询、修改、删除部门
- **树形展示**：树形表格展示部门层级
- **部门排序**：支持自定义排序
- **负责人管理**：设置部门负责人
- **状态管理**：启用/停用部门

### 1.2 业务规则

1. **部门名称唯一性**：同级部门名称不能重复
2. **父部门校验**：不能选择自己作为上级部门
3. **子部门检查**：有子部门时不允许删除
4. **逻辑删除**：采用逻辑删除

---

## 二、功能详细设计

### 2.1 部门列表查询

**查询条件：** 部门名称、类别编码、状态

**列表字段：** 部门名称、类别编码、排序、状态、创建时间

**权限标识：** `system:dept:list`

### 2.2 新增部门

**必填字段：** 上级部门、部门名称、显示排序

**可选字段：** 类别编码、负责人、联系电话、邮箱、状态、备注

**权限标识：** `system:dept:add`

### 2.3 修改部门

**可修改字段：** 所有字段

**权限标识：** `system:dept:edit`

### 2.4 删除部门

**业务规则：** 有子部门或关联用户时不允许删除

**权限标识：** `system:dept:remove`

---

## 三、权限设计

| 权限标识 | 说明 |
|---------|------|
| `system:dept:list` | 部门查询 |
| `system:dept:query` | 部门详情 |
| `system:dept:add` | 部门新增 |
| `system:dept:edit` | 部门修改 |
| `system:dept:remove` | 部门删除 |

---

## 四、关联模块

| 模块 | 关系 |
|------|------|
| 002-user | 用户归属部门 |
| 003-role | 角色数据权限 |

---

## 五、技术实现

### 5.1 核心组件

| 组件 | 位置 |
|------|------|
| DeptList | `src/views/system/dept/index.vue` |
| DeptAPI | `src/api/system/dept/index.ts` |
| DeptTypes | `src/api/system/dept/types.ts` |

### 5.2 树形表格

```vue
<el-table
  row-key="deptId"
  :tree-props="{ children: 'children', hasChildren: 'hasChildren' }"
  :default-expand-all="isExpandAll"
>
```
