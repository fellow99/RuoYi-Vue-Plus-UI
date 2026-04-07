# 008-参数配置 - API 清单

**模块编号：** 008  
**模块名称：** 参数配置  
**版本：** 1.0 (plus-ui)  
**最后更新：** 2026-03-17

---

## 一、参数配置接口

### 1.1 查询参数列表

**接口地址：** `GET /system/config/list`

**权限标识：** `system:config:list`

**请求参数：**

| 参数名 | 类型 | 必填 | 说明 |
|-------|------|------|------|
| pageNum | Integer | 否 | 页码，默认 1 |
| pageSize | Integer | 否 | 每页数量，默认 10 |
| configName | String | 否 | 参数名称（模糊） |
| configKey | String | 否 | 参数键名（模糊） |
| configType | String | 否 | 系统内置（Y/N） |
| createTime | DateTime[] | 否 | 创建时间范围 |

**返回参数：**

```typescript
{
  code: number;
  msg: string;
  rows: ConfigVO[];
  total: number;
}
```

---

### 1.2 获取参数详情

**接口地址：** `GET /system/config/{configId}`

**权限标识：** 无（内部使用）

**路径参数：**

| 参数名 | 类型 | 说明 |
|-------|------|------|
| configId | Long | 参数主键 |

---

### 1.3 根据参数键名查询参数值

**接口地址：** `GET /system/config/configKey/{configKey}`

**权限标识：** 无（公开接口）

**路径参数：**

| 参数名 | 类型 | 说明 |
|-------|------|------|
| configKey | String | 参数键名 |

**返回参数：**

```typescript
{
  code: number;
  msg: string;
  data: string;  // 参数值
}
```

---

### 1.4 新增参数配置

**接口地址：** `POST /system/config`

**权限标识：** `system:config:add`

**请求参数：**

```json
{
  "configName": "初始密码",
  "configKey": "sys.account.initPassword",
  "configValue": "123456",
  "configType": "Y",
  "remark": "用户初始密码"
}
```

---

### 1.5 修改参数配置

**接口地址：** `PUT /system/config`

**权限标识：** `system:config:edit`

**请求参数：** 同新增参数配置，需包含 `configId`

---

### 1.6 根据键名修改参数值

**接口地址：** `PUT /system/config/updateByKey`

**权限标识：** `system:config:edit`

**请求参数：**

```json
{
  "configKey": "sys.oss.previewListResource",
  "configValue": "true"
}
```

---

### 1.7 删除参数配置

**接口地址：** `DELETE /system/config/{configIds}`

**权限标识：** `system:config:remove`

**路径参数：**

| 参数名 | 类型 | 说明 |
|-------|------|------|
| configIds | Long[] | 参数主键列表，逗号分隔 |

---

### 1.8 刷新参数缓存

**接口地址：** `DELETE /system/config/refreshCache`

**权限标识：** `system:config:remove`

**请求参数：** 无

---

### 1.9 导出参数

**接口地址：** `POST /system/config/export`

**权限标识：** `system:config:export`

**请求参数：** 同查询参数列表

---

## 二、错误码说明

| 错误信息 | 说明 |
|---------|------|
| 参数键名已存在 | configKey 重复 |
| 系统内置参数不能删除 | configType=Y 的参数 |

---

**最后更新：** 2026-03-17  
**文档状态：** ✅ 完成
