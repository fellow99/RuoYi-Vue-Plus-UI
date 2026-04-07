# 004-部门管理 - 数据模型

**模块编号：** 004  
**版本：** 5.5.3 (plus-ui)

---

## 一、核心数据表

### 1.1 部门表 (sys_dept)

| 字段名 | 类型 | 说明 |
|--------|------|------|
| dept_id | BIGINT | 主键 ID |
| tenant_id | VARCHAR | 租户 ID |
| parent_id | BIGINT | 父部门 ID |
| ancestors | VARCHAR | 祖级列表 |
| dept_name | VARCHAR | 部门名称 |
| dept_category | VARCHAR | 类别编码 |
| order_num | INT | 显示顺序 |
| leader | VARCHAR | 负责人 |
| phone | VARCHAR | 联系电话 |
| email | VARCHAR | 邮箱 |
| status | CHAR | 状态 |
| del_flag | CHAR | 删除标志 |

---

## 二、前端类型

```typescript
export interface DeptVO extends BaseEntity {
  deptId: number | string;
  parentId: number | string;
  deptName: string;
  deptCategory: string;
  orderNum: number;
  leader: number | string;
  leaderName: string;
  phone: string;
  email: string;
  status: string;
  children?: DeptVO[];
}

export interface DeptForm {
  deptId?: number | string;
  parentId?: number | string;
  deptName?: string;
  deptCategory?: string;
  orderNum?: number;
  leader?: string | number;
  phone?: string;
  email?: string;
  status?: string;
}
```

---

## 三、字段验证

```typescript
const rules = {
  parentId: [{ required: true, message: '上级部门不能为空', trigger: 'blur' }],
  deptName: [{ required: true, message: '部门名称不能为空', trigger: 'blur' }],
  orderNum: [{ required: true, message: '显示排序不能为空', trigger: 'blur' }],
  email: [{ type: 'email', message: '请输入正确的邮箱', trigger: 'blur' }],
  phone: [{ pattern: /^1[3456789][0-9]\d{8}$/, message: '请输入正确的手机号', trigger: 'blur' }]
};
```
