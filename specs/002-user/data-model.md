# 002-用户管理 - 数据模型

**模块编号：** 002  
**模块名称：** 用户管理  
**版本：** 5.5.3 (plus-ui)  
**最后更新：** 2026-03-17

---

## 一、核心数据表

### 1.1 用户表 (sys_user)

| 字段名 | 类型 | 说明 |
|-------|------|------|
| user_id | BIGINT | 主键 ID |
| tenant_id | VARCHAR | 租户 ID |
| dept_id | BIGINT | 部门 ID |
| user_name | VARCHAR | 用户账号 |
| nick_name | VARCHAR | 用户昵称 |
| user_type | VARCHAR | 用户类型 |
| email | VARCHAR | 邮箱 |
| phonenumber | VARCHAR | 手机号码 |
| sex | CHAR | 性别 |
| avatar | VARCHAR | 头像 |
| password | VARCHAR | 密码（BCrypt） |
| status | CHAR | 状态 |
| del_flag | CHAR | 删除标志 |
| login_ip | VARCHAR | 最后登录 IP |
| login_date | DATETIME | 最后登录时间 |

---

## 二、前端类型定义

### 2.1 UserVO

```typescript
export interface UserVO extends BaseEntity {
  userId: number | string;
  tenantId: number | string;
  deptId: number | string;
  deptName: string;
  userName: string;
  nickName: string;
  userTypeName?: string;
  email: string;
  phonenumber: string;
  sex: string;
  avatar: string;
  password: string;
  status: string;
  remark: string;
}
```

### 2.2 UserForm

```typescript
export interface UserForm {
  userId?: number | string;
  tenantId?: number | string;
  deptId?: number | string;
  userName?: string;
  nickName: string;
  password?: string;
  phonenumber: string;
  email: string;
  sex?: string;
  status?: string;
  remark?: string;
  postIds?: (string | number)[];
  roleIds?: (string | number)[];
}
```

### 2.3 UserQuery

```typescript
export interface UserQuery extends PageQuery {
  userName?: string;
  nickName?: string;
  phonenumber?: string;
  status?: string;
  deptId?: string | number;
  createTime?: string[];
}
```

---

## 三、关联表

| 表名 | 说明 |
|------|------|
| sys_user_role | 用户角色关联表 |
| sys_user_post | 用户岗位关联表 |

---

## 四、字段验证

```typescript
const rules = {
  userName: [
    { required: true, message: '用户名称不能为空', trigger: 'blur' }
  ],
  nickName: [
    { required: true, message: '用户昵称不能为空', trigger: 'blur' }
  ],
  deptId: [
    { required: true, message: '归属部门不能为空', trigger: 'blur' }
  ],
  password: [
    { required: true, message: '用户密码不能为空', trigger: 'blur' },
    { min: 5, max: 20, message: '密码长度必须介于 5 和 20 之间', trigger: 'blur' }
  ],
  email: [
    { type: 'email', message: '请输入正确的邮箱地址', trigger: 'blur' }
  ],
  phonenumber: [
    { pattern: /^1[3-9]\d{9}$/, message: '请输入正确的手机号码', trigger: 'blur' }
  ]
};
```
