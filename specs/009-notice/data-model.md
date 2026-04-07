# 009-通知公告 - 数据模型

**模块编号：** 009  
**模块名称：** 通知公告  
**版本：** 1.0 (plus-ui)  
**最后更新：** 2026-03-17

---

## 一、核心数据表

### 1.1 通知公告表 (sys_notice)

**表名：** `sys_notice`

| 字段名 | 类型 | 长度 | 必填 | 默认值 | 说明 |
|-------|------|------|------|--------|------|
| notice_id | BIGINT | - | YES | - | 公告 ID（主键） |
| tenant_id | VARCHAR | 20 | NO | '000000' | 租户编号 |
| notice_title | VARCHAR | 50 | YES | - | 公告标题 |
| notice_type | CHAR | 1 | YES | - | 公告类型（1 通知 2 公告） |
| notice_content | LONGTEXT | - | NO | NULL | 公告内容 |
| status | CHAR | 1 | NO | '0' | 公告状态（0 正常 1 关闭） |
| del_flag | CHAR | 1 | NO | '0' | 删除标志 |
| create_by | BIGINT | - | NO | NULL | 创建者 |
| create_time | DATETIME | - | NO | NULL | 创建时间 |
| update_by | BIGINT | - | NO | NULL | 更新者 |
| update_time | DATETIME | - | NO | NULL | 更新时间 |
| remark | VARCHAR | 500 | NO | - | 备注 |

**索引：** PRIMARY KEY (`notice_id`)

---

## 二、前端数据对象

### 2.1 NoticeVO (视图对象)

```typescript
export interface NoticeVO extends BaseEntity {
  noticeId: number;
  noticeTitle: string;
  noticeType: string;
  noticeContent: string;
  status: string;
  remark: string;
  createByName: string;
}
```

### 2.2 NoticeForm (表单对象)

```typescript
export interface NoticeForm {
  noticeId: number | string | undefined;
  noticeTitle: string;
  noticeType: string;
  noticeContent: string;
  status: string;
  remark: string;
  createByName: string;
}
```

### 2.3 NoticeQuery (查询对象)

```typescript
export interface NoticeQuery extends PageQuery {
  noticeTitle: string;
  createByName: string;
  status: string;
  noticeType: string;
}
```

---

## 三、数据状态说明

### 3.1 公告类型 (noticeType)

| 值 | 说明 |
|---|------|
| 1 | 通知 |
| 2 | 公告 |

### 3.2 公告状态 (status)

| 值 | 说明 |
|---|------|
| 0 | 正常 |
| 1 | 关闭 |

### 3.3 删除标志 (delFlag)

| 值 | 说明 |
|---|------|
| 0 | 存在 |
| 1 | 删除 |

---

## 四、表单验证规则

| 字段 | 规则 | 说明 |
|------|------|------|
| noticeTitle | 必填 | 公告标题不能为空 |
| noticeType | 必填 | 公告类型不能为空 |

---

**最后更新：** 2026-03-17  
**文档状态：** ✅ 完成
