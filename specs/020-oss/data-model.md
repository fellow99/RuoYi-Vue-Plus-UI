# 020-文件管理 - 数据模型

**模块编号：** 020  
**模块名称：** 文件管理  
**版本：** 1.0 (plus-ui)  
**最后更新：** 2026-03-17

---

## 一、核心数据表

### 1.1 对象存储表 (sys_oss)

**表名：** `sys_oss`

| 字段名 | 类型 | 长度 | 必填 | 默认值 | 说明 |
|-------|------|------|------|--------|------|
| oss_id | BIGINT | - | YES | - | 对象存储主键（主键） |
| tenant_id | VARCHAR | 20 | NO | '000000' | 租户编号 |
| file_name | VARCHAR | 255 | NO | - | 文件名 |
| original_name | VARCHAR | 255 | NO | - | 原名 |
| file_suffix | VARCHAR | 10 | NO | - | 文件后缀 |
| url | VARCHAR | 500 | NO | - | 文件 URL |
| service | VARCHAR | 20 | NO | - | 服务商 |
| file_size | BIGINT | - | NO | 0 | 文件大小 |
| del_flag | CHAR | 1 | NO | '0' | 删除标志 |
| create_by | BIGINT | - | NO | NULL | 创建者 |
| create_time | DATETIME | - | NO | NULL | 创建时间 |
| update_by | BIGINT | - | NO | NULL | 更新者 |
| update_time | DATETIME | - | NO | NULL | 更新时间 |
| remark | VARCHAR | 500 | NO | - | 备注 |

**索引：** PRIMARY KEY (`oss_id`)

---

## 二、前端数据对象

### 2.1 OssVO (视图对象)

```typescript
export interface OssVO extends BaseEntity {
  ossId: string | number;
  fileName: string;
  originalName: string;
  fileSuffix: string;
  url: string;
  createByName: string;
  service: string;
}
```

### 2.2 OssQuery (查询对象)

```typescript
export interface OssQuery extends PageQuery {
  fileName: string;
  originalName: string;
  fileSuffix: string;
  createTime: string;
  service: string;
  orderByColumn: string;
  isAsc: string;
}
```

### 2.3 OssForm (表单对象)

```typescript
export interface OssForm {
  file: undefined | string;
}
```

---

## 三、数据状态说明

### 3.1 删除标志 (delFlag)

| 值 | 说明 |
|---|------|
| 0 | 存在 |
| 1 | 删除 |

---

## 四、表单验证规则

| 字段 | 规则 | 说明 |
|------|------|------|
| file | 必填 | 文件不能为空 |

---

## 五、排序配置

| 参数 | 说明 |
|------|------|
| orderByColumn | 排序列名，支持多列逗号分隔 |
| isAsc | 排序方式，支持多列逗号分隔（ascending/descending/null） |

---

**最后更新：** 2026-03-17  
**文档状态：** ✅ 完成
