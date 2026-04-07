# 006-菜单管理 - 数据模型

**模块编号：** 006  
**版本：** 5.5.3 (plus-ui)

---

## 一、核心数据表

### 1.1 菜单表 (sys_menu)

| 字段名 | 类型 | 说明 |
|--------|------|------|
| menu_id | BIGINT | 主键 ID |
| tenant_id | VARCHAR | 租户 ID |
| parent_id | BIGINT | 父菜单 ID |
| ancestors | VARCHAR | 祖级列表 |
| menu_name | VARCHAR | 菜单名称 |
| menu_type | CHAR | 菜单类型（M/C/F） |
| icon | VARCHAR | 菜单图标 |
| order_num | INT | 显示顺序 |
| path | VARCHAR | 路由地址 |
| component | VARCHAR | 组件路径 |
| query_param | VARCHAR | 路由参数 |
| is_frame | CHAR | 是否外链（0 是 1 否） |
| perms | VARCHAR | 权限标识 |
| status | CHAR | 状态 |
| del_flag | CHAR | 删除标志 |

---

## 二、前端类型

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
```

---

## 三、菜单类型说明

| 类型 | 值 | 说明 | 必填字段 |
|------|---|------|---------|
| 目录 | M | 一级导航目录 | 名称、图标、路由地址 |
| 菜单 | C | 具体功能页面 | 名称、图标、路由地址、组件路径 |
| 按钮 | F | 页面操作按钮 | 名称、权限标识 |

---

## 四、字段验证

```typescript
const rules = {
  menuName: [{ required: true, message: '菜单名称不能为空', trigger: 'blur' }],
  menuType: [{ required: true, message: '菜单类型不能为空', trigger: 'change' }],
  orderNum: [{ required: true, message: '显示排序不能为空', trigger: 'blur' }],
  path: [{ required: true, message: '路由地址不能为空', trigger: 'blur' }],
  component: [{ required: true, message: '组件路径不能为空', trigger: 'blur' }],
  perms: [{ required: true, message: '权限标识不能为空', trigger: 'blur' }]
};
```
