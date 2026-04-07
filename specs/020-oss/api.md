# 020-文件管理 - API 清单

**模块编号：** 020  
**模块名称：** 文件管理  
**版本：** 1.0 (plus-ui)  
**最后更新：** 2026-03-17

---

## 一、文件管理接口

### 1.1 查询文件列表

**接口地址：** `GET /resource/oss/list`

**权限标识：** `system:oss:list`

**请求参数：**

| 参数名 | 类型 | 必填 | 说明 |
|-------|------|------|------|
| pageNum | Integer | 否 | 页码，默认 1 |
| pageSize | Integer | 否 | 每页数量，默认 10 |
| fileName | String | 否 | 文件名（模糊） |
| originalName | String | 否 | 原名（模糊） |
| fileSuffix | String | 否 | 文件后缀（模糊） |
| service | String | 否 | 服务商（模糊） |
| createTime | DateTime[] | 否 | 创建时间范围 |
| orderByColumn | String | 否 | 排序列名 |
| isAsc | String | 否 | 排序方式 |

**返回参数：**

```typescript
{
  code: number;
  msg: string;
  rows: OssVO[];
  total: number;
}
```

---

### 1.2 基于 ID 列表查询文件

**接口地址：** `GET /resource/oss/listByIds/{ossId}`

**权限标识：** 无（内部使用）

**路径参数：**

| 参数名 | 类型 | 说明 |
|-------|------|------|
| ossId | Long | 对象存储 ID（支持多个逗号分隔） |

---

### 1.3 上传文件

**接口地址：** `POST /resource/oss/upload`

**权限标识：** `system:oss:upload`

**请求类型：** `multipart/form-data`

**请求参数：**

| 参数名 | 类型 | 说明 |
|-------|------|------|
| file | File | 文件对象 |

---

### 1.4 下载文件

**接口地址：** `GET /resource/oss/download/{ossId}`

**权限标识：** `system:oss:download`

**路径参数：**

| 参数名 | 类型 | 说明 |
|-------|------|------|
| ossId | Long | 对象存储 ID |

---

### 1.5 删除文件

**接口地址：** `DELETE /resource/oss/{ossIds}`

**权限标识：** `system:oss:remove`

**路径参数：**

| 参数名 | 类型 | 说明 |
|-------|------|------|
| ossIds | Long[] | 对象存储 ID 列表，逗号分隔 |

---

## 二、配置接口

### 2.1 获取配置值

**接口地址：** `GET /system/config/configKey/{configKey}`

**权限标识：** 无（内部使用）

**路径参数：**

| 参数名 | 类型 | 说明 |
|-------|------|------|
| configKey | String | 配置键名，如 `sys.oss.previewListResource` |

---

### 2.2 修改配置值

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

## 三、错误码说明

| 错误信息 | 说明 |
|---------|------|
| 文件不能为空 | 上传文件为空 |
| 文件大小超过限制 | 文件超过配置大小 |
| 不支持的文件类型 | 文件类型不在允许列表中 |

---

**最后更新：** 2026-03-17  
**文档状态：** ✅ 完成
