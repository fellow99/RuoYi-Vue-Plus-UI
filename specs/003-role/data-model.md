# 003-角色管理 - 数据模型

**模块编号：** 003  
**版本：** 5.5.3 (plus-ui)

---

## 一、核心数据表

### 1.1 角色表 (sys_role)

| 字段名 | 类型 | 说明 |
|--------|------|------|
| role_id | BIGINT | 主键 ID |
| tenant_id | VARCHAR | 租户 ID |
| role_name | VARCHAR | 角色名称 |
| role_key | VARCHAR | 权限字符 |
| role_sort | INT | 显示顺序 |
| data_scope | CHAR | 数据范围 |
| status | CHAR | 状态 |
| del_flag | CHAR | 删除标志 |

### 1.2 角色菜单关联表 (sys_role_menu)

| 字段名 | 类型 | 说明 |
|--------|------|------|
| role_id | BIGINT | 角色 ID |
| menu_id | BIGINT | 菜单 ID |

### 1.3 角色部门关联表 (sys_role_dept)

| 字段名 | 类型 | 说明 |
|--------|------|------|
| role_id | BIGINT | 角色 ID |
| dept_id | BIGINT | 部门 ID |

---

## 二、前端类型

```typescript
export interface RoleVO extends BaseEntity {
  roleId: number | string;
  roleName: string;
  roleKey: string;
  roleSort: number;
  dataScope: string;
  status: string;
  remark: string;
  menuIds: (string | number)[];
  deptIds: (string | number)[];
}

export interface RoleForm {
  roleId?: number | string;
  roleName: string;
  roleKey: string;
  roleSort: number;
  dataScope?: string;
  status: string;
  menuIds: (string | number)[];
  deptIds?: (string | number)[];
  remark: string;
}
```

---

## 三、数据范围

| 值 | 说明 |
|----|------|
| 1 | 全部数据权限 |
| 2 | 自定义数据权限 |
| 3 | 本部门数据权限 |
| 4 | 本部门及以下数据权限 |
| 5 | 仅本人数据权限 |
