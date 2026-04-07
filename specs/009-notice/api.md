# 009-通知公告 - API 清单

**模块编号：** 009  
**模块名称：** 通知公告  
**版本：** 1.0 (plus-ui)  
**最后更新：** 2026-03-17

---

## 一、通知公告接口

### 1.1 查询公告列表

**接口地址：** `GET /system/notice/list`

**权限标识：** `system:notice:list`

**请求参数：**

| 参数名 | 类型 | 必填 | 说明 |
|-------|------|------|------|
| pageNum | Integer | 否 | 页码，默认 1 |
| pageSize | Integer | 否 | 每页数量，默认 10 |
| noticeTitle | String | 否 | 公告标题（模糊） |
| createByName | String | 否 | 操作人员（模糊） |
| noticeType | String | 否 | 公告类型（1 通知/2 公告） |
| status | String | 否 | 公告状态（0 正常/1 关闭） |

**返回参数：**

```typescript
{
  code: number;
  msg: string;
  rows: NoticeVO[];
  total: number;
}
```

---

### 1.2 获取公告详情

**接口地址：** `GET /system/notice/{noticeId}`

**权限标识：** 无（内部使用）

**路径参数：**

| 参数名 | 类型 | 说明 |
|-------|------|------|
| noticeId | Long | 公告 ID |

---

### 1.3 新增公告

**接口地址：** `POST /system/notice`

**权限标识：** `system:notice:add`

**请求参数：**

```json
{
  "noticeTitle": "系统维护通知",
  "noticeType": "1",
  "noticeContent": "<p>系统将于今晚进行维护...</p>",
  "status": "0",
  "remark": ""
}
```

---

### 1.4 修改公告

**接口地址：** `PUT /system/notice`

**权限标识：** `system:notice:edit`

**请求参数：** 同新增公告，需包含 `noticeId`

---

### 1.5 删除公告

**接口地址：** `DELETE /system/notice/{noticeIds}`

**权限标识：** `system:notice:remove`

**路径参数：**

| 参数名 | 类型 | 说明 |
|-------|------|------|
| noticeIds | Long[] | 公告 ID 列表，逗号分隔 |

---

## 二、错误码说明

| 错误信息 | 说明 |
|---------|------|
| 公告标题不能为空 | title 为空 |
| 公告内容不能为空 | content 为空 |

---

**最后更新：** 2026-03-17  
**文档状态：** ✅ 完成
