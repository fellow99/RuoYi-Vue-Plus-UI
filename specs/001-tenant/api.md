# 001-租户管理 - API 清单

**模块编号：** 001  
**模块名称：** 租户管理  
**版本：** 5.5.3 (plus-ui)  
**最后更新：** 2026-03-17

---

## 一、租户管理接口

### 1.1 查询租户列表

**接口地址：** `GET /system/tenant/list`

**权限标识：** `system:tenant:list`  
**角色要求：** `superadmin`

**请求参数：**

| 参数名 | 类型 | 必填 | 说明 |
|-------|------|------|------|
| tenantId | String | 否 | 租户 ID |
| companyName | String | 否 | 企业名称（模糊） |
| contactUserName | String | 否 | 联系人姓名（模糊） |
| contactPhone | String | 否 | 联系电话（模糊） |
| pageNum | Integer | 否 | 页码，默认 1 |
| pageSize | Integer | 否 | 每页数量，默认 10 |

**响应参数：**

```typescript
interface TenantVO {
  id: number | string;
  tenantId: number | string;
  username: string;
  contactUserName: string;
  contactPhone: string;
  companyName: string;
  licenseNumber: string;
  address: string;
  domain: string;
  intro: string;
  remark: string;
  packageId: string | number;
  expireTime: string;
  accountCount: number;
  status: string;
}
```

**前端调用：**

```typescript
import { listTenant } from '@/api/system/tenant';

const res = await listTenant({
  pageNum: 1,
  pageSize: 10,
  tenantId: '000001',
  companyName: '示例企业'
});
```

---

### 1.2 获取租户详情

**接口地址：** `GET /system/tenant/{id}`

**权限标识：** `system:tenant:query`  
**角色要求：** `superadmin`

**路径参数：**

| 参数名 | 类型 | 必填 | 说明 |
|-------|------|------|------|
| id | Long | 是 | 租户主键 ID |

**前端调用：**

```typescript
import { getTenant } from '@/api/system/tenant';

const res = await getTenant(1);
```

---

### 1.3 新增租户

**接口地址：** `POST /system/tenant`

**权限标识：** `system:tenant:add`  
**角色要求：** `superadmin`

**请求参数：**

```typescript
interface TenantForm {
  id?: number | string;
  tenantId?: number | string;
  username: string;           // 管理员账号
  password: string;           // 管理员密码（加密传输）
  contactUserName: string;
  contactPhone: string;
  companyName: string;
  licenseNumber: string;
  domain: string;
  address: string;
  intro: string;
  remark: string;
  packageId: string | number;
  expireTime: string;
  accountCount: number;
  status: string;
}
```

**请求头：**
```typescript
headers: {
  isEncrypt: true,      // 密码加密传输
  repeatSubmit: false   // 防止重复提交
}
```

**前端调用：**

```typescript
import { addTenant } from '@/api/system/tenant';

await addTenant({
  username: 'admin',
  password: 'admin123',
  contactUserName: '张三',
  contactPhone: '13800138000',
  companyName: '示例企业',
  packageId: 1,
  expireTime: '2026-12-31 23:59:59'
});
```

---

### 1.4 修改租户

**接口地址：** `PUT /system/tenant`

**权限标识：** `system:tenant:edit`  
**角色要求：** `superadmin`

**请求参数：** 同新增租户（username、password 除外）

**前端调用：**

```typescript
import { updateTenant } from '@/api/system/tenant';

await updateTenant({
  id: 1,
  tenantId: '000001',
  contactUserName: '李四',
  contactPhone: '13900139000',
  packageId: 2,
  expireTime: '2027-12-31 23:59:59'
});
```

---

### 1.5 修改租户状态

**接口地址：** `PUT /system/tenant/changeStatus`

**权限标识：** `system:tenant:edit`  
**角色要求：** `superadmin`

**请求参数：**

```typescript
{
  id: number | string;
  tenantId: number | string;
  status: '0' | '1';  // 0-正常，1-停用
}
```

**前端调用：**

```typescript
import { changeTenantStatus } from '@/api/system/tenant';

await changeTenantStatus(1, '000001', '1');
```

---

### 1.6 删除租户

**接口地址：** `DELETE /system/tenant/{ids}`

**权限标识：** `system:tenant:remove`  
**角色要求：** `superadmin`

**路径参数：**

| 参数名 | 类型 | 必填 | 说明 |
|-------|------|------|------|
| ids | Long[] | 是 | 租户主键 ID 数组 |

**前端调用：**

```typescript
import { delTenant } from '@/api/system/tenant';

await delTenant([1, 2, 3]);
// 或
await delTenant(1);
```

---

### 1.7 导出租户

**接口地址：** `POST /system/tenant/export`

**权限标识：** `system:tenant:export`  
**角色要求：** `superadmin`

**请求参数：** 同查询列表

**响应：** Excel 文件

**前端调用：**

```typescript
proxy?.download(
  'system/tenant/export',
  {
    tenantId: '000001',
    companyName: '示例企业'
  },
  `tenant_${new Date().getTime()}.xlsx`
);
```

---

### 1.8 动态切换租户

**接口地址：** `GET /system/tenant/dynamic/{tenantId}`

**权限标识：** 无（仅超级管理员）  
**角色要求：** `superadmin`

**路径参数：**

| 参数名 | 类型 | 必填 | 说明 |
|-------|------|------|------|
| tenantId | String | 是 | 目标租户 ID |

**前端调用：**

```typescript
import { dynamicTenant } from '@/api/system/tenant';

await dynamicTenant('000001');
```

---

### 1.9 清除动态租户

**接口地址：** `GET /system/tenant/dynamic/clear`

**权限标识：** 无（仅超级管理员）  
**角色要求：** `superadmin`

**前端调用：**

```typescript
import { dynamicClear } from '@/api/system/tenant';

await dynamicClear();
```

---

### 1.10 同步租户套餐

**接口地址：** `GET /system/tenant/syncTenantPackage`

**权限标识：** `system:tenant:edit`  
**角色要求：** `superadmin`

**请求参数：**

| 参数名 | 类型 | 必填 | 说明 |
|-------|------|------|------|
| tenantId | String | 是 | 租户 ID |
| packageId | String | 是 | 套餐 ID |

**前端调用：**

```typescript
import { syncTenantPackage } from '@/api/system/tenant';

await syncTenantPackage('000001', 1);
```

---

### 1.11 同步租户字典

**接口地址：** `GET /system/tenant/syncTenantDict`

**权限标识：** 无（仅超级管理员）  
**角色要求：** `superadmin`

**前端调用：**

```typescript
import { syncTenantDict } from '@/api/system/tenant';

await syncTenantDict();
```

---

### 1.12 同步租户参数

**接口地址：** `GET /system/tenant/syncTenantConfig`

**权限标识：** 无（仅超级管理员）  
**角色要求：** `superadmin`

**前端调用：**

```typescript
import { syncTenantConfig } from '@/api/system/tenant';

await syncTenantConfig();
```

---

## 二、租户套餐管理接口

### 2.1 查询套餐列表

**接口地址：** `GET /system/tenant/package/list`

**权限标识：** `system:tenantPackage:list`  
**角色要求：** `superadmin`

**请求参数：**

| 参数名 | 类型 | 必填 | 说明 |
|-------|------|------|------|
| name | String | 否 | 套餐名称（模糊） |
| status | String | 否 | 状态（0-正常 / 1-停用） |
| pageNum | Integer | 否 | 页码，默认 1 |
| pageSize | Integer | 否 | 每页数量，默认 10 |

**响应参数：**

```typescript
interface TenantPkgVO {
  packageId: number | string;
  packageName: string;
  status: string;
}
```

**前端调用：**

```typescript
import { listTenantPackage } from '@/api/system/tenantPackage';

const res = await listTenantPackage({
  pageNum: 1,
  pageSize: 10
});
```

---

### 2.2 查询套餐下拉列表

**接口地址：** `GET /system/tenant/package/selectList`

**权限标识：** `system:tenantPackage:list`  
**角色要求：** `superadmin`

**响应参数：**

```typescript
interface TenantPkgVO {
  packageId: number | string;
  packageName: string;
}
```

**前端调用：**

```typescript
import { selectTenantPackage } from '@/api/system/tenantPackage';

const res = await selectTenantPackage();
packageList.value = res.data;
```

---

### 2.3 获取套餐详情

**接口地址：** `GET /system/tenant/package/{packageId}`

**权限标识：** `system:tenantPackage:query`  
**角色要求：** `superadmin`

**路径参数：**

| 参数名 | 类型 | 必填 | 说明 |
|-------|------|------|------|
| packageId | Long | 是 | 套餐主键 ID |

**前端调用：**

```typescript
import { getTenantPackage } from '@/api/system/tenantPackage';

const res = await getTenantPackage(1);
```

---

### 2.4 新增套餐

**接口地址：** `POST /system/tenant/package`

**权限标识：** `system:tenantPackage:add`  
**角色要求：** `superadmin`

**请求参数：**

```typescript
interface TenantPackageForm {
  name: string;           // 套餐名称（2-30 字符）
  menuIds: number[];      // 菜单 ID 数组
  status: string;         // 0-正常 / 1-停用
  remark: string;         // 备注
}
```

**前端调用：**

```typescript
import { addTenantPackage } from '@/api/system/tenantPackage';

await addTenantPackage({
  name: '高级版',
  menuIds: [1, 2, 3, 4, 5],
  status: '0',
  remark: '高级功能套餐'
});
```

---

### 2.5 修改套餐

**接口地址：** `PUT /system/tenant/package`

**权限标识：** `system:tenantPackage:edit`  
**角色要求：** `superadmin`

**请求参数：** 同新增套餐

**前端调用：**

```typescript
import { updateTenantPackage } from '@/api/system/tenantPackage';

await updateTenantPackage({
  packageId: 1,
  name: '高级版',
  menuIds: [1, 2, 3, 4, 5, 6, 7],
  status: '0',
  remark: '更新备注'
});
```

---

### 2.6 修改套餐状态

**接口地址：** `PUT /system/tenant/package/changeStatus`

**权限标识：** `system:tenantPackage:edit`  
**角色要求：** `superadmin`

**请求参数：**

```typescript
{
  packageId: number | string;
  status: '0' | '1';
}
```

**前端调用：**

```typescript
import { changeTenantPackageStatus } from '@/api/system/tenantPackage';

await changeTenantPackageStatus(1, '1');
```

---

### 2.7 删除套餐

**接口地址：** `DELETE /system/tenant/package/{packageIds}`

**权限标识：** `system:tenantPackage:remove`  
**角色要求：** `superadmin`

**路径参数：**

| 参数名 | 类型 | 必填 | 说明 |
|-------|------|------|------|
| packageIds | Long[] | 是 | 套餐主键 ID 数组 |

**前端调用：**

```typescript
import { delTenantPackage } from '@/api/system/tenantPackage';

await delTenantPackage([1, 2, 3]);
```

---

## 三、错误码说明

### 3.1 HTTP 状态码

| 状态码 | 说明 |
|-------|------|
| 200 | 请求成功 |
| 400 | 请求参数错误 |
| 401 | 未授权 |
| 403 | 权限不足 |
| 404 | 资源不存在 |
| 500 | 服务器内部错误 |

### 3.2 业务错误信息

| 错误信息 | 说明 |
|---------|------|
| 企业名称已存在 | 新增租户时企业名称重复 |
| 套餐名称已存在 | 新增套餐时套餐名称重复 |
| 不允许操作管理租户 | 尝试修改/删除默认租户（000000） |
| 租户套餐已被使用 | 尝试删除已被使用的套餐 |
| 当前租户下用户名额不足 | 租户用户数超过限制 |
| 租户已过期 | 租户超过过期时间 |

---

## 四、接口安全

### 4.1 认证要求

所有接口需要 Sa-Token 认证，通过 `X-Access-Token` 请求头传递令牌。

### 4.2 权限检查

- 租户管理接口需要 `superadmin` 角色
- 套餐管理接口需要 `superadmin` 角色
- 使用 `v-hasPermi` 指令进行前端权限控制

### 4.3 数据加密

- 管理员密码使用 `isEncrypt: true` 加密传输
- 敏感数据在后端使用 `@Sensitive` 脱敏

### 4.4 防重复提交

- 新增租户接口使用 `repeatSubmit: false` 防止重复提交
