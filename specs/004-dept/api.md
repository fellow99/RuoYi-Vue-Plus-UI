# 004-部门管理 - API 清单

**模块编号：** 004  
**版本：** 5.5.3 (plus-ui)

---

## 一、部门管理接口

### 1.1 查询部门列表

**接口：** `GET /system/dept/list`

**参数：** deptName, deptCategory, status

**前端调用：**
```typescript
import { listDept } from '@/api/system/dept';
const res = await listDept({ deptName: '研发' });
```

### 1.2 获取部门详情

**接口：** `GET /system/dept/{deptId}`

### 1.3 新增部门

**接口：** `POST /system/dept`

**参数：**
```typescript
interface DeptForm {
  parentId: number | string;
  deptName: string;
  deptCategory: string;
  orderNum: number;
  leader: string | number;
  phone: string;
  email: string;
  status: string;
}
```

### 1.4 修改部门

**接口：** `PUT /system/dept`

### 1.5 删除部门

**接口：** `DELETE /system/dept/{deptId}`

### 1.6 查询部门下拉列表

**接口：** `GET /system/dept/optionselect`

### 1.7 查询部门列表（排除节点）

**接口：** `GET /system/dept/list/exclude/{deptId}`

---

## 二、类型定义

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

export interface DeptQuery {
  deptName?: string;
  deptCategory?: string;
  status?: string;
}

export interface DeptTreeVO {
  id: number | string;
  label: string;
  children?: DeptTreeVO[];
}
```
