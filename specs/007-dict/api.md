# 007-字典管理 - API 清单

**模块编号：** 007  
**模块名称：** 字典管理  
**版本：** 1.0 (plus-ui)  
**最后更新：** 2026-03-17

---

## 一、字典类型接口

### 1.1 查询字典类型列表

**接口地址：** `GET /system/dict/type/list`

**权限标识：** `system:dict:list`

**请求参数：**

| 参数名 | 类型 | 必填 | 说明 |
|-------|------|------|------|
| pageNum | Integer | 否 | 页码，默认 1 |
| pageSize | Integer | 否 | 每页数量，默认 10 |
| dictName | String | 否 | 字典名称（模糊） |
| dictType | String | 否 | 字典类型（模糊） |
| createTime | DateTime[] | 否 | 创建时间范围 |

**返回参数：**

```typescript
{
  code: number;
  msg: string;
  rows: DictTypeVO[];
  total: number;
}
```

---

### 1.2 获取字典类型详情

**接口地址：** `GET /system/dict/type/{dictId}`

**权限标识：** 无（内部使用）

**路径参数：**

| 参数名 | 类型 | 说明 |
|-------|------|------|
| dictId | Long | 字典 ID |

---

### 1.3 新增字典类型

**接口地址：** `POST /system/dict/type`

**权限标识：** `system:dict:add`

**请求参数：**

```json
{
  "dictName": "用户性别",
  "dictType": "sys_user_sex",
  "remark": "用户性别字典"
}
```

---

### 1.4 修改字典类型

**接口地址：** `PUT /system/dict/type`

**权限标识：** `system:dict:edit`

**请求参数：** 同新增字典类型，需包含 `dictId`

---

### 1.5 删除字典类型

**接口地址：** `DELETE /system/dict/type/{dictIds}`

**权限标识：** `system:dict:remove`

**路径参数：**

| 参数名 | 类型 | 说明 |
|-------|------|------|
| dictIds | Long[] | 字典 ID 列表，逗号分隔 |

---

### 1.6 刷新字典缓存

**接口地址：** `DELETE /system/dict/type/refreshCache`

**权限标识：** `system:dict:remove`

**请求参数：** 无

---

### 1.7 导出字典类型

**接口地址：** `POST /system/dict/type/export`

**权限标识：** `system:dict:export`

**请求参数：** 同查询字典类型列表

---

### 1.8 查询字典类型选择框列表

**接口地址：** `GET /system/dict/type/optionselect`

**权限标识：** 无（内部使用）

---

## 二、字典数据接口

### 2.1 查询字典数据列表

**接口地址：** `GET /system/dict/data/list`

**权限标识：** `system:dict:list`

**请求参数：**

| 参数名 | 类型 | 必填 | 说明 |
|-------|------|------|------|
| pageNum | Integer | 否 | 页码 |
| pageSize | Integer | 否 | 每页数量 |
| dictType | String | 否 | 字典类型 |
| dictLabel | String | 否 | 字典标签（模糊） |
| status | String | 否 | 状态 |

---

### 2.2 根据字典类型查询字典数据

**接口地址：** `GET /system/dict/data/type/{dictType}`

**权限标识：** 无（公开接口）

**路径参数：**

| 参数名 | 类型 | 说明 |
|-------|------|------|
| dictType | String | 字典类型 |

---

## 三、错误码说明

| 错误信息 | 说明 |
|---------|------|
| 字典类型已存在 | dictType 重复 |
| 字典类型下存在数据，不能删除 | 删除前检查 |
| 系统内置字典不能删除 | 保护内置字典 |

---

**最后更新：** 2026-03-17  
**文档状态：** ✅ 完成
