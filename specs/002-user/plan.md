# 002-用户管理 - 技术方案 (plan.md)

**模块编号：** 002
**模块名称：** 用户管理 (User Management)
**版本：** 6.0.0 (plus-ui)
**最后更新：** 2026-08-10
**对应规格：** [spec.md](./spec.md)

---

## 一、技术上下文

### 1.1 运行时环境

| 项目 | 说明 |
|------|------|
| 运行平台 | 浏览器端 SPA（Vue 3 单页应用） |
| 构建工具 | Vite 8.1.5 + Rolldown |
| 开发环境 | Node.js >= 20.19.0, pnpm >= 10.0.0 |
| 后端 API | RuoYi-Vue-Plus v6.0.0, 基础路径由 `VITE_APP_BASE_API` 环境变量指定 |

### 1.2 关键依赖

| 依赖 | 版本 | 在本模块中的作用 |
|------|------|----------------|
| Vue 3 | 3.5.40 | Composition API + `<script setup>` 语法 |
| TypeScript | ^6.0.3 | 类型定义与编译期检查 |
| Element Plus | 2.14.3 | el-table, el-form, el-dialog, el-drawer, el-switch, el-tree-select, el-upload, el-descriptions, el-tabs, el-dropdown 等 |
| Pinia | 4.0.2 | `useUserStore` 获取当前登录用户信息 |
| Vue Router | 5.2.0 | `/system/user` 主路由、`/system/user-auth/role/:userId` 角色分配子路由 |
| Axios | 1.18.1 | HTTP 请求（通过 `@/utils/request` 封装） |
| await-to-js | 3.0.0 | `async/await` 错误捕获 `to()` |
| vue-cropper | 1.1.4 | 头像裁剪（`profile/userAvatar.vue`） |
| @vueuse/core | 14.3.0 | `useStorage` 等（间接使用） |

### 1.3 v6 相比 v5 关键变更

| 变更项 | v5 | v6 | 影响 |
|--------|-----|-----|------|
| 样式方案 | Tailwind CSS | UnoCSS (Wind3) | 原子类名变化，mixins 重构 |
| 代码检查 | ESLint | oxlint | 无业务影响 |
| 租户管理 | 支持 | 移除 | 用户管理不再显示租户相关字段（`tenantId` 仍保留在 UserVO 类型中但无 UI 使用） |
| 表格增强 | vxe-table | vxe-table | 用户列表页使用原生 el-table，无变化 |
| 初始化密码 | 静态默认值 | `getConfigKey('sys.user.initPassword')` 动态获取 | 新增用户时密码字段初始值来源于后端配置 |

---

## 二、宪法合规检查

| 宪法原则 | 状态 | 说明 |
|---------|------|------|
| 简单优于复杂 | ✅ | 用户 CRUD 通过单一弹窗和标准表单实现，未过度抽象 |
| 约定优于配置 | ✅ | 遵循项目目录结构、命名规范、API 函数命名前缀（`list`/`get`/`add`/`update`/`del`） |
| TypeScript 优先 | ✅ | 所有 API 函数、组件 props、响应式数据均有明确类型定义 |
| Composition API 优先 | ✅ | 全部组件使用 `<script setup name="Xxx">` 语法，9 个 composable hooks 复用逻辑 |
| 安全优于便利 | ✅ | 密码传输加密、二次确认对话框、超级管理员前端保护 |
| 权限驱动 | ✅ | `v-hasPermi` 指令控制所有操作按钮，权限标识与后端一致 |
| 组件化设计 | ✅ | TreePanel 独立组件，profile 拆分为 5 个子组件，UserViewDrawer 独立抽屉组件 |

---

## 三、数据模型

### 3.1 核心 TypeScript 类型

详见 `src/api/system/user/types.ts`（101 行）。以下为关键类型摘要：

```typescript
// 用户查询参数 — 实现 FR-002-001 ~ FR-002-006
interface UserQuery extends PageQuery {
  userName?: string;
  nickName?: string;
  phoneNumber?: string;
  status?: string;
  deptId?: string | number;
  roleId?: string | number;
}

// 用户列表/详情返回 — 实现 FR-002-001, FR-002-031~033
interface UserVO extends BaseEntity {
  userId: string | number;
  deptId: number;
  userName: string;
  nickName: string;
  email: string;
  phoneNumber: string;
  gender: string;
  avatar?: string | number;
  status: string;
  loginIp: string;
  loginDate: string;
  roles: RoleVO[];
  admin: boolean;
}

// 用户表单 — 实现 FR-002-007~015
interface UserForm {
  userId?: string;
  deptId?: number;
  userName: string;
  nickName?: string;
  password: string;
  phoneNumber?: string;
  email?: string;
  gender?: string;
  status: string;
  postIds: string[];
  roleIds: string[];
}

// 个人资料表单 — 实现 FR-002-040, FR-002-041
interface UserProfileForm {
  nickName?: string;
  phoneNumber?: string;
  email?: string;
  gender?: string;
  avatar?: string | number;
}
```

### 3.2 跨模块类型引用

| 类型 | 来源模块 | 使用场景 |
|------|---------|---------|
| `RoleVO` | `api/system/role/types.ts` | 角色选择列表、角色分配页面 |
| `PostVO` | `api/system/post/types.ts` | 岗位选择列表 |
| `DeptTreeVO` / `DeptVO` | `api/system/dept/types.ts` | 部门树组件、部门联动 |

### 3.3 前端扩展字段（仅前端使用）

| 字段 | 类型 | 所在类型 | 说明 |
|------|------|---------|------|
| `flag` | boolean | RoleVO（扩展） | 角色分配页面用于标记行选中状态，通过 `toggleRowSelection` 管理 |
| `admin` | boolean | UserVO | 判断是否为超级管理员，前端用于隐藏保护操作按钮 |

---

## 四、接口契约

### 4.1 API 函数清单

全部定义在 `src/api/system/user/index.ts`（229 行）。

| 函数 | 方法 | 端点 | 实现需求 | 加密标记 |
|------|------|------|---------|---------|
| `listUser(query)` | GET | `/system/user/list` | FR-002-001~006 | - |
| `getUser(userId?)` | GET | `/system/user/{userId}` | FR-002-010, FR-002-031~033 | - |
| `getUserProfile()` | GET | `/system/user/profile` | FR-002-039, FR-002-045 | - |
| `addUser(data)` | POST | `/system/user` | FR-002-007~011 | - |
| `updateUser(data)` | PUT | `/system/user` | FR-002-012~015 | - |
| `delUser(userId)` | DELETE | `/system/user/{userId}` | FR-002-016~019 | - |
| `resetUserPwd(userId, pwd)` | PUT | `/system/user/resetPwd` | FR-002-022~024 | `isEncrypt: true, repeatSubmit: false` |
| `changeUserStatus(userId, status)` | PUT | `/system/user/changeStatus` | FR-002-020~021 | - |
| `unlockUser(userId)` | GET | `/system/user/unlock/{userId}` | FR-002-025~026 | - |
| `updateUserProfile(data)` | PUT | `/system/user/profile` | FR-002-040~041 | - |
| `updateUserPwd(oldPwd, newPwd)` | PUT | `/system/user/profile/updatePwd` | FR-002-042 | `isEncrypt: true, repeatSubmit: false` |
| `getAuthRole(userId)` | GET | `/system/user/authRole/{userId}` | FR-002-027~030 | - |
| `updateAuthRole(data)` | PUT | `/system/user/authRole` | FR-002-027~030 | - |
| `deptTreeSelect()` | GET | `/system/user/deptTree` | FR-002-001 | - |
| `listUserByDeptId(deptId)` | GET | `/system/user/list/dept/{deptId}` | 预留 | - |
| `optionSelect(userIds)` | GET | `/system/user/optionselect` | 预留（用户选择器） | - |

### 4.2 导入导出（通过 request.download 和 el-upload）

| 操作 | URL | 实现需求 |
|------|-----|---------|
| 下载模板 | `GET /system/user/importTemplate` → `requestDownload()` | FR-002-034 |
| 导入数据 | `POST /system/user/importData?updateSupport={0\|1}` → `el-upload` submit | FR-002-035~036 |
| 导出数据 | `GET /system/user/export` → `requestDownload()` | FR-002-037~038 |

### 4.3 消费的外部 API

| 函数 | 来源模块 | 用途 |
|------|---------|------|
| `optionselect(deptId)` | `api/system/post` | FR-002-009: 部门切换时加载岗位列表 |
| `uploadOss(formData)` | `api/system/oss` | FR-002-041: 头像上传到 OSS |
| `getAuthList()` | `api/system/social/auth` | FR-002-045: 第三方绑定列表 |
| `authUnlock(id)` | `api/system/social/auth` | FR-002-043: 解绑第三方 |
| `authRouterUrl(source)` | `api/system/social/auth` | FR-002-043: 获取第三方授权 URL |
| `getOnline()` | `api/monitor/online` | FR-002-045: 在线设备列表 |
| `delOnline(tokenId)` | `api/monitor/online` | FR-002-044: 删除在线设备 |
| `getConfigKey(key)` | `api/system/config` | FR-002-005: 获取系统初始密码 |

---

## 五、实现策略

### 5.1 组件树

```
views/system/user/
├── index.vue                    # 用户列表主页面（~874 行）
│   ├── TreePanel                # 左侧部门树（components/TreePanel）
│   ├── el-card (search)        # 搜索筛选区域
│   ├── el-card (table)         # 用户表格 + 工具栏
│   │   ├── RightToolbar        # 列显隐控制
│   │   ├── Pagination          # 分页组件
│   │   └── el-dropdown         # "更多"菜单（下载模板/导入/导出）
│   ├── el-dialog (form)        # 新增/编辑用户弹窗
│   ├── el-dialog (import)      # 导入数据弹窗（el-upload）
│   └── UserViewDrawer ──────── view.vue  # 用户详情抽屉

├── authRole.vue                 # 角色分配独立页面（~169 行）
│   └── 路由: /system/user-auth/role/:userId

├── view.vue                     # 用户详情抽屉组件（~100 行）
│   └── 通过 defineExpose({ openDrawer }) 暴露方法

└── profile/                     # 个人中心
    ├── index.vue                # 宿主页面，管理 Tab 切换和全局状态
    ├── userInfo.vue             # 基本资料编辑表单
    ├── resetPwd.vue             # 修改密码表单
    ├── userAvatar.vue           # 头像裁剪上传（vue-cropper）
    ├── thirdParty.vue           # 第三方应用绑定/解绑
    └── onlineDevice.vue         # 在线设备管理
```

### 5.2 Composable Hooks 使用矩阵

| Hook | 来源 | 使用组件 | 解决的问题 |
|------|------|---------|-----------|
| `useLoading` | `hooks/async/useLoading` | index.vue, authRole.vue, view.vue | 统一管理异步操作 loading 状态，防止重复提交（NFR-002-004） |
| `useDialogState` | `hooks/dialog/useDialogState` | index.vue | 统一管理弹窗 visible/title 状态，提供 open/close/setTitle 方法 |
| `useDateRangeQuery` | `hooks/form/useDateRangeQuery` | index.vue | 将日期范围选择器的值映射到查询参数 beginTime/endTime |
| `useSearchReset` | `hooks/form/useSearchReset` | index.vue | 重置搜索表单 + 查询参数 + 额外状态（部门选中、日期范围）后自动触发查询 |
| `useSearchToggle` | `hooks/form/useSearchToggle` | index.vue | 搜索区域的折叠/展开状态管理 |
| `useTableSelection` | `hooks/table/useTableSelection` | index.vue | 表格多选状态管理，提供 ids/single/multiple 响应式计算属性 |
| `useTreeCollapsed` | `hooks/tree/useTreeCollapsed` | index.vue | 左侧部门树面板折叠/展开状态管理 |
| `useDict` | `utils/dict` | index.vue, view.vue, userInfo.vue, onlineDevice.vue | 字典数据获取（`sys_normal_disable`, `sys_user_gender`, `sys_device_type`） |

### 5.3 关键算法

**5.3.1 部门树过滤（FR-002-001, FR-002-009）**

```typescript
// index.vue: 616-627 行
// 递归过滤 disabled 部门，生成独立的新树副本
const filterDisabledDept = (deptList: DeptTreeVO[]): DeptTreeVO[] => {
  return deptList.reduce<DeptTreeVO[]>((result, dept) => {
    if (dept.disabled) return result;
    result.push({
      ...dept,
      children: dept.children?.length ? filterDisabledDept(dept.children) : []
    });
    return result;
  }, []);
};
```
- 左侧 TreePanel 使用完整部门树 `deptOptions`（含 disabled 节点，方便查看部门结构）
- 新增/编辑表单的 el-tree-select 使用过滤后的 `enabledDeptOptions`（仅可选启用部门）

**5.3.2 编辑用户时角色合并（FR-002-012~015）**

```typescript
// index.vue: 798-800 行
// 合并"用户已有角色"和"所有可选角色"，以 roleId 去重
roleOptions.value = Array.from(
  new Map([...data.roles, ...data.user.roles].map(role => [role.roleId, role])).values()
);
```
- `data.roles` 是所有可选角色列表
- `data.user.roles` 是用户当前已分配的角色
- 合并确保即使某个角色已经从可选列表中移除，已分配的角色仍能正确显示

**5.3.3 导入结果消息清理（FR-002-036, NFR-002-005）**

```typescript
// index.vue: 744-749 行
const formatImportResultMessage = (message: unknown) => {
  return String(message ?? '')
    .replace(/<br\s*\/?>/gi, '\n')  // 换行标签 → 换行符
    .replace(/&nbsp;/gi, ' ')        // 空格实体 → 空格
    .replace(/<[^>]+>/g, '');        // 其余 HTML 标签 → 移除
};
```

**5.3.4 头像上传流程（FR-002-041）**

```
用户点击头像 → 打开裁剪弹窗 → 选择本地图片(FileReader → base64)
  → vue-cropper 裁剪调整（缩放/旋转）
  → getCropBlob 获取裁剪后的 Blob
  → new FormData 包装并上传到 OSS (uploadOss)
  → 获取 ossId → updateUserProfile({ avatar: ossId })
  → 获取 url → userStore.setAvatar(url) → 关闭弹窗
```

**5.3.5 角色分配行选中管理（FR-002-027~030）**

```typescript
// authRole.vue: 92-97 行
// 通过行数据上的 flag 字段和 toggleRowSelection 管理选中状态
const clickRow = (row: RoleVO) => {
  if (checkSelectable(row)) {
    row.flag = !row.flag;
    tableRef.value?.toggleRowSelection(row, row.flag);
  }
};
// 禁用态角色（status != '0'）不可选中
const checkSelectable = (row: RoleVO): boolean => row.status === '0';
```

### 5.4 错误处理策略

| 场景 | 策略 | 实现 |
|------|------|------|
| 状态切换取消/失败 | switch 状态回滚 | `index.vue` 683 行: `row.status = row.status === '0' ? '1' : '0'` |
| 删除/解锁/解绑取消 | `modal.confirm` 返回 err 或 `ElMessageBox.confirm` catch 忽略 | `to()` 包装 + `.catch(() => {})` |
| API 请求失败 | 统一 Axios 响应拦截器处理，显示错误提示 | `@/utils/request` 全局错误处理 |
| 用户详情加载失败 | `console.error` 记录 + finally 关闭 loading | `view.vue` 88 行 |

### 5.5 权限控制实现

所有操作按钮通过 `v-hasPermi` 指令或 `checkPermi()` 函数控制可见性：

| 权限标识 | 控制范围 |
|---------|---------|
| `system:user:add` | 新增按钮 |
| `system:user:edit` | 修改按钮、解锁按钮、状态切换、角色分配按钮 |
| `system:user:remove` | 删除按钮 |
| `system:user:resetPwd` | 重置密码按钮 |
| `system:user:import` | 导入数据菜单项 |
| `system:user:export` | 导出数据菜单项 |

注意：由于 el-dropdown-item 是延迟渲染的，`v-has-permi` 自定义指令无法正常工作，导入/导出的权限控制改用 `v-if="checkPermi([...])"` 方式。

---

## 六、文件清单

### 6.1 模块内文件（绝对路径）

| 文件 | 用途 | 行数 | 实现需求 |
|------|------|------|---------|
| `src/views/system/user/index.vue` | 用户列表主页面：部门树、搜索、表格、CRUD 弹窗、导入弹窗、权限控制 | 874 | FR-002-001 ~ FR-002-038 |
| `src/views/system/user/authRole.vue` | 角色分配独立页面 | 169 | FR-002-027 ~ FR-002-030 |
| `src/views/system/user/view.vue` | 用户详情抽屉组件 | 100 | FR-002-031 ~ FR-002-033 |
| `src/views/system/user/profile/index.vue` | 个人中心宿主页面 | 252 | FR-002-039, FR-002-045 |
| `src/views/system/user/profile/userInfo.vue` | 基本资料编辑 | 107 | FR-002-040 |
| `src/views/system/user/profile/resetPwd.vue` | 修改密码 | 97 | FR-002-042 |
| `src/views/system/user/profile/userAvatar.vue` | 头像裁剪上传 | 211 | FR-002-041 |
| `src/views/system/user/profile/thirdParty.vue` | 第三方应用管理 | 196 | FR-002-043 |
| `src/views/system/user/profile/onlineDevice.vue` | 在线设备管理 | 66 | FR-002-044 |
| `src/api/system/user/index.ts` | 用户管理 API 封装（17 个函数） | 229 | 所有 FR 的 API 调用层 |
| `src/api/system/user/types.ts` | 用户管理 TypeScript 类型定义 | 101 | 所有类型契约 |

### 6.2 跨模块使用的共享组件/工具

| 文件 | 用途 |
|------|------|
| `src/components/TreePanel/index.vue` | 左侧部门树面板（标题、搜索、折叠功能） |
| `src/components/RightToolbar/index.vue` | 表格列显隐控制 |
| `src/components/Pagination/index.vue` | 分页组件 |
| `src/components/DictTag/index.vue` | 字典标签（onlineDevice 中使用 `sys_device_type`） |
| `src/hooks/async/useLoading.ts` | 异步 loading 状态管理 |
| `src/hooks/dialog/useDialogState.ts` | 弹窗状态管理 |
| `src/hooks/form/useDateRangeQuery.ts` | 日期范围查询映射 |
| `src/hooks/form/useSearchReset.ts` | 搜索重置逻辑 |
| `src/hooks/form/useSearchToggle.ts` | 搜索折叠切换 |
| `src/hooks/table/useTableSelection.ts` | 表格多选管理 |
| `src/hooks/tree/useTreeCollapsed.ts` | 树面板折叠管理 |
| `src/utils/dict.ts` | `useDict()` 字典数据获取 |
| `src/utils/permission.ts` | `checkPermi()` / `v-hasPermi` 权限控制 |
| `src/utils/ruoyi.ts` | `parseTime()`, `selectDictLabel()`, `parseStrEmpty()` |
| `src/plugins/modal.ts` | `modal.confirm()` 二次确认 + `modal.msgSuccess()` 操作提示 |
| `src/plugins/tab.ts` | `tab.closePage()` / `tab.closeOpenPage()` / `tab.refreshPage()` 多标签页管理 |
| `src/store/modules/user.ts` | `useUserStore()` 获取当前用户信息 |

### 6.3 路由配置

| 路由路径 | 组件 | 说明 |
|---------|------|------|
| `/system/user` | `views/system/user/index.vue` | 用户列表页（layout 内） |
| `/system/user-auth/role/:userId` | `views/system/user/authRole.vue` | 角色分配页（layout 内） |
| `/system/user/profile` | `views/system/user/profile/index.vue` | 个人中心（独立入口，非管理员专属） |

---

## 七、样式策略

- 主页面 `index.vue` 使用 `@use '@/assets/styles/components/page-shell'` mixin 中的 `tree-table-crud-page`，统一树-表格-弹窗布局
- profile 子页面使用统一的 `.profile-form` 类（max-width: 520px）和圆角按钮（border-radius: 10px/12px）
- 第三方平台卡片使用 CSS Grid 自适应布局：`grid-template-columns: repeat(auto-fill, minmax(96px, 108px))`
- 头像区域 hover 伪元素实现 "+" 覆盖效果
- 深色模式通过 `html.dark` 选择器覆盖第三方平台卡片背景色
