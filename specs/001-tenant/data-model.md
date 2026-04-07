# 001-租户管理 - 数据模型

**模块编号：** 001  
**模块名称：** 租户管理  
**版本：** 5.5.3 (plus-ui)  
**最后更新：** 2026-03-17

---

## 一、核心数据表

### 1.1 租户表 (sys_tenant)

**表名：** `sys_tenant`  
**说明：** 存储系统租户基本信息

| 字段名 | 类型 | 长度 | 必填 | 默认值 | 说明 |
|-------|------|------|------|--------|------|
| id | BIGINT | - | YES | - | 主键 ID |
| tenant_id | VARCHAR | 20 | YES | - | 租户 ID（6 位数字） |
| contact_username | VARCHAR | 20 | NO | - | 联系人姓名 |
| contact_phone | VARCHAR | 20 | NO | - | 联系电话 |
| company_name | VARCHAR | 50 | NO | - | 企业名称 |
| license_number | VARCHAR | 50 | NO | - | 统一社会信用代码 |
| address | VARCHAR | 200 | NO | - | 企业地址 |
| domain | VARCHAR | 200 | NO | - | 企业域名 |
| intro | VARCHAR | 500 | NO | - | 企业简介 |
| remark | VARCHAR | 500 | NO | - | 备注 |
| package_id | BIGINT | - | NO | NULL | 套餐 ID |
| expire_time | DATETIME | - | NO | NULL | 过期时间 |
| account_count | INT | - | NO | 0 | 已注册用户数 |
| status | CHAR | 1 | NO | '0' | 状态（0 正常 1 停用） |
| del_flag | CHAR | 1 | NO | '0' | 删除标志（0 存在 1 删除） |
| create_by | VARCHAR | 64 | NO | NULL | 创建者 |
| create_time | DATETIME | - | NO | NULL | 创建时间 |
| update_by | VARCHAR | 64 | NO | NULL | 更新者 |
| update_time | DATETIME | - | NO | NULL | 更新时间 |

**索引：**
- PRIMARY KEY (`id`)
- UNIQUE KEY `uk_tenant_id` (`tenant_id`)
- KEY `idx_company_name` (`company_name`)
- KEY `idx_status` (`status`)
- KEY `idx_del_flag` (`del_flag`)

**约束：**
- `tenant_id` 唯一（6 位数字）
- `company_name` 业务唯一

---

### 1.2 租户套餐表 (sys_tenant_package)

**表名：** `sys_tenant_package`  
**说明：** 存储租户套餐配置信息

| 字段名 | 类型 | 长度 | 必填 | 默认值 | 说明 |
|-------|------|------|------|--------|------|
| id | BIGINT | - | YES | - | 主键 ID |
| name | VARCHAR | 30 | YES | - | 套餐名称 |
| menu_ids | VARCHAR | 2000 | NO | - | 关联菜单 ID 列表（逗号分隔） |
| status | CHAR | 1 | NO | '0' | 状态（0 正常 1 停用） |
| del_flag | CHAR | 1 | NO | '0' | 删除标志（0 存在 1 删除） |
| create_by | VARCHAR | 64 | NO | NULL | 创建者 |
| create_time | DATETIME | - | NO | NULL | 创建时间 |
| update_by | VARCHAR | 64 | NO | NULL | 更新者 |
| update_time | DATETIME | - | NO | NULL | 更新时间 |
| remark | VARCHAR | 500 | NO | - | 备注 |

**索引：**
- PRIMARY KEY (`id`)
- UNIQUE KEY `uk_name` (`name`)
- KEY `idx_status` (`status`)
- KEY `idx_del_flag` (`del_flag`)

**约束：**
- `name` 唯一

---

## 二、前端数据类型定义

### 2.1 TenantVO（视图对象）

**文件位置：** `src/api/system/tenant/types.ts`

```typescript
export interface TenantVO extends BaseEntity {
  id: number | string;              // 主键 ID
  tenantId: number | string;        // 租户 ID（6 位数字）
  username: string;                 // 管理员账号
  contactUserName: string;          // 联系人姓名
  contactPhone: string;             // 联系电话
  companyName: string;              // 企业名称
  licenseNumber: string;            // 统一社会信用代码
  address: string;                  // 企业地址
  domain: string;                   // 企业域名
  intro: string;                    // 企业简介
  remark: string;                   // 备注
  packageId: string | number;       // 套餐 ID
  expireTime: string;               // 过期时间
  accountCount: number;             // 已注册用户数
  status: string;                   // 状态（0 正常 1 停用）
}
```

### 2.2 TenantQuery（查询参数）

```typescript
export interface TenantQuery extends PageQuery {
  tenantId: string | number;        // 租户 ID
  contactUserName: string;          // 联系人姓名（模糊）
  contactPhone: string;             // 联系电话（模糊）
  companyName: string;              // 企业名称（模糊）
}
```

### 2.3 TenantForm（表单对象）

```typescript
export interface TenantForm {
  id: number | string | undefined;        // 主键 ID（编辑时必填）
  tenantId: number | string | undefined;  // 租户 ID（编辑时必填）
  username: string;                       // 管理员账号（新增时必填）
  password: string;                       // 管理员密码（新增时必填）
  contactUserName: string;                // 联系人姓名
  contactPhone: string;                   // 联系电话
  companyName: string;                    // 企业名称
  licenseNumber: string;                  // 统一社会信用代码
  domain: string;                         // 企业域名
  address: string;                        // 企业地址
  intro: string;                          // 企业简介
  remark: string;                         // 备注
  packageId: string | number;             // 套餐 ID
  expireTime: string;                     // 过期时间
  accountCount: number;                   // 用户数量限制
  status: string;                         // 状态（0 正常 1 停用）
}
```

### 2.4 TenantPkgVO（套餐视图对象）

**文件位置：** `src/api/system/tenantPackage/types.ts`

```typescript
export interface TenantPkgVO {
  packageId: number | string;   // 套餐 ID
  packageName: string;          // 套餐名称
  status: string;               // 状态
}
```

### 2.5 TenantPackageForm（套餐表单对象）

```typescript
export interface TenantPackageForm {
  packageId?: number | string;  // 套餐 ID（编辑时必填）
  name: string;                 // 套餐名称
  menuIds: number[];            // 菜单 ID 数组
  status: string;               // 状态（0 正常 1 停用）
  remark: string;               // 备注
}
```

---

## 三、关联实体

### 3.1 菜单实体 (SysMenu)

套餐通过 `menu_ids` 字段关联菜单实体，表示该套餐包含的菜单权限。

**关联字段：**
- `menuIds`: 菜单 ID 数组（表单提交使用）
- `menus`: 菜单对象列表（套餐详情使用，前端暂不实现）

### 3.2 用户实体 (SysUser)

租户通过 `tenant_id` 字段与用户建立一对多关系。

**关联字段：**
- `accountCount`: 已注册用户数

---

## 四、字段验证规则

### 4.1 TenantForm 字段验证

**文件位置：** `src/views/system/tenant/index.vue`

```typescript
const rules = {
  id: [{ required: true, message: 'id 不能为空', trigger: 'blur' }],
  tenantId: [{ required: true, message: '租户编号不能为空', trigger: 'blur' }],
  contactUserName: [{ required: true, message: '联系人不能为空', trigger: 'blur' }],
  contactPhone: [{ required: true, message: '联系电话不能为空', trigger: 'blur' }],
  companyName: [{ required: true, message: '企业名称不能为空', trigger: 'blur' }],
  username: [
    { required: true, message: '用户名不能为空', trigger: 'blur' },
    { min: 2, max: 20, message: '用户名称长度必须介于 2 和 20 之间', trigger: 'blur' }
  ],
  password: [
    { required: true, message: '密码不能为空', trigger: 'blur' },
    { min: 5, max: 20, message: '用户密码长度必须介于 5 和 20 之间', trigger: 'blur' }
  ]
};
```

### 4.2 业务唯一性校验

- **企业名称唯一性**：后端校验，返回错误信息
- **套餐名称唯一性**：后端校验，返回错误信息
- **联系电话格式**：前端正则校验（可选）

---

## 五、数据状态说明

### 5.1 租户状态 (status)

| 值 | 说明 | 影响 |
|---|------|------|
| 0 | 正常 | 可正常登录系统 |
| 1 | 停用 | 禁止登录，保留历史数据 |

### 5.2 删除标志 (delFlag)

| 值 | 说明 | 操作 |
|---|------|------|
| 0 | 存在 | 正常数据 |
| 1 | 删除 | 逻辑删除，查询时自动过滤 |

### 5.3 用户数量 (accountCount)

| 值 | 说明 |
|---|------|
| -1 | 不限制用户数量 |
| 正整数 | 最大允许用户数 |

---

## 六、多租户支持

### 6.1 租户 ID 格式

`tenant_id` 为 6 位数字字符串，例如：`000001`, `123456`

| 租户 ID | 说明 |
|--------|------|
| 000000 | 默认租户（超级管理员） |
| 其他 | 自定义租户 |

### 6.2 租户配额检查

```typescript
// 后端检查逻辑（前端仅展示错误信息）
if (tenant.userNumber != -1 && tenant.accountCount >= tenant.userNumber) {
  throw new ServiceException("当前租户下用户名额不足，请联系管理员");
}

if (tenant.expireTime != null && new Date().after(tenant.expireTime)) {
  throw new ServiceException("租户已过期，请联系管理员续费");
}
```

---

## 七、扩展字段说明

### 7.1 临时字段（非数据库字段）

以下字段用于数据传输和表单处理，不对应数据库字段：

| 字段名 | 类型 | 说明 |
|-------|------|------|
| packageName | String | 套餐名称（查询时关联，前端未使用） |
| username | String | 管理员账号（创建租户时使用） |
| password | String | 管理员密码（创建租户时使用，加密传输） |

---

## 八、数据模型类图

```
┌─────────────────────────┐       ┌──────────────────┐
│      TenantVO           │       │ TenantPkgVO      │
├─────────────────────────┤       ├──────────────────┤
│ - id                    │       │ - packageId      │
│ - tenantId              │       │ - packageName    │
│ - contactUserName       │       │ - status         │
│ - contactPhone          │       └────────┬─────────┘
│ - companyName           │                │
│ - licenseNumber         │                │ 1:N
│ - address               │                │
│ - domain                │                │
│ - intro                 │                │
│ - remark                │                │
│ - packageId ────────────┴────────────────┘
│ - expireTime            │
│ - accountCount          │       ┌──────────────────┐
│ - status                │       │     MenuVO       │
└───────────┬─────────────┘       ├──────────────────┤
            │                     │ - menuId         │
            │ 1:N                 │ - menuName       │
            │                     │ - menuType       │
            ▼                     └──────────────────┘
     ┌──────────────────┐
     │     UserVO       │
     ├──────────────────┤
     │ - userId         │
     │ - tenantId       │
     │ - userName       │
     │ - nickName       │
     └──────────────────┘
```
