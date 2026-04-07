# API 清单文档 (API.md)

**版本：** 5.5.3  
**最后更新：** 2026-03-16  
**项目：** plus-ui

---

## 一、API 概览

### 1.1 API 统计

| 模块分类 | API 模块数 | 接口数量 |
|---------|-----------|---------|
| 认证相关 | 2 | 8 |
| 系统管理 | 14 | 85 |
| 监控模块 | 4 | 18 |
| 工具模块 | 1 | 12 |
| 工作流模块 | 7 | 45 |
| 演示模块 | 2 | 6 |
| **总计** | **30** | **174** |

### 1.2 API 基础路径

| 环境 | 基础路径 | 说明 |
|------|---------|------|
| 开发环境 | `/dev-api` | Vite 代理转发 |
| 生产环境 | `/prod-api` | Nginx 反向代理 |
| 实际路径 | 由 `VITE_APP_BASE_API` 配置 | 可在 `.env` 文件配置 |

### 1.3 通用响应格式

```typescript
// 成功响应
{
  "code": 200,              // 状态码
  "msg": "操作成功",         // 消息
  "data": {}                // 数据
}

// 错误响应
{
  "code": 400,              // 状态码
  "msg": "参数错误"          // 错误消息
}

// 未授权响应
{
  "code": 401,              // 状态码
  "msg": "登录过期"          // 错误消息
}
```

---

## 二、认证相关 API

### 2.1 登录认证 (`/api/login.ts`)

| 接口 | 方法 | 说明 |
|------|------|------|
| `/login` | POST | 用户登录 |
| `/logout` | POST | 用户登出 |
| `/register` | POST | 用户注册 |
| `/captcha/image` | GET | 获取验证码图片 |

**登录请求示例：**
```typescript
{
  username: string,      // 用户名
  password: string,      // 密码 (RSA 加密)
  code: string,          // 验证码
  uuid: string           // 验证码 UUID
}
```

**登录响应示例：**
```typescript
{
  token: string,         // JWT Token
  userInfo: {
    userId: number,
    username: string,
    nickName: string,
    avatar: string
  }
}
```

### 2.2 菜单获取 (`/api/menu.ts`)

| 接口 | 方法 | 说明 |
|------|------|------|
| `/getMenus` | GET | 获取菜单树 |

**响应示例：**
```typescript
[
  {
    id: number,
    parentId: number,
    name: string,
    path: string,
    component: string,
    meta: {
      title: string,
      icon: string
    },
    children: []
  }
]
```

---

## 三、系统管理 API

### 3.1 租户管理 (`/api/system/tenant/`)

| 接口 | 方法 | 说明 |
|------|------|------|
| `/list` | GET | 租户列表 |
| `/:id` | GET | 租户详情 |
| `/` | POST | 新增租户 |
| `/` | PUT | 修改租户 |
| `/:ids` | DELETE | 删除租户 |

**类型定义 (`types.ts`)：**
```typescript
export interface Tenant {
  id: number
  tenantName: string
  contactUser: string
  contactPhone: string
  licenseNumber: string
  expireTime: string
  status: string
  createTime: string
}

export interface TenantQuery {
  tenantName?: string
  contactUser?: string
  status?: string
  pageNum: number
  pageSize: number
}
```

### 3.2 租户套餐管理 (`/api/system/tenantPackage/`)

| 接口 | 方法 | 说明 |
|------|------|------|
| `/list` | GET | 套餐列表 |
| `/:id` | GET | 套餐详情 |
| `/` | POST | 新增套餐 |
| `/` | PUT | 修改套餐 |
| `/:ids` | DELETE | 删除套餐 |

### 3.3 用户管理 (`/api/system/user/`)

| 接口 | 方法 | 说明 |
|------|------|------|
| `/list` | GET | 用户列表 |
| `/:userId` | GET | 用户详情 |
| `/` | POST | 新增用户 |
| `/` | PUT | 修改用户 |
| `/:userIds` | DELETE | 删除用户 |
| `/:userId/password` | PUT | 重置密码 |
| `/:userId/avatar` | POST | 上传头像 |
| `/authRole/:userId` | GET | 用户角色信息 |
| `/authRole` | PUT | 分配角色 |
| `/deptTree` | GET | 部门树 |

**类型定义：**
```typescript
export interface User {
  userId: number
  deptId: number
  userName: string
  nickName: string
  userType: string
  email: string
  phonenumber: string
  sex: string
  avatar: string
  password: string
  status: string
  remark: string
  dept: Dept
  roles: Role[]
  posts: Post[]
}

export interface UserQuery {
  userName?: string
  phonenumber?: string
  status?: string
  deptId?: number
  pageNum: number
  pageSize: number
}
```

### 3.4 角色管理 (`/api/system/role/`)

| 接口 | 方法 | 说明 |
|------|------|------|
| `/list` | GET | 角色列表 |
| `/:roleId` | GET | 角色详情 |
| `/` | POST | 新增角色 |
| `/` | PUT | 修改角色 |
| `/:roleIds` | DELETE | 删除角色 |
| `/:roleId/authUser` | GET | 角色用户列表 |
| `/authUser` | PUT | 角色授权用户 |
| `/authUser/cancel` | PUT | 取消角色授权用户 |
| `/optionselect` | GET | 角色选项 |

### 3.5 部门管理 (`/api/system/dept/`)

| 接口 | 方法 | 说明 |
|------|------|------|
| `/list` | GET | 部门列表 (树形) |
| `/:deptId` | GET | 部门详情 |
| `/` | POST | 新增部门 |
| `/` | PUT | 修改部门 |
| `/:deptIds` | DELETE | 删除部门 |
| `/treeselect` | GET | 部门树 (用于选择) |

### 3.6 岗位管理 (`/api/system/post/`)

| 接口 | 方法 | 说明 |
|------|------|------|
| `/list` | GET | 岗位列表 |
| `/:postId` | GET | 岗位详情 |
| `/` | POST | 新增岗位 |
| `/` | PUT | 修改岗位 |
| `/:postIds` | DELETE | 删除岗位 |
| `/optionselect` | GET | 岗位选项 |

### 3.7 菜单管理 (`/api/system/menu/`)

| 接口 | 方法 | 说明 |
|------|------|------|
| `/list` | GET | 菜单列表 (树形) |
| `/:menuId` | GET | 菜单详情 |
| `/` | POST | 新增菜单 |
| `/` | PUT | 修改菜单 |
| `/:menuIds` | DELETE | 删除菜单 |
| `/treeselect` | GET | 菜单树 (用于选择) |
| `/roleMenuTreeselect/:roleId` | GET | 角色菜单权限树 |

### 3.8 字典管理 (`/api/system/dict/`)

#### 字典类型

| 接口 | 方法 | 说明 |
|------|------|------|
| `/type/list` | GET | 字典类型列表 |
| `/type/:dictId` | GET | 字典类型详情 |
| `/type` | POST | 新增字典类型 |
| `/type` | PUT | 修改字典类型 |
| `/type/:dictIds` | DELETE | 删除字典类型 |
| `/type/optionselect` | GET | 字典类型选项 |

#### 字典数据

| 接口 | 方法 | 说明 |
|------|------|------|
| `/data/list/:dictType` | GET | 字典数据列表 |
| `/data/:dictCode` | GET | 字典数据详情 |
| `/data` | POST | 新增字典数据 |
| `/data` | PUT | 修改字典数据 |
| `/data/:dictCodes` | DELETE | 删除字典数据 |

### 3.9 参数配置 (`/api/system/config/`)

| 接口 | 方法 | 说明 |
|------|------|------|
| `/list` | GET | 参数列表 |
| `/:configId` | GET | 参数详情 |
| `/` | POST | 新增参数 |
| `/` | PUT | 修改参数 |
| `/:configIds` | DELETE | 删除参数 |
| `/configKey/:configKey` | GET | 根据 Key 查询参数 |

### 3.10 通知公告 (`/api/system/notice/`)

| 接口 | 方法 | 说明 |
|------|------|------|
| `/list` | GET | 公告列表 |
| `/:noticeId` | GET | 公告详情 |
| `/` | POST | 新增公告 |
| `/` | PUT | 修改公告 |
| `/:noticeIds` | DELETE | 删除公告 |

### 3.11 客户端管理 (`/api/system/client/`)

| 接口 | 方法 | 说明 |
|------|------|------|
| `/list` | GET | 客户端列表 |
| `/:id` | GET | 客户端详情 |
| `/` | POST | 新增客户端 |
| `/` | PUT | 修改客户端 |
| `/:ids` | DELETE | 删除客户端 |

**类型定义：**
```typescript
export interface Client {
  id: number
  clientId: string
  clientSecret: string
  grantTypes: string
  redirectUris: string
  postLogoutRedirectUris: string
  scopes: string
  settings: string
  remark: string
}
```

### 3.12 文件管理 (`/api/system/oss/`)

| 接口 | 方法 | 说明 |
|------|------|------|
| `/list` | GET | 文件列表 |
| `/:ids` | GET | 文件详情 |
| `/` | POST | 上传文件 |
| `/:ids` | DELETE | 删除文件 |
| `/upload` | POST | 通用上传接口 |

### 3.13 文件配置管理 (`/api/system/ossConfig/`)

| 接口 | 方法 | 说明 |
|------|------|------|
| `/list` | GET | 配置列表 |
| `/:id` | GET | 配置详情 |
| `/` | POST | 新增配置 |
| `/` | PUT | 修改配置 |
| `/:ids` | DELETE | 删除配置 |

### 3.14 社交认证 (`/api/system/social/`)

| 接口 | 方法 | 说明 |
|------|------|------|
| `/auth/callback` | GET | 社交登录回调 |
| `/auth/bind` | POST | 绑定社交账号 |
| `/auth/unbind` | DELETE | 解绑社交账号 |

---

## 四、监控模块 API

### 4.1 在线用户 (`/api/monitor/online/`)

| 接口 | 方法 | 说明 |
|------|------|------|
| `/list` | GET | 在线用户列表 |
| `/:tokenIds` | DELETE | 强退用户 |

**类型定义：**
```typescript
export interface OnlineUser {
  tokenId: string
  userName: string
  deptName: string
  ipaddr: string
  loginLocation: string
  browser: string
  os: string
  loginTime: number
}
```

### 4.2 登录日志 (`/api/monitor/loginInfo/`)

| 接口 | 方法 | 说明 |
|------|------|------|
| `/list` | GET | 登录日志列表 |
| `/:infoIds` | DELETE | 删除日志 |
| `/unlock/:userName` | GET | 解锁用户 |

### 4.3 操作日志 (`/api/monitor/operlog/`)

| 接口 | 方法 | 说明 |
|------|------|------|
| `/list` | GET | 操作日志列表 |
| `/:operIds` | DELETE | 删除日志 |
| `/:operId` | GET | 日志详情 |

**类型定义：**
```typescript
export interface OperLog {
  operId: number
  title: string
  businessType: number
  businessTypes: string
  method: string
  requestMethod: string
  operatorType: number
  operName: string
  deptName: string
  operUrl: string
  operIp: string
  operLocation: string
  operParam: string
  jsonResult: string
  status: number
  errorMsg: string
  operTime: string
}
```

### 4.4 缓存监控 (`/api/monitor/cache/`)

| 接口 | 方法 | 说明 |
|------|------|------|
| `/getInfo` | GET | 缓存信息 |
| `/getNames` | GET | 缓存名称列表 |
| `/getKeys/:cacheName` | GET | 缓存键名列表 |
| `/getValue/:cacheName/:cacheKey` | GET | 缓存内容 |
| `/clearCacheName/:cacheName` | DELETE | 清理缓存 |
| `/clearCacheAll` | DELETE | 清理全部缓存 |

---

## 五、工具模块 API

### 5.1 代码生成 (`/api/tool/gen/`)

| 接口 | 方法 | 说明 |
|------|------|------|
| `/list` | GET | 生成表列表 |
| `/:tableId` | GET | 生成表详情 |
| `/:tableIds` | DELETE | 删除生成表 |
| `/db/list` | GET | 数据库表列表 |
| `/importTable` | POST | 导入表 |
| `/:tableId` | PUT | 修改生成配置 |
| `/:tableIds` | POST | 生成代码 |
| `/:tableName` | GET | 预览代码 |
| `/download/:tableName` | GET | 下载代码 |

**类型定义：**
```typescript
export interface GenTable {
  tableId: number
  tableName: string
  tableComment: string
  subTableName: string
  subTableFkName: string
  className: string
  tplCategory: string
  packageName: string
  moduleName: string
  businessName: string
  functionName: string
  functionAuthor: string
  genType: string
  genPath: string
  columns: GenTableColumn[]
}

export interface GenTableColumn {
  columnId: number
  tableId: number
  columnName: string
  columnComment: string
  columnType: string
  javaType: string
  javaField: string
  isPk: string
  isIncrement: string
  isRequired: string
  isInsert: string
  isEdit: string
  isList: string
  isQuery: string
  queryType: string
  htmlType: string
  dictType: string
}
```

---

## 六、工作流模块 API

### 6.1 流程定义 (`/api/workflow/definition/`)

| 接口 | 方法 | 说明 |
|------|------|------|
| `/list` | GET | 流程定义列表 |
| `/:definitionId` | GET | 流程定义详情 |
| `/deploy` | POST | 部署流程 |
| `/:definitionId` | DELETE | 删除流程定义 |
| `/:definitionId/image` | GET | 流程定义图片 |
| `/:definitionId/activate` | PUT | 激活流程 |
| `/:definitionId/suspend` | PUT | 挂起流程 |

### 6.2 流程实例 (`/api/workflow/instance/`)

| 接口 | 方法 | 说明 |
|------|------|------|
| `/list` | GET | 流程实例列表 |
| `/:instanceId` | GET | 流程实例详情 |
| `/:instanceId` | DELETE | 取消流程 |
| `/:instanceId/image` | GET | 流程图 |

### 6.3 任务管理 (`/api/workflow/task/`)

| 接口 | 方法 | 说明 |
|------|------|------|
| `/taskWaiting/list` | GET | 待办任务列表 |
| `/taskFinish/list` | GET | 已办任务列表 |
| `/taskCopyList` | GET | 抄送任务列表 |
| `/claim/:taskId` | POST | 签收任务 |
| `/unclaim/:taskId` | POST | 取消签收 |
| `/complete/:taskId` | POST | 完成任务 |
| `/delegate/:taskId` | POST | 委托任务 |
| `/transfer/:taskId` | POST | 转办任务 |
| `/reject/:taskId` | POST | 驳回任务 |
| `/withdraw/:instanceId` | POST | 撤回流程 |

### 6.4 请假流程 (`/api/workflow/leave/`)

| 接口 | 方法 | 说明 |
|------|------|------|
| `/list` | GET | 请假申请列表 |
| `/:id` | GET | 请假申请详情 |
| `/` | POST | 新增请假申请 |
| `/` | PUT | 修改请假申请 |
| `/:ids` | DELETE | 删除请假申请 |

### 6.5 流程分类 (`/api/workflow/category/`)

| 接口 | 方法 | 说明 |
|------|------|------|
| `/list` | GET | 分类列表 |
| `/:id` | GET | 分类详情 |
| `/` | POST | 新增分类 |
| `/` | PUT | 修改分类 |
| `/:ids` | DELETE | 删除分类 |

### 6.6 SpEL 表达式 (`/api/workflow/spel/`)

| 接口 | 方法 | 说明 |
|------|------|------|
| `/list` | GET | 表达式列表 |
| `/:id` | GET | 表达式详情 |
| `/` | POST | 新增表达式 |
| `/` | PUT | 修改表达式 |
| `/:ids` | DELETE | 删除表达式 |

### 6.7 工作流通用 (`/api/workflow/workflowCommon/`)

| 接口 | 方法 | 说明 |
|------|------|------|
| `/processDefinition/list` | GET | 流程定义列表 |
| `/startProcess` | POST | 启动流程 |
| `/todoTask/count` | GET | 待办任务数 |

---

## 七、演示模块 API

### 7.1 功能演示 (`/api/demo/demo/`)

| 接口 | 方法 | 说明 |
|------|------|------|
| `/list` | GET | 演示列表 |
| `/encrypt` | POST | 加密演示 |
| `/idempotent` | POST | 幂等演示 |
| `/rateLimiter` | GET | 限流演示 |

### 7.2 树形演示 (`/api/demo/tree/`)

| 接口 | 方法 | 说明 |
|------|------|------|
| `/list` | GET | 树形数据列表 |

---

## 八、错误码说明

### 8.1 HTTP 状态码

| 状态码 | 说明 |
|--------|------|
| 200 | 成功 |
| 400 | 参数错误 |
| 401 | 未授权，登录过期 |
| 403 | 无权限 |
| 404 | 资源不存在 |
| 500 | 服务器内部错误 |

### 8.2 业务错误码

| 错误码 | 说明 |
|--------|------|
| 200 | 操作成功 |
| 400 | 参数错误 |
| 401 | 用户未登录或登录过期 |
| 403 | 无权限访问 |
| 500 | 服务器错误 |
| 600 | 验证码错误 |
| 601 | 用户名或密码错误 |
| 602 | 用户已被禁用 |

---

## 九、API 调用示例

### 9.1 用户列表查询

```typescript
import { listUser } from '@/api/system/user'

// 查询用户列表
const query = {
  userName: 'admin',
  status: '0',
  pageNum: 1,
  pageSize: 10
}

try {
  const users = await listUser(query)
  console.log(users)
} catch (error) {
  console.error(error)
}
```

### 9.2 新增用户

```typescript
import { createUser } from '@/api/system/user'
import type { User } from '@/api/system/user/types'

const newUser: User = {
  userName: 'test',
  nickName: '测试用户',
  password: '123456',
  deptId: 100,
  phonenumber: '13800138000',
  email: 'test@example.com',
  sex: '1',
  status: '0',
  remark: '备注'
}

try {
  await createUser(newUser)
  ElMessage.success('新增成功')
} catch (error) {
  ElMessage.error('新增失败')
}
```

### 9.3 文件上传

```typescript
import { uploadFile } from '@/api/system/oss'

const file = new File([''], 'test.txt')
const formData = new FormData()
formData.append('file', file)

try {
  const result = await uploadFile(formData)
  console.log('文件 URL:', result.url)
} catch (error) {
  console.error(error)
}
```

---

**文档版本：** 1.0  
**维护者：** 开发团队  
**最后更新：** 2026-03-16
