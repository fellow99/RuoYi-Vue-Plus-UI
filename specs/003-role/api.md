# 003-角色管理 - API 清单

**模块编号：** 003  
**版本：** 5.5.3 (plus-ui)

---

## 一、角色管理接口

### 1.1 查询角色列表

**接口：** `GET /system/role/list`

**参数：** roleName, roleKey, status, pageNum, pageSize

**前端调用：**
```typescript
import { listRole } from '@/api/system/role';
const res = await listRole({ pageNum: 1, pageSize: 10 });
```

### 1.2 获取角色详情

**接口：** `GET /system/role/{roleId}`

### 1.3 新增角色

**接口：** `POST /system/role`

**参数：**
```typescript
interface RoleForm {
  roleName: string;
  roleKey: string;
  roleSort: number;
  status: string;
  menuIds: (string | number)[];
  remark: string;
}
```

### 1.4 修改角色

**接口：** `PUT /system/role`

### 1.5 删除角色

**接口：** `DELETE /system/role/{roleIds}`

### 1.6 修改角色状态

**接口：** `PUT /system/role/changeStatus`

### 1.7 数据权限配置

**接口：** `PUT /system/role/dataScope`

**参数：**
```typescript
{
  roleId: number;
  dataScope: string;
  deptIds: number[];  // 自定义数据权限时使用
}
```

### 1.8 查询角色已授权用户列表

**接口：** `GET /system/role/authUser/allocatedList`

### 1.9 查询角色未授权用户列表

**接口：** `GET /system/role/authUser/unallocatedList`

### 1.10 取消用户授权

**接口：** `PUT /system/role/authUser/cancel`

### 1.11 批量取消授权

**接口：** `PUT /system/role/authUser/cancelAll`

### 1.12 授权用户选择

**接口：** `PUT /system/role/authUser/selectAll`

### 1.13 查询部门树

**接口：** `GET /system/role/deptTree/{roleId}`

---

## 二、类型定义

```typescript
export interface RoleVO extends BaseEntity {
  roleId: number | string;
  roleName: string;
  roleKey: string;
  roleSort: number;
  status: string;
  remark: string;
}

export interface RoleForm {
  roleId?: number | string;
  roleName: string;
  roleKey: string;
  roleSort: number;
  status: string;
  menuIds: (string | number)[];
  remark: string;
  dataScope?: string;
  deptIds?: (string | number)[];
}

export interface RoleQuery extends PageQuery {
  roleName?: string;
  roleKey?: string;
  status?: string;
}
```
