# 002-用户管理 - API 清单

**模块编号：** 002  
**模块名称：** 用户管理  
**版本：** 5.5.3 (plus-ui)  
**最后更新：** 2026-03-17

---

## 一、用户管理接口

### 1.1 查询用户列表

**接口地址：** `GET /system/user/list`

**权限标识：** `system:user:list`

**请求参数：**

| 参数名 | 类型 | 必填 | 说明 |
|-------|------|------|------|
| userName | String | 否 | 用户账号（模糊） |
| nickName | String | 否 | 用户昵称（模糊） |
| phonenumber | String | 否 | 手机号码（模糊） |
| status | String | 否 | 状态（0-正常 / 1-停用） |
| deptId | String | 否 | 部门 ID |
| pageNum | Integer | 否 | 页码 |
| pageSize | Integer | 否 | 每页数量 |

**前端调用：**

```typescript
import { listUser } from '@/api/system/user';

const res = await listUser({
  pageNum: 1,
  pageSize: 10,
  userName: 'admin',
  deptId: 100
});
```

---

### 1.2 获取用户详情

**接口地址：** `GET /system/user/{userId}`

**权限标识：** `system:user:query`

**前端调用：**

```typescript
import { getUser } from '@/api/system/user';

const res = await getUser(1);
```

---

### 1.3 新增用户

**接口地址：** `POST /system/user`

**权限标识：** `system:user:add`

**请求参数：**

```typescript
interface UserForm {
  userName: string;
  nickName: string;
  password: string;
  phonenumber: string;
  email: string;
  sex: string;
  deptId: string | number;
  postIds: (string | number)[];
  roleIds: (string | number)[];
  remark: string;
}
```

**前端调用：**

```typescript
import { addUser } from '@/api/system/user';

await addUser({
  userName: 'test',
  nickName: '测试用户',
  password: 'test123',
  phonenumber: '13800138000',
  deptId: 100,
  postIds: [1],
  roleIds: [2]
});
```

---

### 1.4 修改用户

**接口地址：** `PUT /system/user`

**权限标识：** `system:user:edit`

**前端调用：**

```typescript
import { updateUser } from '@/api/system/user';

await updateUser({
  userId: 2,
  nickName: '测试用户修改',
  phonenumber: '13900139000',
  deptId: 100
});
```

---

### 1.5 删除用户

**接口地址：** `DELETE /system/user/{userIds}`

**权限标识：** `system:user:remove`

**前端调用：**

```typescript
import { delUser } from '@/api/system/user';

await delUser([2, 3]);
```

---

### 1.6 重置密码

**接口地址：** `PUT /system/user/resetPwd`

**权限标识：** `system:user:resetPwd`

**请求头：** `isEncrypt: true, repeatSubmit: false`

**前端调用：**

```typescript
import { resetUserPwd } from '@/api/system/user';

await resetUserPwd(2, 'newpassword123');
```

---

### 1.7 修改用户状态

**接口地址：** `PUT /system/user/changeStatus`

**权限标识：** `system:user:edit`

**前端调用：**

```typescript
import { changeUserStatus } from '@/api/system/user';

await changeUserStatus(2, '1');
```

---

### 1.8 获取当前用户信息

**接口地址：** `GET /system/user/getInfo`

**前端调用：**

```typescript
import { getInfo } from '@/api/system/user';

const res = await getInfo();
```

---

### 1.9 查询部门树

**接口地址：** `GET /system/user/deptTree`

**前端调用：**

```typescript
import { deptTreeSelect } from '@/api/system/user';

const res = await deptTreeSelect();
```

---

## 二、错误码说明

| 错误码 | 说明 |
|-------|------|
| 200 | 成功 |
| 400 | 参数错误 |
| 401 | 未授权 |
| 403 | 权限不足 |
| 500 | 服务器错误 |

### 业务错误

| 错误信息 | 说明 |
|---------|------|
| 用户账号已存在 | 新增用户时账号重复 |
| 手机号码已存在 | 手机号重复 |
| 邮箱已存在 | 邮箱重复 |
| 不允许操作超级管理员 | 尝试修改/删除 userId=1 |
