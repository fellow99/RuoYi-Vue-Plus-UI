# 019-客户端管理 - 数据模型

**模块编号：** 019  
**模块名称：** 客户端管理  
**版本：** 1.0 (plus-ui)  
**最后更新：** 2026-03-17

---

## 一、核心数据表

### 1.1 客户端表 (sys_client)

**表名：** `sys_client`

| 字段名 | 类型 | 长度 | 必填 | 默认值 | 说明 |
|-------|------|------|------|--------|------|
| id | BIGINT | - | YES | - | 主键 ID |
| tenant_id | VARCHAR | 20 | NO | '000000' | 租户编号 |
| client_id | VARCHAR | 255 | NO | NULL | 客户端 ID |
| client_key | VARCHAR | 255 | YES | - | 客户端 key |
| client_secret | VARCHAR | 255 | YES | - | 客户端秘钥 |
| grant_type | VARCHAR | 255 | NO | - | 授权类型（多个逗号分隔） |
| device_type | VARCHAR | 50 | NO | - | 设备类型 |
| active_timeout | INT | - | NO | 1800 | Token 活跃超时时间（秒） |
| timeout | INT | - | NO | 604800 | Token 固定超时时间（秒） |
| status | CHAR | 1 | NO | '0' | 状态（0 正常 1 停用） |
| del_flag | CHAR | 1 | NO | '0' | 删除标志 |
| create_by | BIGINT | - | NO | NULL | 创建者 |
| create_time | DATETIME | - | NO | NULL | 创建时间 |
| update_by | BIGINT | - | NO | NULL | 更新者 |
| update_time | DATETIME | - | NO | NULL | 更新时间 |
| remark | VARCHAR | 500 | NO | - | 备注 |

**索引：** 
- PRIMARY KEY (`id`)
- UNIQUE KEY `uk_client_key` (`client_key`)

**约束：**
- `client_key` 唯一
- `client_secret` 唯一

---

## 二、前端数据对象

### 2.1 ClientVO (视图对象)

```typescript
export interface ClientVO {
  id: string | number;
  clientId: string;
  clientKey: string;
  clientSecret: string;
  grantTypeList: string[];
  deviceType: string;
  activeTimeout: number;
  timeout: number;
  status: string;
}
```

### 2.2 ClientForm (表单对象)

```typescript
export interface ClientForm extends BaseEntity {
  id?: string | number;
  clientId?: string | number;
  clientKey?: string;
  clientSecret?: string;
  grantTypeList?: string[];
  deviceType?: string;
  activeTimeout?: number;
  timeout?: number;
  status?: string;
}
```

### 2.3 ClientQuery (查询对象)

```typescript
export interface ClientQuery extends PageQuery {
  clientId?: string | number;
  clientKey?: string;
  clientSecret?: string;
  grantType?: string;
  deviceType?: string;
  activeTimeout?: number;
  timeout?: number;
  status?: string;
}
```

---

## 三、数据状态说明

### 3.1 客户端状态 (status)

| 值 | 说明 |
|---|------|
| 0 | 正常 |
| 1 | 停用 |

### 3.2 删除标志 (delFlag)

| 值 | 说明 |
|---|------|
| 0 | 存在 |
| 1 | 删除 |

---

## 四、表单验证规则

| 字段 | 规则 | 说明 |
|------|------|------|
| id | 必填 | id 不能为空 |
| clientId | 必填 | 客户端 id 不能为空 |
| clientKey | 必填 | 客户端 key 不能为空 |
| clientSecret | 必填 | 客户端秘钥不能为空 |
| grantTypeList | 必填 | 授权类型不能为空 |
| deviceType | 必填 | 设备类型不能为空 |

---

## 五、Token 超时说明

| 参数 | 默认值 | 说明 |
|------|--------|------|
| activeTimeout | 1800 秒（30 分钟） | 指定时间无操作则过期 |
| timeout | 604800 秒（7 天） | 指定时间必定过期 |

---

**最后更新：** 2026-03-17  
**文档状态：** ✅ 完成
