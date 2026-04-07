# 对外接口模型 (overall-api.md)

**版本：** 5.5.3  
**最后更新：** 2026-03-16  
**项目：** plus-ui

---

## 一、API 规范

### 1.1 RESTful 风格

plus-ui 遵循 RESTful API 设计规范，使用标准的 HTTP 方法和状态码。

**HTTP 方法：**

| 方法 | 用途 | 幂等 |
|------|------|------|
| GET | 查询资源 | 是 |
| POST | 新建资源 | 否 |
| PUT | 更新资源 (全量) | 是 |
| PATCH | 更新资源 (部分) | 否 |
| DELETE | 删除资源 | 是 |

**URL 设计规范：**

```
# 资源集合
GET    /api/resource              # 获取资源列表
POST   /api/resource              # 创建新资源

# 单个资源
GET    /api/resource/:id          # 获取指定资源
PUT    /api/resource/:id          # 更新指定资源
DELETE /api/resource/:id          # 删除指定资源

# 嵌套资源
GET    /api/resource/:id/sub      # 获取子资源
POST   /api/resource/:id/sub      # 创建子资源
```

### 1.2 请求规范

#### 请求头 (Headers)

```http
# 必需头
Content-Type: application/json     # 请求体类型
Authorization: Bearer {token}      # 认证 Token
Tenant-Id: {tenantId}              # 租户 ID (多租户)

# 可选头
X-Request-ID: {uuid}               # 请求 ID (追踪用)
X-Timestamp: {timestamp}           # 时间戳 (防重放)
```

#### 查询参数 (Query Parameters)

```typescript
// 分页参数
{
  pageNum: number      // 页码 (从 1 开始)
  pageSize: number     // 每页数量
}

// 排序参数
{
  orderByColumn: string  // 排序字段
  isAsc: string          // 排序方式 (asc/desc)
}

// 过滤参数
{
  fieldName: value     // 字段过滤
  ...
}
```

#### 请求体 (Request Body)

```typescript
// 创建/更新资源
{
  field1: string,
  field2: number,
  field3: boolean,
  ...
}
```

### 1.3 响应规范

#### 统一响应格式

```typescript
// 成功响应
{
  "code": 200,           // 状态码
  "msg": "操作成功",      // 消息
  "data": {              // 数据
    // 业务数据
  }
}

// 分页响应
{
  "code": 200,
  "msg": "查询成功",
  "rows": [              // 数据列表
    { /* 数据项 */ }
  ],
  "total": 100           // 总数
}

// 错误响应
{
  "code": 400,           // 错误码
  "msg": "参数错误"       // 错误消息
}
```

#### HTTP 状态码

| 状态码 | 说明 | 处理方式 |
|--------|------|---------|
| 200 | 成功 | 正常处理响应数据 |
| 400 | 参数错误 | 检查请求参数 |
| 401 | 未授权 | 跳转登录页 |
| 403 | 无权限 | 显示无权限提示 |
| 404 | 资源不存在 | 显示 404 页面 |
| 500 | 服务器错误 | 显示错误提示 |

---

## 二、认证授权

### 2.1 JWT Token 认证

**认证流程：**

```
1. 用户登录 → 提交用户名密码
2. 后端验证 → 生成 JWT Token
3. 返回 Token → 前端存储 (Pinia + Cookie)
4. 后续请求 → 自动携带 Token
5. 后端验证 Token → 返回数据
```

**Token 存储：**

```typescript
// Pinia Store
const userStore = useUserStore()
userStore.token = 'xxx'

// Cookie (备用)
Cookies.set('Admin-Token', 'xxx', { expires: 7 })
```

**请求携带：**

```typescript
// Axios 拦截器
service.interceptors.request.use(config => {
  const token = useUserStore().token
  if (token) {
    config.headers['Authorization'] = `Bearer ${token}`
  }
  return config
})
```

### 2.2 Token 刷新

**刷新策略：**

```typescript
// Token 即将过期时自动刷新
const refreshToken = async () => {
  try {
    const { data } = await refreshApi()
    userStore.setToken(data.token)
    return data.token
  } catch (error) {
    // 刷新失败，重新登录
    userStore.logout()
    location.href = '/login'
  }
}
```

### 2.3 权限控制

#### 菜单权限

```typescript
// 后端返回菜单树
const menus = await getMenuApi()

// 生成路由配置
const routes = generateRoutes(menus)

// 注册路由
routes.forEach(route => {
  router.addRoute(route)
})
```

#### 按钮权限

```vue
<!-- 权限指令 -->
<el-button v-hasPermi="['system:user:add']">
  新增用户
</el-button>

<!-- 权限函数 -->
<el-button v-if="hasPermi('system:user:edit')">
  编辑
</el-button>
```

---

## 三、错误处理

### 3.1 错误类型

```typescript
// 业务错误
interface BusinessError {
  code: number
  msg: string
}

// HTTP 错误
interface HttpError {
  status: number
  statusText: string
  message: string
}

// 网络错误
interface NetworkError {
  message: string
  isNetworkError: true
}
```

### 3.2 错误处理策略

```typescript
// Axios 响应拦截器
service.interceptors.response.use(
  response => {
    const res = response.data
    
    // 业务错误
    if (res.code !== 200) {
      ElMessage.error(res.msg || 'Error')
      
      // 401: Token 失效
      if (res.code === 401) {
        userStore.logout()
        location.href = '/login'
      }
      
      return Promise.reject(new Error(res.msg || 'Error'))
    }
    
    return res.data
  },
  error => {
    // HTTP 错误
    let message = '网络错误'
    
    if (error.response) {
      switch (error.response.status) {
        case 400:
          message = '参数错误'
          break
        case 401:
          message = '未授权，请重新登录'
          break
        case 403:
          message = '拒绝访问'
          break
        case 404:
          message = '请求地址不存在'
          break
        case 500:
          message = '服务器内部错误'
          break
        default:
          message = error.response.data?.msg || '未知错误'
      }
    } else if (error.request) {
      message = '网络异常，请检查网络连接'
    }
    
    ElMessage.error(message)
    return Promise.reject(error)
  }
)
```

### 3.3 错误码说明

| 错误码 | 说明 | 处理方式 |
|--------|------|---------|
| 200 | 成功 | - |
| 400 | 参数错误 | 检查请求参数 |
| 401 | 未授权 | 跳转登录 |
| 403 | 无权限 | 显示提示 |
| 404 | 资源不存在 | 显示 404 |
| 500 | 服务器错误 | 联系管理员 |
| 600 | 验证码错误 | 刷新验证码 |
| 601 | 用户名或密码错误 | 提示用户 |
| 602 | 用户已被禁用 | 联系管理员 |

---

## 四、数据验证

### 4.1 前端验证

```typescript
// 表单验证规则
const rules = {
  userName: [
    { required: true, message: '请输入用户名', trigger: 'blur' },
    { min: 2, max: 20, message: '长度在 2 到 20 个字符', trigger: 'blur' }
  ],
  password: [
    { required: true, message: '请输入密码', trigger: 'blur' },
    { min: 6, max: 20, message: '长度在 6 到 20 个字符', trigger: 'blur' }
  ],
  email: [
    { type: 'email', message: '请输入正确的邮箱', trigger: 'blur' }
  ],
  phonenumber: [
    { pattern: /^1[3-9]\d{9}$/, message: '请输入正确的手机号码', trigger: 'blur' }
  ]
}
```

### 4.2 后端验证

```typescript
// 请求参数验证
interface CreateUserDTO {
  userName: string       // 必填，2-20 字符
  password: string       // 必填，6-20 字符
  email?: string         // 可选，邮箱格式
  phonenumber?: string   // 可选，手机格式
  deptId?: number        // 可选
  roleIds?: number[]     // 可选
}
```

---

## 五、文件上传

### 5.1 上传接口

```typescript
// 通用上传接口
POST /common/upload

// 请求
Content-Type: multipart/form-data

// 参数
file: File              // 文件对象

// 响应
{
  code: 200,
  msg: "上传成功",
  data: {
    url: string,        // 文件 URL
    fileName: string,   // 文件名
    fileSize: number    // 文件大小
  }
}
```

### 5.2 上传组件

```vue
<template>
  <el-upload
    :action="uploadUrl"
    :headers="uploadHeaders"
    :on-success="handleSuccess"
    :on-error="handleError"
    :before-upload="beforeUpload"
  >
    <el-button type="primary">点击上传</el-button>
  </el-upload>
</template>

<script setup lang="ts">
const userStore = useUserStore()
const uploadUrl = import.meta.env.VITE_APP_BASE_API + '/common/upload'

const uploadHeaders = computed(() => ({
  Authorization: `Bearer ${userStore.token}`
}))

const beforeUpload = (file: File) => {
  // 文件大小限制 (10MB)
  if (file.size > 10 * 1024 * 1024) {
    ElMessage.error('文件大小不能超过 10MB')
    return false
  }
  return true
}

const handleSuccess = (response: any) => {
  if (response.code === 200) {
    ElMessage.success('上传成功')
    // 处理返回的文件 URL
  } else {
    ElMessage.error(response.msg)
  }
}
</script>
```

### 5.3 图片上传

```vue
<template>
  <image-upload v-model="imageUrl" />
</template>

<script setup lang="ts">
const imageUrl = ref('')
</script>
```

---

## 六、数据导出

### 6.1 导出接口

```typescript
// 导出接口
GET /system/users/export

// 参数
{
  userName?: string
  phonenumber?: string
  status?: string
  ...
}

// 响应
Content-Type: application/octet-stream
Content-Disposition: attachment; filename="users.xlsx"
```

### 6.2 导出实现

```typescript
import { saveAs } from 'file-saver'

// 导出用户
export function exportUser(query: UserQuery) {
  return request({
    url: '/system/users/export',
    method: 'get',
    params: query,
    responseType: 'blob'  // 重要：设置为 blob
  }).then(async (data: Blob) => {
    const blob = new Blob([data], {
      type: 'application/vnd.openxmlformats-officedocument.spreadsheetml.sheet'
    })
    saveAs(blob, `用户_${new Date().getTime()}.xlsx`)
  })
}
```

---

## 七、WebSocket 通信

### 7.1 连接建立

```typescript
// WebSocket 连接
const ws = new WebSocket(`ws://localhost:8080/ws?token=${token}`)

ws.onopen = () => {
  console.log('WebSocket 连接成功')
}

ws.onmessage = (event) => {
  const data = JSON.parse(event.data)
  // 处理消息
}

ws.onerror = (error) => {
  console.error('WebSocket 错误', error)
}

ws.onclose = () => {
  console.log('WebSocket 连接关闭')
}
```

### 7.2 消息推送

```typescript
// 发送消息
ws.send(JSON.stringify({
  type: 'notification',
  data: { /* 消息内容 */ }
}))
```

---

## 八、API 调用示例

### 8.1 用户管理 API

```typescript
// src/api/system/user/index.ts
import request from '@/utils/request'
import type { User, UserQuery, UserVO } from './types'

// 用户列表
export function listUser(query: UserQuery) {
  return request<UserVO[]>({
    url: '/system/users',
    method: 'get',
    params: query
  })
}

// 用户详情
export function getUser(userId: number) {
  return request<User>({
    url: `/system/users/${userId}`,
    method: 'get'
  })
}

// 新增用户
export function createUser(data: User) {
  return request({
    url: '/system/users',
    method: 'post',
    data: data
  })
}

// 修改用户
export function updateUser(data: User) {
  return request({
    url: '/system/users',
    method: 'put',
    data: data
  })
}

// 删除用户
export function deleteUser(userIds: number[]) {
  return request({
    url: `/system/users/${userIds.join(',')}`,
    method: 'delete'
  })
}

// 重置密码
export function resetUserPassword(userId: number, password: string) {
  return request({
    url: `/system/users/${userId}/password`,
    method: 'put',
    data: { password }
  })
}

// 分配角色
export function assignUserRole(userId: number, roleIds: number[]) {
  return request({
    url: '/system/users/authRole',
    method: 'put',
    data: { userId, roleIds }
  })
}
```

### 8.2 类型定义

```typescript
// src/api/system/user/types.ts

// 用户 VO (视图对象)
export interface UserVO {
  userId: number
  userName: string
  nickName: string
  dept: { deptName: string }
  phonenumber: string
  status: string
  createTime: string
}

// 用户详情
export interface User {
  userId?: number
  userName: string
  nickName: string
  password?: string
  email: string
  phonenumber: string
  sex: string
  avatar: string
  status: string
  remark: string
  deptId?: number
  postIds?: number[]
  roleIds?: number[]
}

// 查询参数
export interface UserQuery {
  userName?: string
  phonenumber?: string
  status?: string
  deptId?: number
  pageNum: number
  pageSize: number
}
```

### 8.3 组件调用

```vue
<template>
  <div class="user-container">
    <!-- 搜索表单 -->
    <el-form :model="queryParams" inline>
      <el-form-item label="用户名">
        <el-input v-model="queryParams.userName" />
      </el-form-item>
      <el-form-item>
        <el-button type="primary" @click="handleQuery">查询</el-button>
      </el-form-item>
    </el-form>
    
    <!-- 用户列表 -->
    <el-table :data="userList" v-loading="loading">
      <el-table-column prop="userName" label="用户名" />
      <el-table-column prop="nickName" label="昵称" />
      <el-table-column prop="phonenumber" label="手机号" />
      <el-table-column label="操作">
        <template #default="{ row }">
          <el-button @click="handleUpdate(row)">编辑</el-button>
          <el-button @click="handleDelete(row)">删除</el-button>
        </template>
      </el-table-column>
    </el-table>
    
    <!-- 分页 -->
    <pagination
      v-model:total="total"
      v-model:page="queryParams.pageNum"
      v-model:limit="queryParams.pageSize"
      @pagination="getList"
    />
  </div>
</template>

<script setup lang="ts">
import { listUser, deleteUser } from '@/api/system/user'
import type { UserVO, UserQuery } from '@/api/system/user/types'

const loading = ref(false)
const userList = ref<UserVO[]>([])
const total = ref(0)

const queryParams = ref<UserQuery>({
  pageNum: 1,
  pageSize: 10,
  userName: undefined
})

// 获取列表
const getList = async () => {
  loading.value = true
  try {
    const data = await listUser(queryParams.value)
    userList.value = data.rows
    total.value = data.total
  } catch (error) {
    console.error(error)
  } finally {
    loading.value = false
  }
}

// 查询
const handleQuery = () => {
  queryParams.value.pageNum = 1
  getList()
}

// 删除
const handleDelete = async (row: UserVO) => {
  try {
    await ElMessageBox.confirm(`确认删除用户 "${row.userName}"？`, '警告', {
      type: 'warning'
    })
    await deleteUser([row.userId])
    ElMessage.success('删除成功')
    getList()
  } catch (error) {
    if (error !== 'cancel') {
      console.error(error)
    }
  }
}

onMounted(() => {
  getList()
})
</script>
```

---

**文档版本：** 1.0  
**维护者：** 开发团队  
**最后更新：** 2026-03-16
