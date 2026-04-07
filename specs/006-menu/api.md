# 006-菜单管理 - API 清单

**模块编号：** 006  
**版本：** 5.5.3 (plus-ui)

---

## 一、菜单管理接口

### 1.1 查询菜单列表

**接口：** `GET /system/menu/list`

**参数：** menuName, status

**前端调用：**
```typescript
import { listMenu } from '@/api/system/menu';
const res = await listMenu({ menuName: '用户' });
```

### 1.2 获取菜单详情

**接口：** `GET /system/menu/{menuId}`

### 1.3 新增菜单

**接口：** `POST /system/menu`

**参数：**
```typescript
interface MenuForm {
  parentId: number | string;
  menuName: string;
  menuType: 'M' | 'C' | 'F';
  icon?: string;
  orderNum: number;
  path?: string;
  component?: string;
  queryParam?: string;
  isFrame?: '0' | '1';
  perms?: string;
  status: string;
}
```

### 1.4 修改菜单

**接口：** `PUT /system/menu`

### 1.5 删除菜单

**接口：** `DELETE /system/menu/{menuId}`

### 1.6 级联删除菜单

**接口：** `DELETE /system/menu/cascade/{menuIds}`

### 1.7 查询菜单下拉树结构

**接口：** `GET /system/menu/treeselect`

### 1.8 查询角色菜单树

**接口：** `GET /system/menu/roleMenuTreeselect/{roleId}`

### 1.9 查询租户套餐菜单树

**接口：** `GET /system/menu/tenantPackageMenuTreeselect/{packageId}`

---

## 二、类型定义

```typescript
export interface MenuVO extends BaseEntity {
  menuId: number | string;
  parentId: number | string;
  menuName: string;
  menuType: 'M' | 'C' | 'F';
  icon: string;
  orderNum: number;
  path: string;
  component: string;
  queryParam: string;
  isFrame: '0' | '1';
  perms: string;
  status: string;
  children?: MenuVO[];
}

export interface MenuForm {
  menuId?: number | string;
  parentId?: number | string;
  menuName: string;
  menuType: 'M' | 'C' | 'F';
  icon?: string;
  orderNum: number;
  path?: string;
  component?: string;
  queryParam?: string;
  isFrame?: '0' | '1';
  perms?: string;
  status: string;
}

export interface MenuQuery {
  menuName?: string;
  status?: string;
}

export interface MenuTreeOption {
  menuId: number | string;
  menuName: string;
  children?: MenuTreeOption[];
}
```
