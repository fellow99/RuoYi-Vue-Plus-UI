# 宪法原则文档 (constitution.md)

**版本：** 6.0.0  
**最后更新：** 2026-08-10  
**项目：** plus-ui (RuoYi-Vue-Plus-UI)

---

## 一、项目开发原则

### 1.1 核心价值观

1. **简单优于复杂**
   - 代码要简洁易懂，避免过度设计
   - 优先使用简单方案，复杂方案需充分论证
   - 保持代码可读性，让新人能快速上手
   - 一个组件只做一件事，做好一件事

2. **约定优于配置**
   - 遵循项目既定规范和约定
   - 减少不必要的配置项
   - 统一命名规范、目录结构、代码风格
   - 使用默认约定，减少显式配置

3. **实用优于完美**
   - 解决实际问题优先
   - 避免过度优化和过早优化
   - 迭代改进，持续优化
   - 80% 的功能满足 90% 的场景

4. **安全优于便利**
   - 安全考虑优先于使用便利
   - 输入验证、输出编码、权限控制
   - 不信任任何外部输入
   - 敏感操作必须二次确认

### 1.2 架构原则

1. **组件化设计**
   - 高内聚低耦合
   - 功能以组件形式组织，按需使用
   - 组件之间通过明确定义的接口通信
   - 避免组件间循环依赖

2. **TypeScript 优先**
   - 所有新代码使用 TypeScript 编写
   - 利用类型推断，必要时显式声明
   - 完善的类型定义，类型安全优于类型断言
   - 实际配置：`strict: true`，但 `noImplicitAny`、`strictNullChecks`、`strictFunctionTypes` 因历史代码兼容暂时关闭

3. **Composition API 优先**
   - 使用 `<script setup>` 语法
   - 优先使用组合式 API
   - 逻辑复用通过 Composables 实现
   - Options API 仅用于极少数遗留场景

4. **可扩展性优先**
   - 预留扩展点，支持自定义扩展
   - 配置化设计，支持行为定制
   - 通过环境变量实现多环境配置切换

### 1.3 开发流程原则

1. **需求先行** — 开发前明确需求和验收标准
2. **设计先行** — 复杂功能先设计后编码
3. **测试伴随** — 功能完成，测试完成（框架：Vitest）
4. **文档同步** — 代码变更，文档同步

### 1.4 代码提交原则

1. **小步提交** — 每次提交解决一个问题
2. **规范提交** — 遵循 Conventional Commits 规范
3. **完整提交** — 提交包含所有相关文件
4. **及时提交** — 完成功能及时提交

---

## 二、代码规范原则

### 2.1 命名规范

| 类型 | 规范 | 示例 |
|------|------|------|
| 组件名 | 大驼峰 PascalCase，多词 | `UserList`, `DictTag`, `AiChatPage` |
| 组件文件名 | 小写 + 短横线 kebab-case | `user-list.vue`, `dict-tag.vue` |
| 变量/函数 | 小驼峰 camelCase | `userName`, `getUserList` |
| 常量 | 全大写下划线 UPPER_SNAKE_CASE | `MAX_COUNT`, `API_BASE_URL` |
| 类型/接口 | 大驼峰 PascalCase | `User`, `UserQuery`, `DefaultSettings` |
| 枚举 | 大驼峰 PascalCase | `LanguageEnum`, `NavTypeEnum` |
| CSS 类名 | 小写 + 短横线 kebab-case | `user-list`, `btn-primary` |
| Store 模块 | 小写 camelCase | `user`, `permission`, `notice` |
| 目录名 | 小写 + 短横线 kebab-case | `tags-view`, `online-user` |

### 2.2 组件开发规范

1. **组件命名**
   - 组件名必须多词（除根组件 App.vue）
   - 组件名反映功能，而非内容
   - 使用 `defineOptions({ name: '...' })` 显式声明组件名
   - 基础组件加前缀区分（如 `BaseButton`, `AppIcon`）

2. **Props 定义**
   ```typescript
   // ✅ 推荐：使用 defineProps 泛型
   const props = defineProps<{
     modelValue: string
     disabled?: boolean
     size?: 'small' | 'default' | 'large'
   }>()

   // ❌ 不推荐：对象语法
   defineProps({
     modelValue: String,
     disabled: Boolean
   })
   ```

3. **Emits 定义**
   ```typescript
   // ✅ 推荐：使用 defineEmits 泛型
   const emit = defineEmits<{
     'update:modelValue': [value: string]
     change: [value: string]
     click: [event: MouseEvent]
   }>()

   // 调用
   emit('update:modelValue', newValue)
   ```

4. **组件结构**
   ```vue
   <script setup lang="ts">
   // 1. 组件名声明（如需要）
   defineOptions({ name: 'XxxComponent' })

   // 2. Props
   const props = defineProps<{...}>()

   // 3. Emits
   const emit = defineEmits<{...}>()

   // 4. 导入
   import {} from '...'

   // 5. Store
   const store = useXxxStore()
   const { xxx } = storeToRefs(store)

   // 6. 组合式函数
   const { xxx } = useXxx()

   // 7. 响应式数据
   const xxx = ref()

   // 8. 计算属性
   const xxx = computed(() => {})

   // 9. 方法
   function xxx() {}

   // 10. 生命周期
   onMounted(() => {})
   </script>

   <template>
     <!-- 模板内容 -->
   </template>

   <style lang="scss" scoped>
   /* 样式 */
   </style>
   ```

### 2.3 TypeScript 规范

1. **类型定义**
   ```typescript
   // ✅ 推荐：使用 interface 定义对象类型
   interface User {
     id: number
     name: string
     email?: string
   }

   // ✅ 推荐：使用 type 定义联合类型
   type Status = 'active' | 'inactive' | 'pending'

   // ❌ 避免：使用 any
   const data: any = {}

   // ✅ 推荐：使用 unknown 或具体类型
   const data: unknown = {}
   ```

2. **泛型使用**
   ```typescript
   // ✅ 推荐：有意义的泛型名
   function getData<T>(url: string): Promise<T> {}

   // 使用
   interface User { name: string }
   const user = await getData<User>('/user')
   ```

3. **类型推断**
   ```typescript
   // ✅ 推荐：利用类型推断
   const count = ref(0)  // 自动推断为 Ref<number>

   // ✅ 必要时显式声明
   const list = ref<User[]>([])
   ```

4. **实际编译器配置**
   - `strict: true` 为核心约束
   - `noImplicitAny: false` — 历史代码兼容，新代码避免隐式 any
   - `strictNullChecks: false` — 历史代码兼容，新代码自行做好空值处理
   - `strictFunctionTypes: false` — 参数类型双变，保持灵活性

### 2.4 注释规范

1. **文件注释** — 每个文件开头注释说明用途
   ```typescript
   /**
    * 用户管理 API
    * @module api/system/user
    */
   ```

2. **函数注释** — 公共函数必须有 JSDoc 注释
   ```typescript
   /**
    * 获取用户列表
    * @param query — 查询参数
    * @returns 用户列表
    */
   export function listUser(query: UserQuery) {
     // ...
   }
   ```

3. **复杂逻辑** — 复杂业务逻辑必须有注释说明
   ```typescript
   // 计算分页偏移量
   const offset = (pageNum - 1) * pageSize
   ```

4. **TODO 标记** — 未完成的功能使用 TODO / FIXME 标记
   ```typescript
   // TODO: 待优化性能
   // FIXME: 修复边界情况
   ```

---

## 三、技术选型原则

### 3.1 技术选型标准

1. **成熟稳定** — 选择经过生产验证的技术
2. **社区活跃** — 选择社区活跃、文档完善的技术
3. **性能优先** — 在满足功能前提下选择性能更好的技术
4. **TypeScript 支持** — 优先选择 TypeScript 支持良好的库

### 3.2 核心技术栈

| 类别 | 技术 | 版本 | 选择理由 |
|------|------|------|----------|
| 框架 | Vue 3 | 3.5.40 | Composition API、性能优秀、生态完善 |
| 语言 | TypeScript | 6.0.3 | 类型安全、代码智能提示、重构友好 |
| UI 库 | Element Plus | 2.14.3 | 企业级组件、Vue 3 原生、主题定制 |
| 状态管理 | Pinia | 4.0.2 | 轻量简洁、TypeScript 原生支持、模块化 |
| 路由 | Vue Router | 5.2.0 | Vue 3 官方路由、动态路由支持 |
| HTTP | Axios | 1.18.1 | 功能完善、拦截器、浏览器兼容性好 |
| 构建 | Vite 8 + Rolldown | 8.1.5 | 极速启动、HMR 热更新、高效构建 |
| CSS | UnoCSS (Wind3) | 66.7.5 | 原子化 CSS、按需生成、高性能、轻量化 |
| 包管理 | pnpm | >=10.0.0 | 快速、节省磁盘、严格依赖管理 |
| 代码检查 | oxlint | 1.75.0 | Rust 实现，速度提升 50-100x |
| 代码格式化 | oxfmt | 0.60.0 | Rust 实现，统一代码风格 |
| 类型检查 | Vue TSC | 3.3.8 | Vue SFC TypeScript 类型检查 |
| 测试 | Vitest | 4.1.10 | Vite 原生测试框架 |
| 图表 | ECharts | 6.1.0 | 服务监控仪表盘、数据可视化 |

### 3.3 v6 相比 v5 关键技术变更

| 类别 | v5 (5.X) | v6 (6.X) | 变更原因 |
|------|----------|----------|----------|
| 包管理器 | npm | pnpm | 更快、更省磁盘、严格依赖 |
| 构建工具 | Vite 4.x | Vite 8.x + Rolldown | 性能大幅提升 |
| TypeScript | 5.x | 6.0 | 语言特性升级 |
| Vue | 3.3 | 3.5.40 | Bug 修复 + 性能优化 |
| Pinia | 2.x | 4.0.2 | API 升级 |
| Vue Router | 4.x | 5.2.0 | 新特性支持 |
| Element Plus | 2.3 | 2.14.3 | 组件增加、Bug 修复 |
| 样式方案 | Tailwind CSS | UnoCSS (Wind3) | 更轻量、更灵活、按需生成 |
| 代码检查 | ESLint + Prettier | oxlint + oxfmt | Rust 实现，速度提升 50-100x |
| 消息推送 | — | SSE / WebSocket 统一推送 | 新增消息中心 |
| AI 模块 | — | SnailAI Chat 页面 | 新增 AI 智能聊天 |
| 租户管理 | 支持 | 移除 | v6 后台不再携带租户功能 |

---

## 四、安全原则

### 4.1 认证授权

1. **JWT Token 认证** — Token 存储于 Pinia 和 Cookie，Axios 拦截器自动注入请求头
2. **权限注解控制** — 使用 `v-hasPermi`、`v-hasRole` 指令控制按钮/元素权限
3. **路由守卫** — `permission.ts` 路由守卫实现登录检查、权限检查、动态路由加载
4. **动态路由** — 基于后端返回的菜单/权限数据动态生成前端路由表
5. **401 处理** — Token 过期自动跳转登录页，保留当前页面路径以便登录后跳回

### 4.2 数据安全

1. **输入验证** — 表单验证、参数验证，前端验证为第一道防线
2. **XSS 防护** — Vue 模板自动转义，避免 v-html 直接渲染用户输入
3. **密码加密** — 登录密码使用 RSA 公钥加密后传输
4. **接口传输加密** — 动态 AES 密钥 + RSA 公钥加密请求体（通过 `VITE_APP_ENCRYPT` 环境变量控制开关）
5. **敏感数据脱敏** — 手机号、身份证等脱敏展示

### 4.3 接口安全

1. **Token 认证** — Axios request 拦截器自动携带 Token
2. **请求加密** — 敏感数据通过 crypto-js（AES）和 jsencrypt（RSA）加密传输
3. **错误处理** — 统一 Axios response 拦截器处理错误，不暴露敏感信息
4. **响应解密** — RSA 私钥解密 + AES 解密响应体

---

## 五、质量原则

### 5.1 代码质量

1. **oxlint 检查** — 提交前必须通过 oxlint 检查（correctness 和 suspicious 为 error 级别）
2. **统一格式化** — 使用 oxfmt 统一代码格式
3. **类型检查** — 使用 `vue-tsc` 进行 Vue SFC 类型检查
4. **实际 lint 配置**：
   - 启用插件：eslint、typescript、unicorn、oxc、import、vue
   - correctness 和 suspicious 规则为 error 级别
   - `explicit-any` 规则关闭（历史兼容），但新代码避免使用 any

### 5.2 测试原则

1. **核心功能测试** — 核心业务逻辑使用 Vitest 编写测试
2. **回归测试** — 修改后必须通过已有测试
3. **手动测试** — 功能完成必须手动测试验证

### 5.3 文档原则

1. **API 类型文档** — 所有接口必须有类型定义和 JSDoc 注释
2. **组件文档** — 公共组件必须有使用说明
3. **变更文档** — 重大变更必须更新 `specs/` 目录下对应文档

---

## 六、组件设计原则

### 6.1 单一职责

- 一个组件只做一件事
- 组件功能单一，易于理解和维护
- 复杂功能拆分为多个子组件

### 6.2 可复用性

- 组件设计考虑可复用性
- 通过 Props 和 Emits 实现组件配置
- 使用 Composables 复用逻辑

### 6.3 可测试性

- 组件易于测试
- 避免强耦合
- 逻辑与视图分离

### 6.4 性能优化

- 避免不必要的渲染
- 使用 `v-memo` 缓存静态内容
- 大数据列表使用虚拟滚动（vxe-table）
- 图片懒加载
- 使用 `shallowRef` 处理大对象

---

## 七、状态管理原则

### 7.1 Store 设计

1. **模块化** — 按功能模块划分 Store，每个模块独立文件
2. **单一数据源** — 每个数据只有一个存储位置
3. **只读性** — 通过 Actions 修改状态，不直接修改 state
4. **持久化** — 重要数据（Token、用户信息、设置）持久化存储

### 7.2 Store 模块清单

| Store 模块 | 文件 | 职责 |
|-----------|------|------|
| app | `store/modules/app.ts` | 应用全局状态（侧边栏折叠、设备类型） |
| dict | `store/modules/dict.ts` | 字典数据缓存 |
| notice | `store/modules/notice.ts` | SSE/WebSocket 消息推送通知 |
| permission | `store/modules/permission.ts` | 动态路由与菜单权限 |
| settings | `store/modules/settings.ts` | 系统设置（主题、布局、语言） |
| tagsView | `store/modules/tagsView.ts` | 多标签页导航管理 |
| user | `store/modules/user.ts` | 用户信息、Token、角色权限 |

### 7.3 使用规范

```typescript
// ✅ 推荐：使用 storeToRefs 解构响应式状态
const userStore = useUserStore()
const { userInfo, token } = storeToRefs(userStore)

// ❌ 不推荐：直接解构，会丢失响应性
const { userInfo, token } = useUserStore()

// ✅ store 定义使用 Setup Store 语法
export const useXxxStore = defineStore('xxx', () => {
  // composition API 风格
})
```

---

## 八、API 调用原则

### 8.1 目录结构

```
src/api/
├── ai/                # AI 模块
│   ├── agent/         # SnailAI Agent 接口
│   │   └── index.ts
│   └── index.ts       # AI 模块统一导出
├── demo/              # 示例模块
├── login.ts           # 登录接口（独立文件）
├── menu.ts            # 菜单接口（独立文件）
├── monitor/           # 系统监控模块
├── system/            # 系统管理模块
│   ├── user/          # 用户管理
│   ├── role/          # 角色管理
│   ├── dept/          # 部门管理
│   ├── menu/          # 菜单管理
│   ├── dict/          # 字典管理
│   ├── config/        # 参数配置
│   ├── notice/        # 通知公告
│   ├── post/          # 岗位管理
│   ├── oss/           # 文件管理
│   ├── ossConfig/     # 文件配置管理
│   ├── client/        # 客户端管理
│   ├── social/        # 社交登录
│   └── message/       # 消息推送
├── tool/              # 系统工具模块
├── types.ts           # 全局公共类型定义
└── workflow/          # 工作流模块
```

### 8.2 调用规范

1. **统一导入** — 从各模块 index.ts 导入 API 函数
2. **类型定义** — 每个子模块内定义接口类型，公共类型放入 `api/types.ts`
3. **错误处理** — 使用 `await-to-js` 进行 async/await 错误捕获，统一在组件层处理
4. **请求封装** — 使用 `@/utils/request` 统一 Axios 实例封装

### 8.3 命名规范

```typescript
// ✅ 推荐：语义化命名，动词前缀表明操作类型
export function listUser(query: UserQuery) {}      // 列表查询
export function getUser(id: number) {}             // 单条详情
export function addUser(data: User) {}             // 新增
export function updateUser(data: User) {}          // 修改
export function removeUser(ids: number[]) {}       // 删除（不区分物理/逻辑）
export function exportUser(query: UserQuery) {}    // 导出

// 动词前缀对照
// list  — 分页列表 / 全量列表
// get   — 单条查询
// add   — 新增
// update — 修改
// remove — 删除
// export — 导出
```

---

## 九、AI 模块规范

### 9.1 模块定位

AI 模块为 v6 新增功能，提供 SnailAI 智能聊天能力。前端以 iframe 方式嵌入 SnailAI 服务页面，通过 Token 认证传递用户身份。

### 9.2 架构约束

1. **iframe 嵌入模式** — AI 聊天页面使用 iframe 嵌入 SnailAI 服务，通过 URL 参数传递 openId 和 trustedCredential（Token）
2. **用户身份注册** — 访问 AI 页面时调用 `registerCurrentSnailUser()` 注册/获取 SnailAI 用户身份
3. **错误容错** — Token 缺失、用户注册失败、iframe 加载失败均需展示明确的错误提示和重试入口
4. **权限控制** — AI 页面路由受权限路由守卫保护，需登录才能访问

### 9.3 代码组织

```
src/api/ai/
├── agent/
│   └── index.ts        # SnailAI Agent API（registerCurrentSnailUser 等）

src/views/ai/
├── chat/
│   └── index.vue       # AI 聊天主页面（iframe 嵌入 SnailAI）
```

---

## 十、消息推送规范

### 10.1 模块定位

消息推送模块为 v6 新增功能，统一管理 SSE（Server-Sent Events）和 WebSocket 实时消息推送。通过 `notice` Store 集中管理消息状态，支持消息盒子展示。

### 10.2 架构设计

1. **统一消息模型** — 所有消息使用统一的 `NoticeItem` 接口，包含 `messageId`、`type`、`source`、`timestamp`、`message`、`read` 等字段
2. **消息去重** — 通过 `messageId` 或 `type:source:timestamp:message` 组合键去重，避免重复推送
3. **状态管理** — `useNoticeStore` 集中管理：未读计数（computed）、添加消息（addNotice，自动排序和去重）、批量标记已读（markReadBatch）、全部已读（readAll）、清空（clearNotice）
4. **时间排序** — 消息按 `timestamp` 倒序排列，新消息在前
5. **连接方式** — SSE 用于服务端单向推送通知公告，WebSocket 用于双向实时通信

### 10.3 NoticeItem 数据结构

```typescript
interface NoticeItem {
  messageId?: string | number   // 消息唯一 ID
  title?: string                // 消息标题
  category?: string             // 消息分类
  type?: string                 // 消息类型
  source?: string               // 消息来源
  read: boolean                 // 已读状态
  message: string               // 消息正文
  content?: string              // 消息详情
  data?: Record<string, any> | null  // 附加数据
  path?: string                 // 点击跳转路径
  timestamp?: number            // 时间戳
  time: string                  // 展示时间
}
```

---

## 十一、违反处理

### 11.1 代码审查

1. **PR 必审** — 所有代码提交必须经过 Code Review
2. **规范检查** — 使用检查清单确保符合规范：
   - oxlint 检查通过（correctness / suspicious 无 error）
   - oxfmt 格式化一致
   - vue-tsc 类型检查通过
   - 功能手动测试验证
3. **问题记录** — 审查发现的问题必须记录并修复

### 11.2 违规处理

1. **轻微违规** — 指出问题，要求修改（如：命名不规范、注释缺失、类型定义不完善）
2. **严重违规** — 打回重做，记录在案（如：违反安全原则、绕过权限控制、引入安全漏洞）
3. **重复违规** — 团队通报，培训学习

---

**遵守本宪法是每个开发者的责任。让我们共同维护高质量的代码！**
