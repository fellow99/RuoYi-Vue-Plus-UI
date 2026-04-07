# 005-岗位管理 - 数据模型

**模块编号：** 005  
**模块名称：** 岗位管理  
**版本：** 1.0 (plus-ui)  
**最后更新：** 2026-03-17

---

## 一、核心数据表

### 1.1 岗位表 (sys_post)

**表名：** `sys_post`

| 字段名 | 类型 | 长度 | 必填 | 默认值 | 说明 |
|-------|------|------|------|--------|------|
| post_id | BIGINT | - | YES | - | 岗位 ID（主键） |
| tenant_id | VARCHAR | 20 | NO | '000000' | 租户编号 |
| dept_id | BIGINT | - | YES | - | 部门 ID |
| post_code | VARCHAR | 64 | YES | - | 岗位编码 |
| post_name | VARCHAR | 50 | YES | - | 岗位名称 |
| post_category | VARCHAR | 50 | NO | - | 类别编码 |
| post_sort | INT | - | YES | - | 显示顺序 |
| status | CHAR | 1 | NO | '0' | 状态（0 正常 1 停用） |
| del_flag | CHAR | 1 | NO | '0' | 删除标志 |
| create_by | BIGINT | - | NO | NULL | 创建者 |
| create_time | DATETIME | - | NO | NULL | 创建时间 |
| update_by | BIGINT | - | NO | NULL | 更新者 |
| update_time | DATETIME | - | NO | NULL | 更新时间 |
| remark | VARCHAR | 500 | NO | - | 备注 |

**索引：** 
- PRIMARY KEY (`post_id`)
- UNIQUE KEY `uk_post_code` (`post_code`)
- KEY `idx_dept_id` (`dept_id`)

**约束：**
- `post_code` 唯一
- `dept_id` 关联部门表

### 1.2 用户岗位关联表 (sys_user_post)

| 字段名 | 类型 | 说明 |
|-------|------|------|
| user_id | BIGINT | 用户 ID |
| post_id | BIGINT | 岗位 ID |

---

## 二、前端数据对象

### 2.1 PostVO (视图对象)

```typescript
export interface PostVO extends BaseEntity {
  postId: number | string;
  deptId: number | string;
  postCode: string;
  postName: string;
  postCategory: string;
  deptName: string;
  postSort: number;
  status: string;
  remark: string;
}
```

### 2.2 PostForm (表单对象)

```typescript
export interface PostForm {
  postId: number | string | undefined;
  deptId: number | string | undefined;
  postCode: string;
  postName: string;
  postCategory: string;
  postSort: number;
  status: string;
  remark: string;
}
```

### 2.3 PostQuery (查询对象)

```typescript
export interface PostQuery extends PageQuery {
  deptId: number | string;
  belongDeptId: number | string;
  postCode: string;
  postName: string;
  postCategory: string;
  status: string;
}
```

---

## 三、数据状态说明

### 3.1 岗位状态 (status)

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
| postName | 必填 | 岗位名称不能为空 |
| postCode | 必填 | 岗位编码不能为空 |
| deptId | 必填 | 部门不能为空 |
| postSort | 必填，数字 | 岗位顺序不能为空，最小值 0 |

---

**最后更新：** 2026-03-17  
**文档状态：** ✅ 完成
