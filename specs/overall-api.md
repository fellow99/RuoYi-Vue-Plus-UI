# 整体接口模型 (overall-api.md)

**版本：** 6.0.0
**最后更新：** 2026-08-10
**项目：** RuoYi-Vue-Plus-UI（前端）

> 本文档为前端视角的 API 接口契约清单，记录前端实际调用的所有后端 API 端点、请求格式与响应格式。
> 后端对应的 API 文档见 `RuoYi-Vue-Plus/specs/overall-api.md`。

---

## 一、API 基础配置

### 1.1 Axios 实例配置

| 配置项 | 值 | 说明 |
|--------|-----|------|
| baseURL | `/dev-api` | 由 `VITE_APP_BASE_API` 环境变量注入 |
| timeout | `50000` ms | 请求超时时间 |
| Content-Type | `application/json;charset=utf-8` | 默认请求头 |
| clientid 请求头 | `VITE_APP_CLIENT_ID` 环境变量 | 客户端标识，默认值 `e5cd7e4891bf95d1d19206ce24a7b32e` |

### 1.2 开发环境代理配置

开发模式下 Vite Dev Server 将 `/dev-api` 前缀的请求代理到后端：

| 配置项 | 值 |
|--------|-----|
| 代理目标 | `http://localhost:8080` |
| 路径重写 | 移除 `/dev-api` 前缀 |
| WebSocket | 启用（`ws: true`） |

### 1.3 请求参数序列化

GET 请求的 `params` 对象会被 Vue 生态惯用的 `tansParams()` 工具函数序列化为 URL query string 并直接拼接到 URL 上。

POST/PUT 请求默认以 JSON 格式发送请求体，除非数据是 `FormData` 实例（此时自动删除 `Content-Type` 头以让浏览器自动设置 `multipart/form-data`）。

---

## 二、认证机制

### 2.1 JWT Bearer Token

所有需要认证的请求自动携带 `Authorization` 请求头：

```
Authorization: Bearer <token>
```

Token 存储在 `localStorage` 中，key 为 `Admin-Token`。登录成功后从 `LoginResult.access_token` 获取。

请求头 `isToken: false` 的配置可以跳过 Token 注入（用于登录、注册、验证码等公开接口）。

### 2.2 请求体加密（RSA + AES）

当 `VITE_APP_ENCRYPT=true`（默认开启）且请求头 `isEncrypt: true` 时：

1. 客户端生成随机 AES 密钥
2. 请求体使用 AES 加密
3. AES 密钥使用 RSA 公钥加密后放入请求头 `encrypt-key`
4. 服务端使用 RSA 私钥解密得到 AES 密钥，再解密请求体

响应体解密同理：服务端用相同流程将加密后的响应返回，客户端用 RSA 私钥解密 AES 密钥后解密响应体。

涉及加密的接口：`/auth/login`、`/auth/register`、`/system/user/resetPwd`、`/system/user/profile/updatePwd`。

### 2.3 Token 过期处理

响应 `code === 401` 时触发重新登录对话框。用户可选择"重新登录"（跳转登录页并清除 Token）或"取消"（停留在当前页面）。

### 2.4 防重复提交

POST/PUT 请求默认开启防重复提交检测（可通过请求头 `repeatSubmit: false` 跳过）。同一 URL + 相同请求体在 500ms 内的重复提交会被拦截。

---

## 三、统一响应格式

### 3.1 单条数据

```json
{
  "code": 200,
  "msg": "操作成功",
  "data": { }
}
```

### 3.2 分页列表

```json
{
  "code": 200,
  "msg": "查询成功",
  "rows": [ ],
  "total": 100
}
```

### 3.3 二进制响应

`responseType: 'blob'` 或 `'arraybuffer'` 的请求直接返回原始二进制数据，不经过拦截器解析。

---

## 四、错误码系统

### 4.1 HTTP 业务码

| code | 含义 | 前端处理 |
|------|------|----------|
| 200 | 操作成功 | 正常返回 |
| 400 | 参数错误 | `ElNotification.error` 通知 |
| 401 | 未授权 / Token 失效 | 弹出重新登录对话框 |
| 403 | 无权限 | `ElNotification.error` 通知 |
| 404 | 资源不存在 | `ElNotification.error` 通知 |
| 500 | 服务器内部错误 | `ElMessage.error` 通知 |
| 601 | 系统警告消息 | `ElMessage.warning` 通知 |

### 4.2 前端自定义错误映射

```typescript
// src/utils/errorCode.ts
{
  '401': '认证失败，无法访问系统资源',
  '403': '当前操作没有权限',
  '404': '访问资源不存在',
  'default': '系统未知错误，请反馈给管理员'
}
```

### 4.3 网络错误统一提示

| 原始错误 | 前端展示 |
|----------|----------|
| `Network Error` | 后端接口连接异常 |
| `timeout` | 系统接口请求超时 |
| `Request failed with status code XXX` | 系统接口 XXX 异常 |

---

## 五、API 端点目录

### 5.1 认证模块 (Auth)

#### 5.1.1 登录

| 项目 | 内容 |
|------|------|
| **路径** | `/auth/login` |
| **方法** | POST |
| **用途** | 多方式登录（密码/短信/邮箱/社交/小程序） |
| **认证** | 无需 Token，开启请求体加密 |
| **请求体** | `{ username, password, rememberMe, socialCode, socialState, source, code, uuid, clientId, grantType }` |
| **响应体** | `{ code, msg, data: { access_token } }` |

#### 5.1.2 退出登录

| 项目 | 内容 |
|------|------|
| **路径** | `/auth/logout` |
| **方法** | POST |
| **用途** | 退出登录，关闭推送连接 |
| **认证** | 需要 Token |

#### 5.1.3 用户注册

| 项目 | 内容 |
|------|------|
| **路径** | `/auth/register` |
| **方法** | POST |
| **用途** | 新用户注册 |
| **认证** | 无需 Token，开启请求体加密 |
| **请求体** | `{ username, password, confirmPassword, code, uuid, userType, clientId, grantType }` |

#### 5.1.4 获取图片验证码

| 项目 | 内容 |
|------|------|
| **路径** | `/auth/code` |
| **方法** | GET |
| **用途** | 获取登录页图片验证码 |
| **认证** | 无需 Token |
| **响应体** | `{ captchaEnabled: boolean, uuid: string, img: string }` |

#### 5.1.5 社交登录回调

| 项目 | 内容 |
|------|------|
| **路径** | `/auth/social/callback` |
| **方法** | POST |
| **用途** | 第三方社交登录回调绑定 |
| **认证** | 无需 Token |
| **请求体** | `{ socialCode, socialState, source, clientId, grantType: 'social' }` |

#### 5.1.6 社交账号绑定跳转

| 项目 | 内容 |
|------|------|
| **路径** | `/auth/binding/{source}` |
| **方法** | GET |
| **用途** | 获取第三方平台授权跳转 URL |
| **认证** | 需要 Token |

#### 5.1.7 社交账号解绑

| 项目 | 内容 |
|------|------|
| **路径** | `/auth/unlock/{authId}` |
| **方法** | DELETE |
| **用途** | 解绑已绑定的社交账号 |

#### 5.1.8 获取当前用户信息

| 项目 | 内容 |
|------|------|
| **路径** | `/system/user/getInfo` |
| **方法** | GET |
| **用途** | 获取当前登录用户的详细信息（含角色、权限） |
| **响应体** | `{ user: UserVO, roles: string[], permissions: string[] }` |

#### 5.1.9 获取前端路由

| 项目 | 内容 |
|------|------|
| **路径** | `/system/menu/getRouters` |
| **方法** | GET |
| **用途** | 获取当前用户可访问的动态路由表（用于 addRoute） |

### 5.2 用户管理 (User)

#### 5.2.1 用户列表

| 项目 | 内容 |
|------|------|
| **路径** | `/system/user/list` |
| **方法** | GET |
| **用途** | 分页查询用户列表 |
| **请求参数** | `{ pageNum, pageSize, userName, nickName, phoneNumber, status, deptId, roleId }` |
| **响应体** | `{ rows: UserVO[], total }` |

#### 5.2.2 批量查询用户

| 项目 | 内容 |
|------|------|
| **路径** | `/system/user/optionselect?userIds=1,2,3` |
| **方法** | GET |
| **用途** | 通过 userIds 批量获取用户基础信息 |
| **响应体** | `UserVO[]` |

#### 5.2.3 用户详情

| 项目 | 内容 |
|------|------|
| **路径** | `/system/user/{userId}` |
| **方法** | GET |
| **用途** | 获取单个用户详细信息（含角色、岗位） |
| **响应体** | `{ user: UserVO, roles: RoleVO[], roleIds: string[], posts: PostVO[], postIds: string[], roleGroup, postGroup }` |

#### 5.2.4 新增用户

| 项目 | 内容 |
|------|------|
| **路径** | `/system/user` |
| **方法** | POST |
| **用途** | 新增系统用户 |
| **请求体** | `{ userName, nickName, password, deptId, phoneNumber, email, gender, status, postIds: string[], roleIds: string[], remark }` |

#### 5.2.5 修改用户

| 项目 | 内容 |
|------|------|
| **路径** | `/system/user` |
| **方法** | PUT |
| **用途** | 修改用户信息 |
| **请求体** | 同新增 |

#### 5.2.6 删除用户

| 项目 | 内容 |
|------|------|
| **路径** | `/system/user/{userIds}` |
| **方法** | DELETE |
| **用途** | 删除用户（支持批量，逗号分隔 ID） |

#### 5.2.7 重置用户密码

| 项目 | 内容 |
|------|------|
| **路径** | `/system/user/resetPwd` |
| **方法** | PUT |
| **用途** | 管理员重置指定用户密码 |
| **请求体** | `{ userId, password }` |
| **加密** | 开启请求体加密 |

#### 5.2.8 修改用户状态

| 项目 | 内容 |
|------|------|
| **路径** | `/system/user/changeStatus` |
| **方法** | PUT |
| **用途** | 启用/停用用户 |
| **请求体** | `{ userId, status }` |

#### 5.2.9 解锁用户

| 项目 | 内容 |
|------|------|
| **路径** | `/system/user/unlock/{userId}` |
| **方法** | GET |
| **用途** | 解锁被锁定的用户（登录失败次数过多后） |

#### 5.2.10 个人资料

| 项目 | 内容 |
|------|------|
| **路径** | `/system/user/profile` |
| **方法** | GET |
| **用途** | 获取当前登录用户的个人资料 |
| **响应体** | `UserInfoVO` |

#### 5.2.11 修改个人资料

| 项目 | 内容 |
|------|------|
| **路径** | `/system/user/profile` |
| **方法** | PUT |
| **用途** | 修改个人基本信息 |
| **请求体** | `{ nickName, phoneNumber, email, gender, avatar }` |

#### 5.2.12 修改个人密码

| 项目 | 内容 |
|------|------|
| **路径** | `/system/user/profile/updatePwd` |
| **方法** | PUT |
| **用途** | 当前用户修改自己的登录密码 |
| **请求体** | `{ oldPassword, newPassword }` |
| **加密** | 开启请求体加密 |

#### 5.2.13 查询用户授权角色

| 项目 | 内容 |
|------|------|
| **路径** | `/system/user/authRole/{userId}` |
| **方法** | GET |
| **用途** | 查询指定用户的角色分配情况 |
| **响应体** | `{ user: UserVO, roles: RoleVO[] }` |

#### 5.2.14 保存用户授权角色

| 项目 | 内容 |
|------|------|
| **路径** | `/system/user/authRole` |
| **方法** | PUT |
| **用途** | 为用户分配角色 |
| **请求参数** | `{ userId, roleIds }` |

#### 5.2.15 部门下用户列表

| 项目 | 内容 |
|------|------|
| **路径** | `/system/user/list/dept/{deptId}` |
| **方法** | GET |
| **用途** | 查询指定部门下的所有用户 |
| **响应体** | `UserVO[]` |

#### 5.2.16 部门树（用户管理用）

| 项目 | 内容 |
|------|------|
| **路径** | `/system/user/deptTree` |
| **方法** | GET |
| **用途** | 获取部门树结构（用于用户管理筛选） |
| **响应体** | `DeptTreeVO[]` |

### 5.3 角色管理 (Role)

#### 5.3.1 角色列表

| 项目 | 内容 |
|------|------|
| **路径** | `/system/role/list` |
| **方法** | GET |
| **用途** | 分页查询角色列表 |
| **请求参数** | `{ pageNum, pageSize, roleName, roleKey, status }` |
| **响应体** | `{ rows: RoleVO[], total }` |

#### 5.3.2 批量查询角色

| 项目 | 内容 |
|------|------|
| **路径** | `/system/role/optionselect?roleIds=1,2,3` |
| **方法** | GET |
| **用途** | 通过 roleIds 批量获取角色信息 |
| **响应体** | `RoleVO[]` |

#### 5.3.3 角色详情

| 项目 | 内容 |
|------|------|
| **路径** | `/system/role/{roleId}` |
| **方法** | GET |
| **用途** | 获取角色详细信息 |

#### 5.3.4 新增角色

| 项目 | 内容 |
|------|------|
| **路径** | `/system/role` |
| **方法** | POST |
| **用途** | 新增角色 |

#### 5.3.5 修改角色基础信息

| 项目 | 内容 |
|------|------|
| **路径** | `/system/role` |
| **方法** | PUT |
| **用途** | 修改角色基础信息 |

#### 5.3.6 修改角色权限

| 项目 | 内容 |
|------|------|
| **路径** | `/system/role/permission` |
| **方法** | PUT |
| **用途** | 修改角色的菜单权限和数据权限 |
| **请求体** | `{ roleId, menuIds, deptIds, dataScope, menuCheckStrictly, deptCheckStrictly }` |

#### 5.3.7 修改角色状态

| 项目 | 内容 |
|------|------|
| **路径** | `/system/role/changeStatus` |
| **方法** | PUT |
| **用途** | 启用/停用角色 |
| **请求体** | `{ roleId, status }` |

#### 5.3.8 删除角色

| 项目 | 内容 |
|------|------|
| **路径** | `/system/role/{roleIds}` |
| **方法** | DELETE |
| **用途** | 删除角色（支持批量） |

#### 5.3.9 已分配用户列表

| 项目 | 内容 |
|------|------|
| **路径** | `/system/role/authUser/allocatedList` |
| **方法** | GET |
| **用途** | 查询角色已分配的用户列表 |
| **请求参数** | `UserQuery` |
| **响应体** | `{ rows: UserVO[], total }` |

#### 5.3.10 未分配用户列表

| 项目 | 内容 |
|------|------|
| **路径** | `/system/role/authUser/unallocatedList` |
| **方法** | GET |
| **用途** | 查询角色未分配的用户列表 |
| **请求参数** | `UserQuery` |
| **响应体** | `{ rows: UserVO[], total }` |

#### 5.3.11 取消用户授权

| 项目 | 内容 |
|------|------|
| **路径** | `/system/role/authUser/cancel` |
| **方法** | PUT |
| **用途** | 取消指定用户的角色授权 |

#### 5.3.12 批量取消用户授权

| 项目 | 内容 |
|------|------|
| **路径** | `/system/role/authUser/cancelAll` |
| **方法** | PUT |
| **用途** | 批量取消用户角色授权 |

#### 5.3.13 批量授权用户

| 项目 | 内容 |
|------|------|
| **路径** | `/system/role/authUser/selectAll` |
| **方法** | PUT |
| **用途** | 批量为用户分配角色 |

#### 5.3.14 角色部门树

| 项目 | 内容 |
|------|------|
| **路径** | `/system/role/deptTree/{roleId}` |
| **方法** | GET |
| **用途** | 根据角色 ID 查询部门树（含已选中节点） |
| **响应体** | `{ checkedKeys: string[], depts: DeptTreeOption[] }` |

### 5.4 部门管理 (Dept)

#### 5.4.1 部门列表

| 项目 | 内容 |
|------|------|
| **路径** | `/system/dept/list` |
| **方法** | GET |
| **用途** | 查询部门列表（树形结构） |
| **请求参数** | `{ deptName, deptCategory, status }` |
| **响应体** | `DeptVO[]`（嵌套树） |

#### 5.4.2 批量查询部门

| 项目 | 内容 |
|------|------|
| **路径** | `/system/dept/optionselect?deptIds=1,2,3` |
| **方法** | GET |
| **用途** | 通过 deptIds 批量获取部门 |
| **响应体** | `DeptVO[]` |

#### 5.4.3 部门列表（排除子节点）

| 项目 | 内容 |
|------|------|
| **路径** | `/system/dept/list/exclude/{deptId}` |
| **方法** | GET |
| **用途** | 查询部门列表时排除指定节点的子节点（用于上级部门选择） |

#### 5.4.4 部门详情

| 项目 | 内容 |
|------|------|
| **路径** | `/system/dept/{deptId}` |
| **方法** | GET |
| **用途** | 获取部门详细信息 |

#### 5.4.5 新增部门

| 项目 | 内容 |
|------|------|
| **路径** | `/system/dept` |
| **方法** | POST |
| **用途** | 新增部门 |

#### 5.4.6 修改部门

| 项目 | 内容 |
|------|------|
| **路径** | `/system/dept` |
| **方法** | PUT |
| **用途** | 修改部门信息 |

#### 5.4.7 删除部门

| 项目 | 内容 |
|------|------|
| **路径** | `/system/dept/{deptId}` |
| **方法** | DELETE |
| **用途** | 删除部门 |

### 5.5 岗位管理 (Post)

#### 5.5.1 岗位列表

| 项目 | 内容 |
|------|------|
| **路径** | `/system/post/list` |
| **方法** | GET |
| **用途** | 分页查询岗位列表 |
| **请求参数** | `{ pageNum, pageSize, deptId, postCode, postName, postCategory, status }` |
| **响应体** | `{ rows: PostVO[], total }` |

#### 5.5.2 岗位详情

| 项目 | 内容 |
|------|------|
| **路径** | `/system/post/{postId}` |
| **方法** | GET |
| **用途** | 获取岗位详细信息 |

#### 5.5.3 岗位选择列表

| 项目 | 内容 |
|------|------|
| **路径** | `/system/post/optionselect` |
| **方法** | GET |
| **用途** | 获取岗位下拉选择列表 |
| **请求参数** | `{ deptId, postIds }` |

#### 5.5.4 新增岗位

| 项目 | 内容 |
|------|------|
| **路径** | `/system/post` |
| **方法** | POST |
| **用途** | 新增岗位 |

#### 5.5.5 修改岗位

| 项目 | 内容 |
|------|------|
| **路径** | `/system/post` |
| **方法** | PUT |
| **用途** | 修改岗位信息 |

#### 5.5.6 删除岗位

| 项目 | 内容 |
|------|------|
| **路径** | `/system/post/{postIds}` |
| **方法** | DELETE |
| **用途** | 删除岗位（支持批量） |

#### 5.5.7 部门树（岗位管理用）

| 项目 | 内容 |
|------|------|
| **路径** | `/system/post/deptTree` |
| **方法** | GET |
| **用途** | 获取部门树结构（用于岗位管理筛选） |
| **响应体** | `DeptTreeVO[]` |

### 5.6 菜单管理 (Menu)

#### 5.6.1 菜单列表

| 项目 | 内容 |
|------|------|
| **路径** | `/system/menu/list` |
| **方法** | GET |
| **用途** | 查询菜单列表（树形结构） |
| **请求参数** | `{ keywords, menuName, status }` |
| **响应体** | `MenuVO[]`（嵌套树） |

#### 5.6.2 菜单详情

| 项目 | 内容 |
|------|------|
| **路径** | `/system/menu/{menuId}` |
| **方法** | GET |
| **用途** | 获取菜单详细信息 |

#### 5.6.3 菜单下拉树

| 项目 | 内容 |
|------|------|
| **路径** | `/system/menu/treeselect` |
| **方法** | GET |
| **用途** | 获取菜单下拉树结构（用于上级菜单选择） |
| **响应体** | `MenuTreeOption[]` |

#### 5.6.4 角色菜单树

| 项目 | 内容 |
|------|------|
| **路径** | `/system/menu/roleMenuTreeselect/{roleId}` |
| **方法** | GET |
| **用途** | 根据角色 ID 获取菜单树（含已选中节点） |
| **响应体** | `{ menus: MenuTreeOption[], checkedKeys: (string|number)[] }` |

#### 5.6.5 新增菜单

| 项目 | 内容 |
|------|------|
| **路径** | `/system/menu` |
| **方法** | POST |
| **用途** | 新增菜单/按钮 |

#### 5.6.6 修改菜单

| 项目 | 内容 |
|------|------|
| **路径** | `/system/menu` |
| **方法** | PUT |
| **用途** | 修改菜单/按钮信息 |

#### 5.6.7 删除菜单

| 项目 | 内容 |
|------|------|
| **路径** | `/system/menu/{menuId}` |
| **方法** | DELETE |
| **用途** | 删除单个菜单 |

#### 5.6.8 级联删除菜单

| 项目 | 内容 |
|------|------|
| **路径** | `/system/menu/cascade/{menuIds}` |
| **方法** | DELETE |
| **用途** | 级联删除菜单及其子菜单 |

### 5.7 字典管理 (Dict)

#### 5.7.1 字典类型列表

| 项目 | 内容 |
|------|------|
| **路径** | `/system/dict/type/list` |
| **方法** | GET |
| **用途** | 分页查询字典类型列表 |
| **请求参数** | `{ pageNum, pageSize, dictName, dictType }` |
| **响应体** | `{ rows: DictTypeVO[], total }` |

#### 5.7.2 字典类型详情

| 项目 | 内容 |
|------|------|
| **路径** | `/system/dict/type/{dictId}` |
| **方法** | GET |
| **用途** | 获取字典类型详细信息 |

#### 5.7.3 新增字典类型

| 项目 | 内容 |
|------|------|
| **路径** | `/system/dict/type` |
| **方法** | POST |
| **用途** | 新增字典类型 |

#### 5.7.4 修改字典类型

| 项目 | 内容 |
|------|------|
| **路径** | `/system/dict/type` |
| **方法** | PUT |
| **用途** | 修改字典类型 |

#### 5.7.5 删除字典类型

| 项目 | 内容 |
|------|------|
| **路径** | `/system/dict/type/{dictIds}` |
| **方法** | DELETE |
| **用途** | 删除字典类型（支持批量） |

#### 5.7.6 刷新字典缓存

| 项目 | 内容 |
|------|------|
| **路径** | `/system/dict/type/refreshCache` |
| **方法** | DELETE |
| **用途** | 刷新 Redis 字典缓存 |

#### 5.7.7 字典类型下拉列表

| 项目 | 内容 |
|------|------|
| **路径** | `/system/dict/type/optionselect` |
| **方法** | GET |
| **用途** | 获取所有字典类型下拉列表 |

#### 5.7.8 字典数据列表

| 项目 | 内容 |
|------|------|
| **路径** | `/system/dict/data/list` |
| **方法** | GET |
| **用途** | 分页查询字典数据 |
| **请求参数** | `{ pageNum, pageSize, dictName, dictType, dictLabel }` |
| **响应体** | `{ rows: DictDataVO[], total }` |

#### 5.7.9 按类型查字典数据

| 项目 | 内容 |
|------|------|
| **路径** | `/system/dict/data/type/{dictType}` |
| **方法** | GET |
| **用途** | 根据字典类型查询所有字典数据（无分页，用于前端下拉选项） |
| **响应体** | `DictDataVO[]` |

#### 5.7.10 字典数据详情

| 项目 | 内容 |
|------|------|
| **路径** | `/system/dict/data/{dictCode}` |
| **方法** | GET |
| **用途** | 获取字典数据详细信息 |

#### 5.7.11 新增字典数据

| 项目 | 内容 |
|------|------|
| **路径** | `/system/dict/data` |
| **方法** | POST |
| **用途** | 新增字典数据 |

#### 5.7.12 修改字典数据

| 项目 | 内容 |
|------|------|
| **路径** | `/system/dict/data` |
| **方法** | PUT |
| **用途** | 修改字典数据 |

#### 5.7.13 删除字典数据

| 项目 | 内容 |
|------|------|
| **路径** | `/system/dict/data/{dictCodes}` |
| **方法** | DELETE |
| **用途** | 删除字典数据（支持批量） |

### 5.8 参数配置 (Config)

#### 5.8.1 参数列表

| 项目 | 内容 |
|------|------|
| **路径** | `/system/config/list` |
| **方法** | GET |
| **用途** | 分页查询系统参数列表 |
| **请求参数** | `{ pageNum, pageSize, configName, configKey, configType }` |
| **响应体** | `{ rows: ConfigVO[], total }` |

#### 5.8.2 参数详情

| 项目 | 内容 |
|------|------|
| **路径** | `/system/config/{configId}` |
| **方法** | GET |
| **用途** | 获取参数详细信息 |

#### 5.8.3 按键名查参数

| 项目 | 内容 |
|------|------|
| **路径** | `/system/config/configKey/{configKey}` |
| **方法** | GET |
| **用途** | 根据 configKey 查询参数值 |

#### 5.8.4 新增参数

| 项目 | 内容 |
|------|------|
| **路径** | `/system/config` |
| **方法** | POST |
| **用途** | 新增参数配置 |

#### 5.8.5 修改参数

| 项目 | 内容 |
|------|------|
| **路径** | `/system/config` |
| **方法** | PUT |
| **用途** | 修改参数配置 |

#### 5.8.6 按键名修改参数

| 项目 | 内容 |
|------|------|
| **路径** | `/system/config/updateByKey` |
| **方法** | PUT |
| **用途** | 根据 configKey 直接修改参数值 |
| **请求体** | `{ configKey, configValue }` |

#### 5.8.7 删除参数

| 项目 | 内容 |
|------|------|
| **路径** | `/system/config/{configIds}` |
| **方法** | DELETE |
| **用途** | 删除参数配置（支持批量） |

#### 5.8.8 刷新参数缓存

| 项目 | 内容 |
|------|------|
| **路径** | `/system/config/refreshCache` |
| **方法** | DELETE |
| **用途** | 刷新 Redis 参数缓存 |

### 5.9 通知公告 (Notice)

#### 5.9.1 通知列表

| 项目 | 内容 |
|------|------|
| **路径** | `/system/notice/list` |
| **方法** | GET |
| **用途** | 分页查询通知公告列表 |
| **请求参数** | `{ pageNum, pageSize, noticeTitle, createByName, status, noticeType }` |
| **响应体** | `{ rows: NoticeVO[], total }` |

#### 5.9.2 通知详情

| 项目 | 内容 |
|------|------|
| **路径** | `/system/notice/{noticeId}` |
| **方法** | GET |
| **用途** | 获取通知公告详细信息 |

#### 5.9.3 新增通知

| 项目 | 内容 |
|------|------|
| **路径** | `/system/notice` |
| **方法** | POST |
| **用途** | 新增通知公告（发布后实时推送给在线用户） |

#### 5.9.4 修改通知

| 项目 | 内容 |
|------|------|
| **路径** | `/system/notice` |
| **方法** | PUT |
| **用途** | 修改通知公告 |

#### 5.9.5 删除通知

| 项目 | 内容 |
|------|------|
| **路径** | `/system/notice/{noticeIds}` |
| **方法** | DELETE |
| **用途** | 删除通知公告（支持批量） |

### 5.10 客户端管理 (Client)

#### 5.10.1 客户端列表

| 项目 | 内容 |
|------|------|
| **路径** | `/system/client/list` |
| **方法** | GET |
| **用途** | 分页查询 OAuth2 客户端列表 |
| **请求参数** | `{ pageNum, pageSize, clientId, clientKey, grantType, deviceType, status }` |
| **响应体** | `{ rows: ClientVO[], total }` |

#### 5.10.2 客户端详情

| 项目 | 内容 |
|------|------|
| **路径** | `/system/client/{id}` |
| **方法** | GET |
| **用途** | 获取客户端详细信息 |

#### 5.10.3 新增客户端

| 项目 | 内容 |
|------|------|
| **路径** | `/system/client` |
| **方法** | POST |
| **用途** | 新增 OAuth2 客户端 |

#### 5.10.4 修改客户端

| 项目 | 内容 |
|------|------|
| **路径** | `/system/client` |
| **方法** | PUT |
| **用途** | 修改客户端信息 |

#### 5.10.5 删除客户端

| 项目 | 内容 |
|------|------|
| **路径** | `/system/client/{id}` |
| **方法** | DELETE |
| **用途** | 删除客户端（支持批量） |

#### 5.10.6 修改客户端状态

| 项目 | 内容 |
|------|------|
| **路径** | `/system/client/changeStatus` |
| **方法** | PUT |
| **用途** | 启用/停用客户端 |
| **请求体** | `{ clientId, status }` |

### 5.11 对象存储文件管理 (OSS)

#### 5.11.1 文件列表

| 项目 | 内容 |
|------|------|
| **路径** | `/resource/oss/list` |
| **方法** | GET |
| **用途** | 分页查询已上传的文件列表 |
| **请求参数** | `{ pageNum, pageSize, fileName, originalName, fileSuffix, service, createTime, orderByColumn, isAsc }` |
| **响应体** | `{ rows: OssVO[], total }` |

#### 5.11.2 批量查询文件

| 项目 | 内容 |
|------|------|
| **路径** | `/resource/oss/listByIds/{ossIds}` |
| **方法** | GET |
| **用途** | 通过 ossId 批量获取文件信息 |
| **响应体** | `OssVO[]` |

#### 5.11.3 上传文件

| 项目 | 内容 |
|------|------|
| **路径** | `/resource/oss/upload` |
| **方法** | POST |
| **用途** | 上传文件到对象存储（MinIO/RustFS/S3） |
| **请求体** | `FormData`（multipart/form-data） |
| **响应体** | `{ url: string, fileName: string, ossId: string }` |

#### 5.11.4 删除文件

| 项目 | 内容 |
|------|------|
| **路径** | `/resource/oss/{ossIds}` |
| **方法** | DELETE |
| **用途** | 删除已上传的文件（支持批量） |

### 5.12 对象存储配置管理 (OSS Config)

#### 5.12.1 配置列表

| 项目 | 内容 |
|------|------|
| **路径** | `/resource/oss/config/list` |
| **方法** | GET |
| **用途** | 分页查询对象存储配置列表 |
| **请求参数** | `{ pageNum, pageSize, configKey, bucketName, status }` |
| **响应体** | `{ rows: OssConfigVO[], total }` |

#### 5.12.2 配置详情

| 项目 | 内容 |
|------|------|
| **路径** | `/resource/oss/config/{ossConfigId}` |
| **方法** | GET |
| **用途** | 获取对象存储配置详细信息 |

#### 5.12.3 新增配置

| 项目 | 内容 |
|------|------|
| **路径** | `/resource/oss/config` |
| **方法** | POST |
| **用途** | 新增对象存储配置 |

#### 5.12.4 修改配置

| 项目 | 内容 |
|------|------|
| **路径** | `/resource/oss/config` |
| **方法** | PUT |
| **用途** | 修改对象存储配置 |

#### 5.12.5 删除配置

| 项目 | 内容 |
|------|------|
| **路径** | `/resource/oss/config/{ossConfigId}` |
| **方法** | DELETE |
| **用途** | 删除对象存储配置（支持批量） |

#### 5.12.6 修改配置状态

| 项目 | 内容 |
|------|------|
| **路径** | `/resource/oss/config/changeStatus` |
| **方法** | PUT |
| **用途** | 启用/停用对象存储配置 |
| **请求体** | `{ ossConfigId, status, configKey }` |

### 5.13 社交认证 (Social)

#### 5.13.1 授权列表

| 项目 | 内容 |
|------|------|
| **路径** | `/system/social/list` |
| **方法** | GET |
| **用途** | 获取当前用户已绑定的社交账号列表 |

### 5.14 消息推送 (Message)

#### 5.14.1 消息盒子

| 项目 | 内容 |
|------|------|
| **路径** | `/resource/message/box` |
| **方法** | GET |
| **用途** | 获取用户消息盒子（系统消息、通知消息、工作流消息） |
| **响应体** | `{ systemList: MessageVO[], noticeList: MessageVO[], workflowList: MessageVO[] }` |

#### 5.14.2 SSE 连接关闭

| 项目 | 内容 |
|------|------|
| **路径** | `/resource/message/close` |
| **方法** | GET |
| **用途** | 退出登录时关闭服务端 SSE 连接 |

---

### 5.15 操作日志 (OperLog)

#### 5.15.1 日志列表

| 项目 | 内容 |
|------|------|
| **路径** | `/monitor/operlog/list` |
| **方法** | GET |
| **用途** | 分页查询操作日志 |
| **请求参数** | `{ pageNum, pageSize, operIp, title, operName, userId, deptId, clientKey, deviceType, browser, os, businessType, status, orderByColumn, isAsc }` |
| **响应体** | `{ rows: OperLogVO[], total }` |

#### 5.15.2 删除日志

| 项目 | 内容 |
|------|------|
| **路径** | `/monitor/operlog/{operIds}` |
| **方法** | DELETE |
| **用途** | 删除操作日志（支持批量） |

#### 5.15.3 清空日志

| 项目 | 内容 |
|------|------|
| **路径** | `/monitor/operlog/clean` |
| **方法** | DELETE |
| **用途** | 清空所有操作日志 |

### 5.16 登录日志 (LoginInfo)

#### 5.16.1 日志列表

| 项目 | 内容 |
|------|------|
| **路径** | `/monitor/loginInfo/list` |
| **方法** | GET |
| **用途** | 分页查询登录日志 |
| **请求参数** | `{ pageNum, pageSize, ipaddr, userName, status, orderByColumn, isAsc }` |
| **响应体** | `{ rows: LoginInfoVO[], total }` |

#### 5.16.2 删除日志

| 项目 | 内容 |
|------|------|
| **路径** | `/monitor/loginInfo/{infoIds}` |
| **方法** | DELETE |
| **用途** | 删除登录日志（支持批量） |

#### 5.16.3 解锁用户

| 项目 | 内容 |
|------|------|
| **路径** | `/monitor/loginInfo/unlock/{userName}` |
| **方法** | GET |
| **用途** | 解锁被锁定的用户（登录失败次数过多） |

#### 5.16.4 清空日志

| 项目 | 内容 |
|------|------|
| **路径** | `/monitor/loginInfo/clean` |
| **方法** | DELETE |
| **用途** | 清空所有登录日志 |

### 5.17 在线用户 (Online)

#### 5.17.1 在线用户列表

| 项目 | 内容 |
|------|------|
| **路径** | `/monitor/online/list` |
| **方法** | GET |
| **用途** | 分页查询当前在线用户 |
| **请求参数** | `{ pageNum, pageSize, ipaddr, userName }` |
| **响应体** | `{ rows: OnlineVO[], total }` |

#### 5.17.2 强制下线

| 项目 | 内容 |
|------|------|
| **路径** | `/monitor/online/{tokenId}` |
| **方法** | DELETE |
| **用途** | 管理员强制踢出指定在线用户 |

#### 5.17.3 当前用户在线设备

| 项目 | 内容 |
|------|------|
| **路径** | `/monitor/online` |
| **方法** | GET |
| **用途** | 获取当前登录用户的所有在线设备 |

#### 5.17.4 下线指定设备

| 项目 | 内容 |
|------|------|
| **路径** | `/monitor/online/myself/{tokenId}` |
| **方法** | DELETE |
| **用途** | 当前用户下线自己的指定设备 |

### 5.18 缓存监控 (Cache)

#### 5.18.1 缓存信息

| 项目 | 内容 |
|------|------|
| **路径** | `/monitor/cache` |
| **方法** | GET |
| **用途** | 获取 Redis 缓存监控信息（命令统计、数据库大小、服务器信息） |
| **响应体** | `{ commandStats: [{ name, value }], dbSize: number, info: Record<string, string> }` |

### 5.19 代码生成 (Gen)

#### 5.19.1 生成表列表

| 项目 | 内容 |
|------|------|
| **路径** | `/tool/gen/list` |
| **方法** | GET |
| **用途** | 分页查询已导入的代码生成业务表 |
| **请求参数** | `{ pageNum, pageSize, tableName, tableComment, dataName }` |
| **响应体** | `{ rows: TableVO[], total }` |

#### 5.19.2 数据库表列表

| 项目 | 内容 |
|------|------|
| **路径** | `/tool/gen/db/list` |
| **方法** | GET |
| **用途** | 分页查询数据库中可导入的表 |
| **请求参数** | `{ pageNum, pageSize, dataName, tableName, tableComment }` |
| **响应体** | `{ rows: DbTableVO[], total }` |

#### 5.19.3 生成表详情

| 项目 | 内容 |
|------|------|
| **路径** | `/tool/gen/{tableId}` |
| **方法** | GET |
| **用途** | 获取代码生成表的字段配置详情 |
| **响应体** | `{ info: DbTableVO, rows: DbColumnVO[] }` |

#### 5.19.4 修改生成配置

| 项目 | 内容 |
|------|------|
| **路径** | `/tool/gen` |
| **方法** | PUT |
| **用途** | 修改代码生成的表字段配置 |
| **请求体** | `DbTableForm`（含 columns、params 等完整配置） |

#### 5.19.5 导入表

| 项目 | 内容 |
|------|------|
| **路径** | `/tool/gen/importTable` |
| **方法** | POST |
| **用途** | 从数据库导入表结构到代码生成器 |
| **请求参数** | `{ tables: string, dataName: string }` |

#### 5.19.6 预览代码

| 项目 | 内容 |
|------|------|
| **路径** | `/tool/gen/preview/{tableId}` |
| **方法** | GET |
| **用途** | 预览生成的代码 |

#### 5.19.7 删除生成表

| 项目 | 内容 |
|------|------|
| **路径** | `/tool/gen/{tableId}` |
| **方法** | DELETE |
| **用途** | 删除代码生成业务表（支持批量） |

#### 5.19.8 同步数据库

| 项目 | 内容 |
|------|------|
| **路径** | `/tool/gen/synchDb/{tableId}` |
| **方法** | GET |
| **用途** | 将数据库表结构变更同步到代码生成配置 |

#### 5.19.9 获取数据源名称

| 项目 | 内容 |
|------|------|
| **路径** | `/tool/gen/getDataNames` |
| **方法** | GET |
| **用途** | 获取可用的数据源名称列表 |

### 5.20 工作流 - 流程分类 (Workflow Category)

#### 5.20.1 分类列表

| 项目 | 内容 |
|------|------|
| **路径** | `/workflow/category/list` |
| **方法** | GET |
| **用途** | 查询流程分类列表 |
| **请求参数** | `{ categoryName }` |
| **响应体** | `CategoryVO[]`（嵌套树） |

#### 5.20.2 分类详情

| 项目 | 内容 |
|------|------|
| **路径** | `/workflow/category/{categoryId}` |
| **方法** | GET |
| **用途** | 获取流程分类详细信息 |

#### 5.20.3 分类树

| 项目 | 内容 |
|------|------|
| **路径** | `/workflow/category/categoryTree` |
| **方法** | GET |
| **用途** | 获取流程分类树结构 |
| **响应体** | `CategoryTreeVO[]` |

#### 5.20.4 新增分类

| 项目 | 内容 |
|------|------|
| **路径** | `/workflow/category` |
| **方法** | POST |
| **用途** | 新增流程分类 |

#### 5.20.5 修改分类

| 项目 | 内容 |
|------|------|
| **路径** | `/workflow/category` |
| **方法** | PUT |
| **用途** | 修改流程分类 |

#### 5.20.6 删除分类

| 项目 | 内容 |
|------|------|
| **路径** | `/workflow/category/{categoryId}` |
| **方法** | DELETE |
| **用途** | 删除流程分类（支持批量） |

### 5.21 工作流 - 流程定义 (Workflow Definition)

#### 5.21.1 定义列表

| 项目 | 内容 |
|------|------|
| **路径** | `/workflow/definition/list` |
| **方法** | GET |
| **用途** | 分页查询已发布的流程定义列表 |
| **请求参数** | `{ pageNum, pageSize, flowCode, flowName, category, isPublish }` |
| **响应体** | `{ rows: FlowDefinitionVo[], total }` |

#### 5.21.2 未发布列表

| 项目 | 内容 |
|------|------|
| **路径** | `/workflow/definition/unPublishList` |
| **方法** | GET |
| **用途** | 查询未发布的流程定义列表 |

#### 5.21.3 定义详情

| 项目 | 内容 |
|------|------|
| **路径** | `/workflow/definition/{id}` |
| **方法** | GET |
| **用途** | 获取流程定义详细信息 |

#### 5.21.4 新增定义

| 项目 | 内容 |
|------|------|
| **路径** | `/workflow/definition` |
| **方法** | POST |
| **用途** | 新增流程定义 |

#### 5.21.5 修改定义

| 项目 | 内容 |
|------|------|
| **路径** | `/workflow/definition` |
| **方法** | PUT |
| **用途** | 修改流程定义信息 |

#### 5.21.6 删除定义

| 项目 | 内容 |
|------|------|
| **路径** | `/workflow/definition/{id}` |
| **方法** | DELETE |
| **用途** | 删除流程定义（支持批量） |

#### 5.21.7 发布定义

| 项目 | 内容 |
|------|------|
| **路径** | `/workflow/definition/publish/{id}` |
| **方法** | PUT |
| **用途** | 发布流程定义 |

#### 5.21.8 取消发布

| 项目 | 内容 |
|------|------|
| **路径** | `/workflow/definition/unPublish/{id}` |
| **方法** | PUT |
| **用途** | 取消发布流程定义 |

#### 5.21.9 导入流程定义

| 项目 | 内容 |
|------|------|
| **路径** | `/workflow/definition/importDef` |
| **方法** | POST |
| **用途** | 通过 ZIP 或 XML 导入流程定义 |
| **请求体** | `FormData`（含文件） |

#### 5.21.10 获取流程设计 XML

| 项目 | 内容 |
|------|------|
| **路径** | `/workflow/definition/xmlString/{id}` |
| **方法** | GET |
| **用途** | 获取流程定义的 XML 字符串（用于流程设计器） |

#### 5.21.11 获取流程图 XML

| 项目 | 内容 |
|------|------|
| **路径** | `/workflow/definition/definitionXml/{definitionId}` |
| **方法** | GET |
| **用途** | 获取流程定义的历史流程图 XML |
| **响应体** | `{ xml: string[], xmlStr: string }` |

#### 5.21.12 挂起/激活

| 项目 | 内容 |
|------|------|
| **路径** | `/workflow/definition/active/{definitionId}` |
| **方法** | PUT |
| **用途** | 挂起或激活流程定义 |
| **请求参数** | `{ active: boolean }` |

#### 5.21.13 复制定义

| 项目 | 内容 |
|------|------|
| **路径** | `/workflow/definition/copy/{id}` |
| **方法** | POST |
| **用途** | 复制流程定义 |

### 5.22 工作流 - 流程实例 (Workflow Instance)

#### 5.22.1 运行中实例列表

| 项目 | 内容 |
|------|------|
| **路径** | `/workflow/instance/pageByRunning` |
| **方法** | GET |
| **用途** | 分页查询运行中的流程实例 |
| **请求参数** | `{ pageNum, pageSize, category, flowCode, flowName, businessId, createByIds }` |
| **响应体** | `{ rows: FlowInstanceVO[], total }` |

#### 5.22.2 已完成实例列表

| 项目 | 内容 |
|------|------|
| **路径** | `/workflow/instance/pageByFinish` |
| **方法** | GET |
| **用途** | 分页查询已完成的流程实例 |

#### 5.22.3 当前用户单据

| 项目 | 内容 |
|------|------|
| **路径** | `/workflow/instance/pageByCurrent` |
| **方法** | GET |
| **用途** | 分页查询当前登录人发起的单据 |

#### 5.22.4 历史流程图

| 项目 | 内容 |
|------|------|
| **路径** | `/workflow/instance/flowHisTaskList/{businessId}` |
| **方法** | GET |
| **用途** | 通过业务 ID 获取历史流程任务节点图 |

#### 5.22.5 撤销流程

| 项目 | 内容 |
|------|------|
| **路径** | `/workflow/instance/cancelProcessApply` |
| **方法** | PUT |
| **用途** | 撤销已发起的流程申请 |

#### 5.22.6 获取流程变量

| 项目 | 内容 |
|------|------|
| **路径** | `/workflow/instance/instanceVariable/{instanceId}` |
| **方法** | GET |
| **用途** | 获取流程实例变量 |

#### 5.22.7 删除运行中实例

| 项目 | 内容 |
|------|------|
| **路径** | `/workflow/instance/deleteByInstanceIds/{instanceIds}` |
| **方法** | DELETE |
| **用途** | 删除运行中流程实例（支持批量） |

#### 5.22.8 删除历史实例

| 项目 | 内容 |
|------|------|
| **路径** | `/workflow/instance/deleteHisByInstanceIds/{instanceIds}` |
| **方法** | DELETE |
| **用途** | 删除历史流程实例（支持批量） |

#### 5.22.9 作废流程

| 项目 | 内容 |
|------|------|
| **路径** | `/workflow/instance/invalid` |
| **方法** | POST |
| **用途** | 作废流程实例 |

#### 5.22.10 修改流程变量

| 项目 | 内容 |
|------|------|
| **路径** | `/workflow/instance/updateVariable` |
| **方法** | PUT |
| **用途** | 修改流程实例变量 |

### 5.23 工作流 - 流程任务 (Workflow Task)

#### 5.23.1 待办任务列表

| 项目 | 内容 |
|------|------|
| **路径** | `/workflow/task/pageByTaskWait` |
| **方法** | GET |
| **用途** | 分页查询当前用户的待办任务 |
| **请求参数** | `{ pageNum, pageSize, nodeName, flowCode, flowName, createByIds }` |
| **响应体** | `{ rows: FlowTaskVO[], total }` |

#### 5.23.2 已办任务列表

| 项目 | 内容 |
|------|------|
| **路径** | `/workflow/task/pageByTaskFinish` |
| **方法** | GET |
| **用途** | 分页查询当前用户的已办任务 |

#### 5.23.3 抄送列表

| 项目 | 内容 |
|------|------|
| **路径** | `/workflow/task/pageByTaskCopy` |
| **方法** | GET |
| **用途** | 分页查询当前用户的抄送列表 |

#### 5.23.4 全部待办任务

| 项目 | 内容 |
|------|------|
| **路径** | `/workflow/task/pageByAllTaskWait` |
| **方法** | GET |
| **用途** | 查询所有待办任务（管理员视角） |

#### 5.23.5 全部已办任务

| 项目 | 内容 |
|------|------|
| **路径** | `/workflow/task/pageByAllTaskFinish` |
| **方法** | GET |
| **用途** | 查询所有已办任务（管理员视角） |

#### 5.23.6 启动流程

| 项目 | 内容 |
|------|------|
| **路径** | `/workflow/task/startWorkFlow` |
| **方法** | POST |
| **用途** | 启动工作流 |
| **请求体** | `{ businessId, flowCode, variables }` |

#### 5.23.7 办理任务

| 项目 | 内容 |
|------|------|
| **路径** | `/workflow/task/completeTask` |
| **方法** | POST |
| **用途** | 办理（完成）当前任务节点 |

#### 5.23.8 任务驳回

| 项目 | 内容 |
|------|------|
| **路径** | `/workflow/task/backProcess` |
| **方法** | POST |
| **用途** | 任务驳回 |

#### 5.23.9 获取任务详情

| 项目 | 内容 |
|------|------|
| **路径** | `/workflow/task/getTask/{taskId}` |
| **方法** | GET |
| **用途** | 获取任务详细信息 |

#### 5.23.10 修改办理人

| 项目 | 内容 |
|------|------|
| **路径** | `/workflow/task/updateAssignee/{userId}` |
| **方法** | PUT |
| **用途** | 修改任务办理人 |
| **请求体** | `string[]`（taskIdList） |

#### 5.23.11 终止任务

| 项目 | 内容 |
|------|------|
| **路径** | `/workflow/task/terminationTask` |
| **方法** | POST |
| **用途** | 终止任务 |

#### 5.23.12 可驳回节点

| 项目 | 内容 |
|------|------|
| **路径** | `/workflow/task/getBackTaskNode/{taskId}/{nodeCode}` |
| **方法** | GET |
| **用途** | 获取可驳回的任务节点列表 |

#### 5.23.13 任务操作

| 项目 | 内容 |
|------|------|
| **路径** | `/workflow/task/taskOperation/{operation}` |
| **方法** | POST |
| **用途** | 任务特殊操作：委派(`delegateTask`)、转办(`transferTask`)、加签(`addSignature`)、减签(`reductionSignature`) |
| **请求体** | `{ taskId, userId, userIds, messageType, message }` |

#### 5.23.14 当前办理人

| 项目 | 内容 |
|------|------|
| **路径** | `/workflow/task/currentTaskAllUser/{taskId}` |
| **方法** | GET |
| **用途** | 获取当前任务的所有办理人 |

#### 5.23.15 下一节点

| 项目 | 内容 |
|------|------|
| **路径** | `/workflow/task/getNextNodeList` |
| **方法** | POST |
| **用途** | 获取下一审批节点信息 |

#### 5.23.16 催办任务

| 项目 | 内容 |
|------|------|
| **路径** | `/workflow/task/urgeTask` |
| **方法** | POST |
| **用途** | 催办任务 |

### 5.24 工作流 - SpEL 表达式 (Workflow SpEL)

#### 5.24.1 表达式列表

| 项目 | 内容 |
|------|------|
| **路径** | `/workflow/spel/list` |
| **方法** | GET |
| **用途** | 分页查询 SpEL 表达式列表 |
| **请求参数** | `{ pageNum, pageSize, componentName, methodName, status }` |
| **响应体** | `{ rows: SpelVO[], total }` |

#### 5.24.2 表达式详情

| 项目 | 内容 |
|------|------|
| **路径** | `/workflow/spel/{id}` |
| **方法** | GET |
| **用途** | 获取 SpEL 表达式详细信息 |

#### 5.24.3 新增表达式

| 项目 | 内容 |
|------|------|
| **路径** | `/workflow/spel` |
| **方法** | POST |
| **用途** | 新增 SpEL 表达式 |

#### 5.24.4 修改表达式

| 项目 | 内容 |
|------|------|
| **路径** | `/workflow/spel` |
| **方法** | PUT |
| **用途** | 修改 SpEL 表达式 |

#### 5.24.5 删除表达式

| 项目 | 内容 |
|------|------|
| **路径** | `/workflow/spel/{id}` |
| **方法** | DELETE |
| **用途** | 删除 SpEL 表达式（支持批量） |

### 5.25 工作流 - 请假示例 (Workflow Leave)

#### 5.25.1 请假列表

| 项目 | 内容 |
|------|------|
| **路径** | `/workflow/leave/list` |
| **方法** | GET |
| **用途** | 分页查询请假记录 |
| **请求参数** | `{ pageNum, pageSize, startLeaveDays, endLeaveDays }` |
| **响应体** | `{ rows: LeaveVO[], total }` |

#### 5.25.2 请假详情

| 项目 | 内容 |
|------|------|
| **路径** | `/workflow/leave/{id}` |
| **方法** | GET |
| **用途** | 获取请假详细信息 |

#### 5.25.3 新增请假

| 项目 | 内容 |
|------|------|
| **路径** | `/workflow/leave` |
| **方法** | POST |
| **用途** | 新增请假记录（不启动流程） |
| **响应体** | `LeaveVO` |

#### 5.25.4 提交并启动流程

| 项目 | 内容 |
|------|------|
| **路径** | `/workflow/leave/submitAndFlowStart` |
| **方法** | POST |
| **用途** | 提交请假数据并同时启动审批流程 |
| **响应体** | `LeaveVO` |

#### 5.25.5 修改请假

| 项目 | 内容 |
|------|------|
| **路径** | `/workflow/leave` |
| **方法** | PUT |
| **用途** | 修改请假记录 |

#### 5.25.6 删除请假

| 项目 | 内容 |
|------|------|
| **路径** | `/workflow/leave/{id}` |
| **方法** | DELETE |
| **用途** | 删除请假记录（支持批量） |

### 5.26 AI 模块 (AI)

#### 5.26.1 注册 AI 用户

| 项目 | 内容 |
|------|------|
| **路径** | `/snail-ai/user/register` |
| **方法** | POST |
| **用途** | 注册当前系统用户到 SnailAI 平台，获取 openId 用于 AI 聊天 |
| **响应体** | `{ openId: string, nickname?: string, externalId?: string, created?: boolean }` |

### 5.27 功能示例模块 (Demo)

#### 5.27.1 测试单列表

| 项目 | 内容 |
|------|------|
| **路径** | `/demo/demo/list` |
| **方法** | GET |
| **用途** | 分页查询测试单 |
| **请求参数** | `{ pageNum, pageSize, deptId, userId, orderNum, testKey, value }` |
| **响应体** | `{ rows: DemoVO[], total }` |

#### 5.27.2 测试单详情

| 项目 | 内容 |
|------|------|
| **路径** | `/demo/demo/{id}` |
| **方法** | GET |
| **用途** | 获取测试单详细信息 |

#### 5.27.3 新增测试单

| 项目 | 内容 |
|------|------|
| **路径** | `/demo/demo` |
| **方法** | POST |
| **用途** | 新增测试单 |

#### 5.27.4 修改测试单

| 项目 | 内容 |
|------|------|
| **路径** | `/demo/demo` |
| **方法** | PUT |
| **用途** | 修改测试单 |

#### 5.27.5 删除测试单

| 项目 | 内容 |
|------|------|
| **路径** | `/demo/demo/{id}` |
| **方法** | DELETE |
| **用途** | 删除测试单（支持批量） |

#### 5.27.6 测试树列表

| 项目 | 内容 |
|------|------|
| **路径** | `/demo/tree/list` |
| **方法** | GET |
| **用途** | 查询测试树列表（树形结构） |
| **请求参数** | `{ parentId, deptId, userId, treeName }` |
| **响应体** | `TreeVO[]`（嵌套树） |

#### 5.27.7 测试树详情

| 项目 | 内容 |
|------|------|
| **路径** | `/demo/tree/{id}` |
| **方法** | GET |
| **用途** | 获取测试树节点详细信息 |

#### 5.27.8 新增测试树

| 项目 | 内容 |
|------|------|
| **路径** | `/demo/tree` |
| **方法** | POST |
| **用途** | 新增测试树节点 |

#### 5.27.9 修改测试树

| 项目 | 内容 |
|------|------|
| **路径** | `/demo/tree` |
| **方法** | PUT |
| **用途** | 修改测试树节点 |

#### 5.27.10 删除测试树

| 项目 | 内容 |
|------|------|
| **路径** | `/demo/tree/{id}` |
| **方法** | DELETE |
| **用途** | 删除测试树节点（支持批量） |

---

## 六、事件 / 消息协议

### 6.1 统一消息推送

系统支持两种推送协议，由 `VITE_APP_MESSAGE_TRANSPORT` 环境变量控制（默认 `sse`）：

| 传输协议 | 端点 | 说明 |
|----------|------|------|
| **SSE（默认）** | `GET /resource/message` | 服务端事件推送，Token 通过 query string 传递 |
| **WebSocket** | `ws://host:port/dev-api/resource/message` | WebSocket 协议推送，Token 通过 query string 传递，含心跳（ping/pong，间隔 10s） |

### 6.2 SSE 连接配置

| 配置项 | 值 |
|--------|-----|
| 连接 URL | `/dev-api/resource/message?Authorization=Bearer <token>&clientid=<clientId>` |
| 自动重连 | 最多重试 5 次，间隔 5 秒 |
| 连接关闭 | 退出登录时主动调用 `GET /resource/message/close` |

### 6.3 WebSocket 配置

| 配置项 | 值 |
|--------|-----|
| URL 协议 | `ws://` (HTTP) 或 `wss://` (HTTPS) |
| 自动重连 | 最多重试 3 次，间隔 1 秒 |
| 心跳 | 每 10 秒发送 `ping`，超时 2 秒断开 |
| 响应处理 | 所有非 `pong` 消息作为推送消息处理 |

### 6.4 推送消息类型

| 类别 | 说明 |
|------|------|
| 系统消息 (`systemList`) | 后台系统级消息通知 |
| 通知消息 (`noticeList`) | 通知公告实时推送 |
| 工作流消息 (`workflowList`) | 工作流任务、抄送等通知 |
| 踢出消息 (`kicked`) | 管理员强制用户下线 |

消息在浏览器页签不可见时被暂存，页签恢复可见后自动拉取消息盒子。

---

## 七、文件导出 / 下载

文件导出统一使用 `src/utils/request.ts` 中的 `download()` 方法：

| 配置项 | 值 |
|--------|-----|
| 请求方式 | POST |
| Content-Type | `application/x-www-form-urlencoded` |
| responseType | `blob` |
| 错误检测 | 检查 blob 是否为登录页 JSON 响应（防止 Token 过期时下载到错误提示页） |

适用端点：用户导出、角色导出、岗位导出、操作日志导出、登录日志导出、字典类型导出、字典数据导出、参数导出、代码下载。

---

## 八、通用分页参数

所有分页查询接口接受以下通用参数：

| 参数 | 类型 | 说明 |
|------|------|------|
| `pageNum` | number | 页码（从 1 开始） |
| `pageSize` | number | 每页条数 |
| `orderByColumn` | string | 排序字段（可选） |
| `isAsc` | string | 排序方向（`asc` / `desc`，可选） |

---

## 九、前端类型系统补充

### 9.1 通用基础类型

```typescript
// 继承自后端 BaseEntity，含 createTime、updateTime、createBy、updateBy
interface BaseEntity {
  createTime?: string;
  updateTime?: string;
  createBy?: string;
  updateBy?: string;
  createDept?: number | string;
  params?: any;
}

// 分页查询基类（前端内部定义，不在后端响应中）
interface PageQuery {
  pageNum: number;
  pageSize: number;
  orderByColumn?: string;
  isAsc?: string;
  params?: any;
}
```

### 9.2 关键业务类型

| 类型 | 所在文件 | 说明 |
|------|----------|------|
| `LoginData` | `src/api/types.ts` | 登录请求体（含多方式登录字段） |
| `LoginResult` | `src/api/types.ts` | 登录响应，含 `access_token` |
| `VerifyCodeResult` | `src/api/types.ts` | 验证码响应 |
| `PageResult<T>` | `src/api/types.ts` | 分页响应泛型 `{ total, rows: T[] }` |
| `UserInfo` | `src/api/system/user/types.ts` | 当前用户信息 `{ user, roles, permissions }` |
| `UserVO` | `src/api/system/user/types.ts` | 用户视图对象 |
| `UserInfoVO` | `src/api/system/user/types.ts` | 用户详情对象（含角色、岗位） |
| `RoleVO` | `src/api/system/role/types.ts` | 角色视图对象 |
| `MenuVO` | `src/api/system/menu/types.ts` | 菜单视图对象（嵌套树） |
| `DeptVO` | `src/api/system/dept/types.ts` | 部门视图对象（嵌套树） |
| `FlowTaskVO` | `src/api/workflow/task/types.ts` | 工作流任务对象 |
| `FlowInstanceVO` | `src/api/workflow/instance/types.ts` | 工作流实例对象 |
| `MessageBoxVO` | `src/api/system/message/types.ts` | 消息盒子分类数据 |

---

**文档维护者：** RuoYi-Vue-Plus-UI 前端团队
**后端参考：** `RuoYi-Vue-Plus/specs/overall-api.md`
**最后更新：** 2026-08-10
