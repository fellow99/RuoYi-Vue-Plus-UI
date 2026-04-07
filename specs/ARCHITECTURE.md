# 整体架构文档 (ARCHITECTURE.md)

**版本：** 5.5.3  
**最后更新：** 2026-03-16  
**项目：** plus-ui

---

## 一、系统架构概述

### 1.1 架构风格

plus-ui 采用**前后端分离的分层架构 + 组件化模块设计**：

```
┌─────────────────────────────────────────────────────────────┐
│                      用户浏览器                              │
│                (Vue3 + TS + Element Plus)                    │
└─────────────────────────────────────────────────────────────┘
                              │
                              │ HTTP/HTTPS + JSON
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                   Nginx / CDN 网关                           │
│                  (反向代理/静态资源)                          │
└─────────────────────────────────────────────────────────────┘
                              │
                              │ RESTful API
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                    后端服务层                                │
│            (RuoYi-Vue-Plus Spring Boot)                      │
│  ┌─────────────┬─────────────┬─────────────┬─────────────┐  │
│  │  Controller │   Service   │   Mapper    │   Entity    │  │
│  │    层       │    层       │    层       │    层       │  │
│  └─────────────┴─────────────┴─────────────┴─────────────┘  │
└─────────────────────────────────────────────────────────────┘
                              │
              ┌───────────────┼───────────────┐
              ▼               ▼               ▼
         ┌─────────┐    ┌─────────┐    ┌─────────┐
         │  MySQL  │    │  Redis  │    │  MinIO  │
         │ 数据库   │    │  缓存   │    │  文件   │
         └─────────┘    └─────────┘    └─────────┘
```

### 1.2 架构特点

- **前后端分离：** 前端负责展示交互，后端负责业务逻辑和数据
- **RESTful API：** 标准化接口设计，易于维护和扩展
- **JWT 无状态认证：** Token 认证，支持水平扩展
- **组件化模块：** 组件化设计，职责清晰，易于复用
- **多租户支持：** 前端无感多租户，后端数据隔离
- **响应式设计：** 适配不同屏幕尺寸

---

## 二、前端分层架构

### 2.1 五层架构模型

```
┌────────────────────────────────────────────────────────────┐
│                    Views 层 (页面层)                        │
│  • 页面组件                                                 │
│  • 业务逻辑组装                                             │
│  • 用户交互处理                                             │
└────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌────────────────────────────────────────────────────────────┐
│                 Components 层 (组件层)                       │
│  • 公共组件                                                 │
│  • 业务组件                                                 │
│  • 组件通信                                                 │
└────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌────────────────────────────────────────────────────────────┐
│                  Composables 层 (组合函数)                   │
│  • 逻辑复用                                                 │
│  • 状态管理                                                 │
│  • 业务逻辑封装                                             │
└────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌────────────────────────────────────────────────────────────┐
│                     API 层 (接口层)                          │
│  • HTTP 请求封装                                             │
│  • 接口定义                                                 │
│  • 请求/响应拦截                                            │
└────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌────────────────────────────────────────────────────────────┐
│                   Store 层 (状态层)                          │
│  • 全局状态管理                                             │
│  • 数据持久化                                               │
│  • 状态同步                                                 │
└────────────────────────────────────────────────────────────┘
```

### 2.2 各层职责详解

#### Views 层 (页面层)
- **位置：** `src/views/`
- **职责：**
  - 页面级组件
  - 业务逻辑组装
  - 用户交互处理
  - 路由守卫
  - 权限控制

#### Components 层 (组件层)
- **位置：** `src/components/`
- **职责：**
  - 公共组件（Breadcrumb、Pagination、RightToolbar 等）
  - 业务组件（Editor、FileUpload、ImageUpload 等）
  - 流程组件（flowChart、approvalButton 等）
  - 组件 props/emit 接口定义

#### Composables 层 (组合函数)
- **位置：** `src/hooks/`
- **职责：**
  - 可复用逻辑封装
  - 业务逻辑抽象
  - 状态管理封装
  - 生命周期管理

#### API 层 (接口层)
- **位置：** `src/api/`
- **职责：**
  - HTTP 请求封装
  - 接口定义和类型
  - 请求参数验证
  - 响应数据处理

#### Store 层 (状态层)
- **位置：** `src/store/`
- **职责：**
  - 全局状态管理 (Pinia)
  - 用户信息状态
  - 权限路由状态
  - 系统设置状态

---

## 三、模块划分

### 3.1 功能模块结构

```
plus-ui/
├── 系统管理模块 (system/)
│   ├── 租户管理 (tenant/)
│   ├── 租户套餐 (tenantPackage/)
│   ├── 用户管理 (user/)
│   ├── 角色管理 (role/)
│   ├── 部门管理 (dept/)
│   ├── 岗位管理 (post/)
│   ├── 菜单管理 (menu/)
│   ├── 字典管理 (dict/)
│   ├── 参数配置 (config/)
│   ├── 通知公告 (notice/)
│   ├── 客户端管理 (client/)
│   └── 文件管理 (oss/)
├── 监控模块 (monitor/)
│   ├── 在线用户 (online/)
│   ├── 登录日志 (logininfor/)
│   ├── 操作日志 (operlog/)
│   ├── 缓存监控 (cache/)
│   ├── 服务监控 (admin/)
│   └── 分布式任务 (snailjob/)
├── 工具模块 (tool/)
│   └── 代码生成 (gen/)
├── 工作流模块 (workflow/)
│   ├── 流程定义 (processDefinition/)
│   ├── 流程实例 (processInstance/)
│   ├── 任务管理 (task/)
│   ├── 请假申请 (leave/)
│   ├── 流程分类 (category/)
│   └── SpEL 表达式 (spel/)
└── 演示模块 (demo/)
    ├── 功能演示 (demo/)
    └── 树形演示 (tree/)
```

### 3.2 模块统计表

| 模块分类 | 子模块数 | 页面数 | API 模块数 |
|---------|---------|-------|-----------|
| 系统管理 | 12 | 23 | 14 |
| 监控模块 | 6 | 7 | 4 |
| 工具模块 | 1 | 5 | 1 |
| 工作流模块 | 6 | 12 | 7 |
| 演示模块 | 2 | 2 | 2 |
| **总计** | **27** | **55** | **28** |

---

## 四、数据流向

### 4.1 请求处理流程

```
用户操作 → Vue 组件 → Composables → API → Axios 拦截器
                                              ↓
                                        HTTP 请求
                                              ↓
                                        后端服务
                                              ↓
                                        HTTP 响应
                                              ↓
Axios 拦截器 → 响应处理 → Store 更新 → 组件渲染 → 用户界面
```

### 4.2 认证授权流程

```
用户登录 → 提交 credentials → API 调用 → 后端验证
                                      ↓
                                  返回 Token
                                      ↓
                              存储 Token (Pinia + Cookie)
                                      ↓
后续请求 → 自动携带 Token → 后端权限校验 → 返回数据
```

### 4.3 动态路由加载流程

```
用户登录成功 → 获取用户信息 → 获取菜单权限
                                ↓
                        生成动态路由配置
                                ↓
                        路由表注册 (router.addRoute)
                                ↓
                        渲染侧边栏菜单
                                ↓
                        用户访问页面
```

---

## 五、组件通信方式

### 5.1 组件通信模式

| 通信方式 | 使用场景 | 说明 |
|----------|---------|------|
| Props/Emits | 父子组件通信 | 单向数据流，子组件向父组件发送事件 |
| Provide/Inject | 跨层级组件通信 | 祖先组件向后代组件提供数据 |
| Pinia Store | 全局状态共享 | 任意组件访问全局状态 |
| Event Bus | 兄弟组件通信 | 通过 mitt 等事件总线 |
| v-model | 双向数据绑定 | 表单组件常用 |

### 5.2 组件通信示例

```typescript
// 父子组件通信 (Props/Emits)
// 子组件
const emit = defineEmits<{
  change: [value: string]
}>()

// 父组件
const handleChange = (value: string) => {
  // 处理子组件事件
}
```

```typescript
// Pinia Store 通信
// Store 定义
export const useUserStore = defineStore('user', {
  state: () => ({
    token: '',
    userInfo: null
  }),
  actions: {
    setToken(token: string) {
      this.token = token
    }
  }
})

// 组件使用
const userStore = useUserStore()
userStore.setToken('xxx')
```

---

## 六、与后端交互模式

### 6.1 API 调用规范

```typescript
// API 定义 (src/api/system/user/index.ts)
import request from '@/utils/request'
import type { User, UserQuery, UserVO } from './types'

export function listUser(query: UserQuery) {
  return request<UserVO[]>({
    url: '/system/users',
    method: 'get',
    params: query
  })
}

export function getUser(userId: number) {
  return request<User>({
    url: `/system/users/${userId}`,
    method: 'get'
  })
}

export function createUser(data: User) {
  return request({
    url: '/system/users',
    method: 'post',
    data: data
  })
}
```

### 6.2 请求拦截器

```typescript
// Axios 请求拦截器 (src/utils/request.ts)
service.interceptors.request.use(
  config => {
    // 添加 Token
    const token = useUserStore().token
    if (token) {
      config.headers['Authorization'] = `Bearer ${token}`
    }
    // 添加租户 ID
    const tenantId = useAppStore().tenantId
    if (tenantId) {
      config.headers['Tenant-Id'] = tenantId
    }
    return config
  },
  error => {
    return Promise.reject(error)
  }
)
```

### 6.3 响应拦截器

```typescript
// Axios 响应拦截器
service.interceptors.response.use(
  response => {
    const res = response.data
    // 业务错误处理
    if (res.code !== 200) {
      ElMessage.error(res.msg || 'Error')
      return Promise.reject(new Error(res.msg || 'Error'))
    }
    return res.data
  },
  error => {
    // HTTP 错误处理
    ElMessage.error(error.message || 'Request Error')
    return Promise.reject(error)
  }
)
```

---

## 七、权限控制架构

### 7.1 权限类型

| 权限类型 | 控制方式 | 实现位置 |
|----------|---------|---------|
| 路由权限 | 路由守卫 | `src/permission.ts` |
| 菜单权限 | 动态路由 | `src/store/modules/permission.ts` |
| 按钮权限 | 指令/函数 | `v-hasPermi` 指令 |
| 数据权限 | 后端控制 | 后端数据范围过滤 |

### 7.2 权限指令

```typescript
// 权限指令 (src/directive/permission/index.ts)
export const hasPermi = {
  mounted(el: HTMLElement, binding: DirectiveBinding) {
    const { value } = binding
    const permissions = useUserStore().permissions
    
    if (value && value instanceof Array && value.length > 0) {
      const hasPermission = permissions.some(permission => 
        value.includes(permission)
      )
      if (!hasPermission) {
        el.parentNode && el.parentNode.removeChild(el)
      }
    }
  }
}
```

### 7.3 路由守卫

```typescript
// 路由权限守卫 (src/permission.ts)
router.beforeEach(async (to, from, next) => {
  NProgress.start()
  
  // 设置页面标题
  document.title = getPageTitle(to.meta.title)
  
  // 检查 Token
  if (getToken()) {
    if (to.path === '/login') {
      next({ path: '/' })
      NProgress.done()
    } else {
      const userStore = useUserStore()
      const permissionStore = usePermissionStore()
      
      // 检查是否已获取用户信息
      if (!userStore.name) {
        try {
          // 获取用户信息
          await userStore.getInfo()
          // 生成动态路由
          const accessRoutes = await permissionStore.generateRoutes()
          // 添加路由
          accessRoutes.forEach(route => {
            router.addRoute(route)
          })
          next({ ...to, replace: true })
        } catch (error) {
          // Token 失效，跳转登录
          await userStore.resetToken()
          location.href = '/login'
        }
      } else {
        next()
      }
    }
  } else {
    // 无 Token，判断是否在白名单
    if (whiteList.indexOf(to.path) !== -1) {
      next()
    } else {
      next(`/login?redirect=${to.path}`)
      NProgress.done()
    }
  }
})
```

---

## 八、状态管理架构

### 8.1 Store 模块划分

| Store 模块 | 说明 | 主要状态 |
|-----------|------|---------|
| app | 应用全局状态 | 侧边栏状态、主题、布局 |
| user | 用户信息状态 | Token、用户信息、权限 |
| permission | 权限路由状态 | 路由表、菜单 |
| settings | 系统设置状态 | 系统配置 |
| tagsView | 标签页视图状态 | 标签页列表 |
| dict | 字典数据状态 | 字典数据缓存 |
| notice | 通知公告状态 | 未读通知数 |

### 8.2 Store 使用示例

```typescript
// Store 定义 (src/store/modules/user.ts)
export const useUserStore = defineStore('user', () => {
  const token = ref<string>('')
  const userInfo = ref<UserInfo | null>(null)
  const permissions = ref<string[]>([])
  
  // 登录
  const login = async (loginForm: LoginForm) => {
    const { data } = await loginApi(loginForm)
    token.value = data.token
    setToken(data.token)
  }
  
  // 获取用户信息
  const getInfo = async () => {
    const { data } = await getInfoApi()
    userInfo.value = data.user
    permissions.value = data.permissions
  }
  
  // 登出
  const logout = async () => {
    await logoutApi()
    resetToken()
  }
  
  // 重置 Token
  const resetToken = () => {
    token.value = ''
    userInfo.value = null
    permissions.value = []
    removeToken()
  }
  
  return {
    token,
    userInfo,
    permissions,
    login,
    getInfo,
    logout,
    resetToken
  }
})
```

---

## 九、安全架构

### 9.1 前端安全措施

| 安全措施 | 说明 | 实现方式 |
|----------|------|---------|
| XSS 防护 | 防止跨站脚本攻击 | Vue 自动转义、DOMPurify |
| CSRF 防护 | 防止跨站请求伪造 | Token 验证、SameSite Cookie |
| 请求加密 | 敏感数据加密传输 | RSA + AES 混合加密 |
| 密码加密 | 登录密码加密 | JSencrypt RSA 加密 |
| 权限控制 | 按钮级别权限 | 权限指令、路由守卫 |

### 9.2 密码加密示例

```typescript
// 密码 RSA 加密 (src/utils/ruoyi.ts)
import JSEncrypt from 'jsencrypt'

export function encrypt(str: string) {
  const publicKey = '-----BEGIN PUBLIC KEY-----\n...'
  const encrypt = new JSEncrypt()
  encrypt.setPublicKey(publicKey)
  return encrypt.encrypt(str)
}
```

---

## 十、性能优化

### 10.1 构建优化

- **代码分割：** 路由懒加载、组件异步加载
- **Tree Shaking:** 移除未使用代码
- **按需加载：** Element Plus 按需导入
- **资源压缩：** Gzip/Brotli 压缩
- **CDN 加速：** 静态资源 CDN 分发

### 10.2 运行时优化

- **虚拟滚动：** 大数据列表使用 vxe-table
- **图片懒加载：** 图片滚动到视口再加载
- **防抖节流：** 频繁触发事件优化
- **缓存策略：** 字典数据、配置数据缓存

### 10.3 路由懒加载

```typescript
// 路由懒加载 (src/router/index.ts)
const routes = [
  {
    path: '/system/user',
    component: Layout,
    children: [
      {
        path: 'index',
        component: () => import('@/views/system/user/index.vue'),
        name: 'User',
        meta: { title: '用户管理', icon: 'user' }
      }
    ]
  }
]
```

---

**文档版本：** 1.0  
**维护者：** 开发团队  
**最后更新：** 2026-03-16
