# 宪法原则文档 (constitution.md)

**版本：** 5.5.3  
**最后更新：** 2026-03-16  
**项目：** plus-ui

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
   - 所有代码使用 TypeScript 编写
   - 避免使用 `any` 类型
   - 完善的类型定义
   - 类型安全优于类型断言

3. **Composition API 优先**
   - 使用 `<script setup>` 语法
   - 优先使用组合式 API
   - 逻辑复用通过 Composables 实现
   - Options API 仅用于遗留代码

4. **可扩展性优先**
   - 预留扩展点，支持自定义扩展
   - 接口化设计，支持实现替换
   - 配置化设计，支持行为定制

### 1.3 开发流程原则

1. **需求先行** - 开发前明确需求和验收标准
2. **设计先行** - 复杂功能先设计后编码
3. **测试伴随** - 功能完成，测试完成
4. **文档同步** - 代码变更，文档同步

### 1.4 代码提交原则

1. **小步提交** - 每次提交解决一个问题
2. **规范提交** - 遵循 Conventional Commits 规范
3. **完整提交** - 提交包含所有相关文件
4. **及时提交** - 完成功能及时提交

---

## 二、代码规范原则

### 2.1 命名规范

| 类型 | 规范 | 示例 |
|------|------|------|
| 组件名 | 大驼峰 PascalCase，多词用短横线 | `UserList.vue`, `user-list.vue` |
| 组件文件名 | 小写 + 短横线 kebab-case | `user-list.vue`, `dict-tag.vue` |
| 变量/函数 | 小驼峰 camelCase | `userName`, `getUserList` |
| 常量 | 全大写下划线 UPPER_SNAKE_CASE | `MAX_COUNT`, `API_BASE_URL` |
| 类型/接口 | 大驼峰 PascalCase | `User`, `UserQuery`, `IUserService` |
| 枚举 | 大驼峰 PascalCase | `UserStatus`, `GenderType` |
| CSS 类名 | 小写 + 短横线 kebab-case | `user-list`, `btn-primary` |
| Store 模块 | 小写 camelCase | `user`, `permission`, `settings` |

### 2.2 组件开发规范

1. **组件命名**
   - 组件名必须多词（除根组件 App.vue）
   - 组件名反映功能，而非内容
   - 基础组件加前缀（如 `BaseButton`, `AppIcon`）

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
   // 1. Props
   const props = defineProps<{...}>()
   
   // 2. Emits
   const emit = defineEmits<{...}>()
   
   // 3. 导入
   import {} from '...'
   
   // 4. Store
   const store = useXxxStore()
   
   // 5. 组合式函数
   const { xxx } = useXxx()
   
   // 6. 响应式数据
   const xxx = ref()
   
   // 7. 计算属性
   const xxx = computed(() => {})
   
   // 8. 方法
   function xxx() {}
   
   // 9. 生命周期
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

### 2.4 注释规范

1. **文件注释** - 每个文件开头注释说明用途
   ```typescript
   /**
    * 用户管理 API
    * @module api/system/user
    */
   ```

2. **函数注释** - 公共函数必须有注释
   ```typescript
   /**
    * 获取用户列表
    * @param query - 查询参数
    * @returns 用户列表
    */
   export function listUser(query: UserQuery) {
     // ...
   }
   ```

3. **复杂逻辑** - 复杂业务逻辑必须有注释说明
   ```typescript
   // 计算分页偏移量
   const offset = (pageNum - 1) * pageSize
   ```

4. **TODO 标记** - 未完成的功能使用 TODO 标记
   ```typescript
   // TODO: 待优化性能
   // FIXME: 修复边界情况
   ```

---

## 三、技术选型原则

### 3.1 技术选型标准

1. **成熟稳定** - 选择经过生产验证的技术
2. **社区活跃** - 选择社区活跃、文档完善的技术
3. **性能优先** - 在满足功能前提下选择性能更好的技术
4. **易于维护** - 选择易于理解、易于维护的技术
5. **TypeScript 支持** - 优先选择 TypeScript 支持良好的库

### 3.2 核心技术栈

| 类别 | 技术 | 选择理由 |
|------|------|----------|
| 框架 | Vue 3 | Composition API、性能优秀、生态完善 |
| 语言 | TypeScript | 类型安全、代码智能提示、重构友好 |
| UI 库 | Element Plus | 企业级组件、Vue 3 原生、主题定制 |
| 状态管理 | Pinia | 轻量简洁、TypeScript 支持、模块化 |
| 路由 | Vue Router 4 | Vue 3 官方路由、动态路由支持 |
| HTTP | Axios | 功能完善、拦截器、浏览器兼容性好 |
| 构建 | Vite | 快速启动、热重载、构建优化 |
| CSS | UnoCSS | 原子化 CSS、按需生成、高性能 |

---

## 四、安全原则

### 4.1 认证授权

1. **JWT Token 认证** - Token 存储于 Pinia 和 Cookie
2. **权限注解控制** - 使用 `v-hasPermi` 指令控制按钮权限
3. **路由守卫** - 登录检查、权限检查
4. **动态路由** - 基于用户权限动态加载路由

### 4.2 数据安全

1. **输入验证** - 表单验证、参数验证
2. **XSS 防护** - Vue 自动转义、DOMPurify
3. **密码加密** - RSA 加密传输
4. **敏感数据脱敏** - 手机号、身份证等脱敏展示

### 4.3 接口安全

1. **Token 认证** - 请求自动携带 Token
2. **请求加密** - 敏感数据加密传输
3. **防重放攻击** - 请求时间戳验证
4. **错误处理** - 统一错误处理，不暴露敏感信息

---

## 五、质量原则

### 5.1 代码质量

1. **ESLint 检查** - 提交前必须通过 ESLint 检查
2. **统一格式化** - 使用 Prettier 统一代码格式
3. **无警告提交** - 提交前消除所有编译警告
4. **类型安全** - 避免使用 `any`，完善类型定义

### 5.2 测试原则

1. **核心功能测试** - 核心业务逻辑必须有测试
2. **回归测试** - 修改后必须通过回归测试
3. **手动测试** - 功能完成必须手动测试验证

### 5.3 文档原则

1. **API 文档** - 所有接口必须有类型定义和注释
2. **组件文档** - 公共组件必须有使用说明
3. **变更文档** - 重大变更必须更新文档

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
- 依赖注入

### 6.4 性能优化

- 避免不必要的渲染
- 使用 `v-memo` 缓存
- 大数据列表使用虚拟滚动
- 图片懒加载

---

## 七、状态管理原则

### 7.1 Store 设计

1. **模块化** - 按功能模块划分 Store
2. **单一数据源** - 每个数据只有一个存储位置
3. **只读性** - 通过 Actions 修改状态
4. **持久化** - 重要数据持久化存储

### 7.2 使用规范

```typescript
// ✅ 推荐：在组件中使用
const userStore = useUserStore()
const { userInfo, token } = storeToRefs(userStore)

// ❌ 不推荐：直接解构
const { userInfo, token } = useUserStore()
```

---

## 八、API 调用原则

### 8.1 目录结构

```
src/api/
├── module/           # 模块目录
│   ├── index.ts      # API 函数
│   └── types.ts      # 类型定义
```

### 8.2 调用规范

1. **统一导入** - 从 index.ts 统一导入 API 函数
2. **类型定义** - 每个模块必须有 types.ts 定义类型
3. **错误处理** - 统一错误处理，不暴露底层细节
4. **请求封装** - 使用 request 工具统一封装

### 8.3 命名规范

```typescript
// ✅ 推荐：语义化命名
export function listUser(query: UserQuery) {}      // 列表
export function getUser(id: number) {}             // 详情
export function createUser(data: User) {}          // 新增
export function updateUser(data: User) {}          // 修改
export function deleteUser(ids: number[]) {}       // 删除
```

---

## 九、违反处理

### 9.1 代码审查

1. **PR 必审** - 所有代码提交必须经过 Code Review
2. **规范检查** - 使用检查清单确保符合规范
3. **问题记录** - 审查发现的问题必须记录并修复

### 9.2 违规处理

1. **轻微违规** - 指出问题，要求修改
2. **严重违规** - 打回重做，记录在案
3. **重复违规** - 团队通报，培训学习

---

**遵守本宪法是每个开发者的责任。让我们共同维护高质量的代码！**
