# 019-客户端管理 - API 清单

**模块编号：** 019  
**模块名称：** 客户端管理  
**版本：** 1.0 (plus-ui)  
**最后更新：** 2026-03-17

---

## 一、客户端管理接口

### 1.1 查询客户端列表

**接口地址：** `GET /system/client/list`

**权限标识：** `system:client:list`

**请求参数：**

| 参数名 | 类型 | 必填 | 说明 |
|-------|------|------|------|
| pageNum | Integer | 否 | 页码，默认 1 |
| pageSize | Integer | 否 | 每页数量，默认 10 |
| clientId | String | 否 | 客户端 ID |
| clientKey | String | 否 | 客户端 key（模糊） |
| clientSecret | String | 否 | 客户端秘钥（模糊） |
| grantType | String | 否 | 授权类型 |
| deviceType | String | 否 | 设备类型 |
| status | String | 否 | 状态（0 正常/1 停用） |

**返回参数：**

```typescript
{
  code: number;
  msg: string;
  rows: ClientVO[];
  total: number;
}
```

---

### 1.2 获取客户端详情

**接口地址：** `GET /system/client/{id}`

**权限标识：** 无（内部使用）

**路径参数：**

| 参数名 | 类型 | 说明 |
|-------|------|------|
| id | Long | 客户端 ID |

---

### 1.3 新增客户端

**接口地址：** `POST /system/client`

**权限标识：** `system:client:add`

**请求参数：**

```json
{
  "clientKey": "app_client",
  "clientSecret": "secret123456",
  "grantTypeList": ["password", "refresh_token"],
  "deviceType": "app",
  "activeTimeout": 1800,
  "timeout": 604800,
  "status": "0"
}
```

---

### 1.4 修改客户端

**接口地址：** `PUT /system/client`

**权限标识：** `system:client:edit`

**请求参数：** 同新增客户端，需包含 `id`

**注意：** clientKey 和 clientSecret 不可修改

---

### 1.5 删除客户端

**接口地址：** `DELETE /system/client/{ids}`

**权限标识：** `system:client:remove`

**路径参数：**

| 参数名 | 类型 | 说明 |
|-------|------|------|
| ids | Long[] | 客户端 ID 列表，逗号分隔 |

---

### 1.6 状态修改

**接口地址：** `PUT /system/client/changeStatus`

**权限标识：** `system:client:edit`

**请求参数：**

```json
{
  "clientId": "app_client",
  "status": "0"
}
```

---

### 1.7 导出客户端

**接口地址：** `POST /system/client/export`

**权限标识：** `system:client:export`

**请求参数：** 同查询客户端列表

---

## 二、错误码说明

| 错误信息 | 说明 |
|---------|------|
| 客户端 key 已存在 | clientKey 重复 |
| 客户端秘钥已存在 | clientSecret 重复 |
| 客户端 key 和秘钥创建后不可修改 | 修改时的限制 |

---

**最后更新：** 2026-03-17  
**文档状态：** ✅ 完成
