# 数据模型文档 (overall-data-model.md)

**版本：** 5.5.3  
**最后更新：** 2026-03-16  
**项目：** plus-ui

---

## 一、核心实体定义

### 1.1 用户实体 (SysUser)

**说明：** 系统用户基本信息

```typescript
interface SysUser {
  // 基础信息
  userId: number           // 用户 ID (主键)
  deptId: number           // 部门 ID
  userName: string         // 用户名
  nickName: string         // 用户昵称
  userType: string         // 用户类型 (00 系统用户)
  email: string            // 邮箱
  phonenumber: string      // 手机号码
  sex: string              // 性别 (0 男 1 女 2 未知)
  avatar: string           // 头像路径
  password: string         // 密码
  
  // 状态
  status: string           // 帐号状态 (0 正常 1 停用)
  delFlag: string          // 删除标志 (0 正常 1 删除)
  
  // 时间
  loginIp: string          // 最后登录 IP
  loginDate: string        // 最后登录时间
  createTime: string       // 创建时间
  updateTime: string       // 更新时间
  
  // 关联信息
  dept: SysDept            // 所属部门
  roles: SysRole[]         // 角色列表
  posts: SysPost[]         // 岗位列表
}
```

**数据库表：** `sys_user`

| 字段 | 类型 | 说明 | 约束 |
|------|------|------|------|
| user_id | bigint | 用户 ID | 主键 |
| dept_id | bigint | 部门 ID | 外键 |
| user_name | varchar(30) | 用户名 | 唯一 |
| nick_name | varchar(30) | 昵称 | - |
| email | varchar(50) | 邮箱 | - |
| phonenumber | varchar(11) | 手机 | - |
| sex | char(1) | 性别 | - |
| avatar | varchar(100) | 头像 | - |
| password | varchar(100) | 密码 | - |
| status | char(1) | 状态 | - |
| del_flag | char(1) | 删除标志 | - |
| create_by | varchar(64) | 创建者 | - |
| create_time | datetime | 创建时间 | - |
| update_by | varchar(64) | 更新者 | - |
| update_time | datetime | 更新时间 | - |

---

### 1.2 角色实体 (SysRole)

**说明：** 系统角色信息

```typescript
interface SysRole {
  // 基础信息
  roleId: number           // 角色 ID
  roleName: string         // 角色名称
  roleKey: string          // 角色权限字符串
  roleSort: number         // 显示顺序
  
  // 数据权限
  dataScope: string        // 数据范围 (1 全部 2 自定义 3 本部门 4 仅本人)
  deptIds: number[]        // 自定义数据权限部门 ID 列表
  
  // 状态
  status: string           // 角色状态 (0 正常 1 停用)
  delFlag: string          // 删除标志
  
  // 时间
  createTime: string
  updateTime: string
  
  // 关联信息
  menus: SysMenu[]         // 菜单列表
  users: SysUser[]         // 用户列表
}
```

**数据库表：** `sys_role`

| 字段 | 类型 | 说明 | 约束 |
|------|------|------|------|
| role_id | bigint | 角色 ID | 主键 |
| role_name | varchar(30) | 角色名称 | - |
| role_key | varchar(100) | 角色权限字符串 | 唯一 |
| role_sort | int | 显示顺序 | - |
| data_scope | char(1) | 数据范围 | - |
| status | char(1) | 状态 | - |
| del_flag | char(1) | 删除标志 | - |

---

### 1.3 部门实体 (SysDept)

**说明：** 组织机构部门

```typescript
interface SysDept {
  // 基础信息
  deptId: number           // 部门 ID
  parentId: number         // 父部门 ID
  ancestors: string        // 祖级列表
  deptName: string         // 部门名称
  orderNum: number         // 显示顺序
  
  // 负责人
  leader: string           // 负责人
  phone: string            // 联系电话
  
  // 状态
  status: string           // 部门状态 (0 正常 1 停用)
  delFlag: string          // 删除标志
  
  // 时间
  createTime: string
  updateTime: string
  
  // 关联信息
  children: SysDept[]      // 子部门
  users: SysUser[]         // 部门用户
}
```

**数据库表：** `sys_dept`

| 字段 | 类型 | 说明 | 约束 |
|------|------|------|------|
| dept_id | bigint | 部门 ID | 主键 |
| parent_id | bigint | 父部门 ID | 外键 |
| ancestors | varchar(500) | 祖级列表 | - |
| dept_name | varchar(30) | 部门名称 | - |
| order_num | int | 显示顺序 | - |
| leader | varchar(20) | 负责人 | - |
| phone | varchar(11) | 电话 | - |
| status | char(1) | 状态 | - |
| del_flag | char(1) | 删除标志 | - |

---

### 1.4 菜单实体 (SysMenu)

**说明：** 系统菜单权限

```typescript
interface SysMenu {
  // 基础信息
  menuId: number           // 菜单 ID
  menuName: string         // 菜单名称
  parentId: number         // 父菜单 ID
  orderNum: number         // 显示顺序
  
  // 路由信息
  path: string             // 路由地址
  component: string        // 组件路径
  query: string            // 路由参数
  
  // 类型
  menuType: string         // 菜单类型 (M 目录 C 菜单 F 按钮)
  visible: string          // 显示状态 (0 显示 1 隐藏)
  status: string           // 菜单状态 (0 正常 1 停用)
  
  // 权限
  perms: string            // 权限标识
  icon: string             // 菜单图标
  
  // 时间
  createTime: string
  updateTime: string
  
  // 关联信息
  children: SysMenu[]      // 子菜单
  roles: SysRole[]         // 拥有此菜单的角色
}
```

**数据库表：** `sys_menu`

| 字段 | 类型 | 说明 | 约束 |
|------|------|------|------|
| menu_id | bigint | 菜单 ID | 主键 |
| menu_name | varchar(50) | 菜单名称 | - |
| parent_id | bigint | 父菜单 ID | - |
| order_num | int | 显示顺序 | - |
| path | varchar(200) | 路由地址 | - |
| component | varchar(255) | 组件路径 | - |
| query | varchar(255) | 路由参数 | - |
| menu_type | char(1) | 菜单类型 | - |
| visible | char(1) | 显示状态 | - |
| status | char(1) | 状态 | - |
| perms | varchar(100) | 权限标识 | - |
| icon | varchar(100) | 图标 | - |

---

### 1.5 岗位实体 (SysPost)

**说明：** 用户岗位信息

```typescript
interface SysPost {
  // 基础信息
  postId: number           // 岗位 ID
  postCode: string         // 岗位编码
  postName: string         // 岗位名称
  postSort: number         // 显示顺序
  
  // 状态
  status: string           // 状态 (0 正常 1 停用)
  delFlag: string          // 删除标志
  
  // 时间
  createTime: string
  updateTime: string
  
  // 关联信息
  users: SysUser[]         // 岗位用户
}
```

**数据库表：** `sys_post`

| 字段 | 类型 | 说明 | 约束 |
|------|------|------|------|
| post_id | bigint | 岗位 ID | 主键 |
| post_code | varchar(64) | 岗位编码 | 唯一 |
| post_name | varchar(50) | 岗位名称 | - |
| post_sort | int | 显示顺序 | - |
| status | char(1) | 状态 | - |
| del_flag | char(1) | 删除标志 | - |

---

### 1.6 字典实体 (SysDictType / SysDictData)

**说明：** 字典类型和数据

```typescript
// 字典类型
interface SysDictType {
  dictId: number           // 字典 ID
  dictName: string         // 字典名称
  dictType: string         // 字典类型
  status: string           // 状态
  remark: string           // 备注
  createTime: string
  updateTime: string
  
  // 关联信息
  data: SysDictData[]      // 字典数据列表
}

// 字典数据
interface SysDictData {
  dictCode: number         // 字典编码
  dictType: string         // 字典类型
  dictLabel: string        // 字典标签
  dictValue: string        // 字典键值
  dictSort: number         // 显示顺序
  cssClass: string         // 样式属性
  listClass: string        // 表格回显样式
  isDefault: string        // 是否默认 (Y 是 N 否)
  status: string           // 状态
  remark: string           // 备注
  createTime: string
  updateTime: string
}
```

**数据库表：** `sys_dict_type`, `sys_dict_data`

---

### 1.7 参数配置实体 (SysConfig)

**说明：** 系统参数配置

```typescript
interface SysConfig {
  configId: number         // 参数 ID
  configName: string       // 参数名称
  configKey: string        // 参数键名
  configValue: string      // 参数键值
  configType: string       // 系统内置 (Y 是 N 否)
  remark: string           // 备注
  createTime: string
  updateTime: string
}
```

**数据库表：** `sys_config`

---

### 1.8 通知公告实体 (SysNotice)

**说明：** 系统通知公告

```typescript
interface SysNotice {
  noticeId: number         // 公告 ID
  noticeTitle: string      // 公告标题
  noticeType: string       // 公告类型 (1 通知 2 公告)
  noticeContent: string    // 公告内容 (HTML)
  status: string           // 公告状态 (0 正常 1 关闭)
  remark: string           // 备注
  createTime: string
  updateTime: string
}
```

**数据库表：** `sys_notice`

---

## 二、多租户实体

### 2.1 租户实体 (SysTenant)

**说明：** 多租户信息

```typescript
interface SysTenant {
  // 基础信息
  id: number               // 租户 ID
  tenantName: string       // 租户名称
  contactUser: string      // 联系人
  contactPhone: string     // 联系电话
  licenseNumber: string    // 统一社会信用代码
  
  // 套餐信息
  packageId: number        // 套餐 ID
  expireTime: string       // 过期时间
  userCount: number        // 用户数量
  maxUserCount: number     // 最大用户数
  
  // 状态
  status: string           // 状态 (0 正常 1 停用)
  delFlag: string          // 删除标志
  
  // 时间
  createTime: string
  updateTime: string
  
  // 关联信息
  package: SysTenantPackage  // 所属套餐
}
```

**数据库表：** `sys_tenant`

| 字段 | 类型 | 说明 | 约束 |
|------|------|------|------|
| id | bigint | 租户 ID | 主键 |
| tenant_name | varchar(50) | 租户名称 | - |
| contact_user | varchar(20) | 联系人 | - |
| contact_phone | varchar(20) | 联系电话 | - |
| license_number | varchar(50) | 统一社会信用代码 | - |
| package_id | bigint | 套餐 ID | 外键 |
| expire_time | datetime | 过期时间 | - |
| user_count | int | 用户数量 | - |
| max_user_count | int | 最大用户数 | - |
| status | char(1) | 状态 | - |
| del_flag | char(1) | 删除标志 | - |

---

### 2.2 租户套餐实体 (SysTenantPackage)

**说明：** 租户套餐配置

```typescript
interface SysTenantPackage {
  // 基础信息
  id: number               // 套餐 ID
  packageName: string      // 套餐名称
  menuIds: number[]        // 菜单权限 ID 列表
  maxUserCount: number     // 最大用户数
  
  // 状态
  status: string           // 状态 (0 正常 1 停用)
  delFlag: string          // 删除标志
  
  // 时间
  createTime: string
  updateTime: string
  
  // 关联信息
  tenants: SysTenant[]     // 套餐下的租户
}
```

**数据库表：** `sys_tenant_package`

---

## 三、工作流实体

### 3.1 流程定义 (WfProcessDefinition)

**说明：** 工作流流程定义

```typescript
interface WfProcessDefinition {
  definitionId: string     // 流程定义 ID
  processKey: string       // 流程标识
  processName: string      // 流程名称
  version: number          // 版本号
  deploymentId: string     // 部署 ID
  resourceName: string     // 资源名称
  
  // 状态
  status: string           // 状态 (active suspended)
  
  // 时间
  createTime: string
  
  // 关联信息
  instances: WfProcessInstance[]  // 流程实例
}
```

---

### 3.2 流程实例 (WfProcessInstance)

**说明：** 工作流流程实例

```typescript
interface WfProcessInstance {
  instanceId: string       // 流程实例 ID
  processKey: string       // 流程标识
  processName: string      // 流程名称
  definitionId: string     // 流程定义 ID
  
  // 业务信息
  businessKey: string      // 业务主键
  businessType: string     // 业务类型
  
  // 状态
  status: string           // 状态 (running completed cancelled)
  
  // 人员
  startUserId: string      // 发起人 ID
  startTime: string        // 开始时间
  endTime: string          // 结束时间
  
  // 关联信息
  tasks: WfTask[]          // 任务列表
}
```

---

### 3.3 任务实体 (WfTask)

**说明：** 工作流任务

```typescript
interface WfTask {
  taskId: string           // 任务 ID
  taskName: string         // 任务名称
  taskKey: string          // 任务标识
  
  // 流程信息
  instanceId: string       // 流程实例 ID
  definitionId: string     // 流程定义 ID
  
  // 人员
  assignee: string         // 办理人
  owner: string            // 拥有人
  
  // 状态
  status: string           // 状态 (pending completed cancelled)
  
  // 时间
  createTime: string
  endTime: string
  
  // 意见
  comment: string          // 审批意见
}
```

---

## 四、日志实体

### 4.1 操作日志 (SysOperLog)

**说明：** 系统操作日志

```typescript
interface SysOperLog {
  operId: number           // 日志 ID
  title: string            // 操作模块
  businessType: number     // 业务类型
  businessTypes: string    // 业务类型数组
  
  // 方法信息
  method: string           // 方法名称
  requestMethod: string    // 请求方式
  
  // 操作人员
  operatorType: number     // 操作人类别
  operName: string         // 操作人员
  deptName: string         // 部门名称
  
  // 请求信息
  operUrl: string          // 请求 URL
  operIp: string           // 操作 IP
  operLocation: string     // 操作地点
  operParam: string        // 请求参数
  
  // 响应信息
  jsonResult: string       // 返回参数
  status: number           // 操作状态 (0 正常 1 异常)
  errorMsg: string         // 错误消息
  
  // 时间
  operTime: string
}
```

**数据库表：** `sys_oper_log`

---

### 4.2 登录日志 (SysLogininfor)

**说明：** 系统登录日志

```typescript
interface SysLogininfor {
  infoId: number           // 日志 ID
  userName: string         // 用户名
  ipaddr: string           // 登录 IP
  loginLocation: string    // 登录地点
  browser: string          // 浏览器
  os: string               // 操作系统
  status: string           // 登录状态 (0 成功 1 失败)
  msg: string              // 提示消息
  loginTime: string        // 登录时间
}
```

**数据库表：** `sys_logininfor`

---

## 五、数据关系

### 5.1 用户关系图

```
SysUser (用户)
├── SysDept (部门)              # 所属部门
├── SysRole[] (角色)            # 拥有角色
├── SysPost[] (岗位)            # 担任岗位
└── SysMenu[] (菜单)            # 权限菜单 (通过角色)
```

### 5.2 角色权限关系

```
SysRole (角色)
├── SysMenu[] (菜单权限)        # 可访问菜单
├── SysUser[] (用户)            # 拥有此角色的用户
└── SysDept[] (数据权限)        # 数据范围部门
```

### 5.3 多租户关系

```
SysTenant (租户)
├── SysTenantPackage (套餐)     # 所属套餐
└── SysUser[] (用户)            # 租户下的用户
```

### 5.4 工作流关系

```
WfProcessDefinition (流程定义)
└── WfProcessInstance[] (流程实例)
    └── WfTask[] (任务)
        └── SysUser (办理人)
```

---

## 六、数据流转

### 6.1 用户登录数据流

```
用户输入 → 前端表单验证 → 密码加密 → API 请求
                                        ↓
                                    后端验证
                                        ↓
                                    生成 Token
                                        ↓
前端存储 Token → Pinia Store → Cookie
                                        ↓
后续请求携带 Token → 后端鉴权 → 返回数据
```

### 6.2 权限数据流

```
用户登录成功
    ↓
获取用户信息 (包含角色、权限)
    ↓
获取菜单树
    ↓
生成路由配置 → 注册到 Vue Router
    ↓
渲染侧边栏菜单
    ↓
用户访问页面 → 路由守卫检查权限
    ↓
按钮权限 → v-hasPermi 指令控制显示
```

### 6.3 工作流数据流

```
用户发起流程
    ↓
填写表单数据 → 提交
    ↓
后端创建流程实例
    ↓
生成待办任务 → 通知审批人
    ↓
审批人处理任务
    ↓
流程流转 → 更新状态
    ↓
流程结束 → 归档
```

---

## 七、前端类型定义

### 7.1 通用类型

```typescript
// 分页查询参数
interface PageQuery {
  pageNum: number
  pageSize: number
}

// 分页响应
interface PageResult<T> {
  rows: T[]
  total: number
}

// 通用响应
interface ApiResponse<T> {
  code: number
  msg: string
  data: T
}
```

### 7.2 用户相关类型

```typescript
// 登录参数
interface LoginForm {
  username: string
  password: string
  code: string
  uuid: string
}

// 登录响应
interface LoginResponse {
  token: string
  userInfo: {
    userId: number
    username: string
    nickName: string
    avatar: string
  }
}

// 用户查询参数
interface UserQuery extends PageQuery {
  userName?: string
  phonenumber?: string
  status?: string
  deptId?: number
}
```

---

**文档版本：** 1.0  
**维护者：** 开发团队  
**最后更新：** 2026-03-16
