# 005-岗位管理 - API 清单

**模块编号：** 005  
**模块名称：** 岗位管理  
**版本：** 1.0 (plus-ui)  
**最后更新：** 2026-03-17

---

## 一、岗位管理接口

### 1.1 查询岗位列表

**接口地址：** `GET /system/post/list`

**权限标识：** `system:post:list`

**请求参数：**

| 参数名 | 类型 | 必填 | 说明 |
|-------|------|------|------|
| pageNum | Integer | 否 | 页码，默认 1 |
| pageSize | Integer | 否 | 每页数量，默认 10 |
| postCode | String | 否 | 岗位编码（模糊） |
| postName | String | 否 | 岗位名称（模糊） |
| postCategory | String | 否 | 类别编码（模糊） |
| deptId | Long | 否 | 部门 ID |
| belongDeptId | Long | 否 | 所属部门 ID（部门树筛选） |
| status | String | 否 | 状态（0 正常/1 停用） |

**返回参数：**

```typescript
{
  code: number;
  msg: string;
  rows: PostVO[];
  total: number;
}
```

---

### 1.2 获取岗位详情

**接口地址：** `GET /system/post/{postId}`

**权限标识：** 无（内部使用）

**路径参数：**

| 参数名 | 类型 | 说明 |
|-------|------|------|
| postId | Long | 岗位 ID |

---

### 1.3 新增岗位

**接口地址：** `POST /system/post`

**权限标识：** `system:post:add`

**请求参数：**

```json
{
  "postCode": "dev",
  "postName": "开发工程师",
  "deptId": 100,
  "postCategory": "TECH",
  "postSort": 1,
  "status": "0",
  "remark": "技术岗位"
}
```

---

### 1.4 修改岗位

**接口地址：** `PUT /system/post`

**权限标识：** `system:post:edit`

**请求参数：** 同新增岗位，需包含 `postId`

---

### 1.5 删除岗位

**接口地址：** `DELETE /system/post/{postIds}`

**权限标识：** `system:post:remove`

**路径参数：**

| 参数名 | 类型 | 说明 |
|-------|------|------|
| postIds | Long[] | 岗位 ID 列表，逗号分隔 |

---

### 1.6 导出岗位

**接口地址：** `POST /system/post/export`

**权限标识：** `system:post:export`

**请求参数：** 同查询岗位列表

---

### 1.7 查询部门下拉树结构

**接口地址：** `GET /system/post/deptTree`

**权限标识：** 无（内部使用）

**返回参数：**

```typescript
{
  code: number;
  msg: string;
  data: DeptTreeVO[];
}
```

---

### 1.8 查询岗位选择框列表

**接口地址：** `GET /system/post/optionselect`

**权限标识：** 无（内部使用）

**请求参数：**

| 参数名 | 类型 | 说明 |
|-------|------|------|
| deptId | Long | 部门 ID |
| postIds | Long[] | 岗位 ID 列表 |

---

## 二、错误码说明

| 错误信息 | 说明 |
|---------|------|
| 岗位编码已存在 | postCode 重复 |
| 岗位名称已存在 | postName 重复 |
| 岗位已被用户使用，不能删除 | 删除前检查 |
| 部门不能为空 | 部门未选择 |

---

**最后更新：** 2026-03-17  
**文档状态：** ✅ 完成
