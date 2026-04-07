# plus-ui 项目目录结构

**项目名称：** plus-ui  
**技术栈：** Vue3 + TypeScript + Element Plus + Vite  
**版本：** 5.X (RuoYi-Vue-Plus 前端)  
**生成时间：** 2026-03-16

---

## 一、项目根目录结构

```
plus-ui/
├── public/                          # 静态资源目录
├── src/                             # 源代码目录
│   ├── api/                         # API 接口定义
│   ├── assets/                      # 静态资源（图片、样式等）
│   ├── components/                  # 公共组件
│   ├── directive/                   # 自定义指令
│   ├── enums/                       # 枚举定义
│   ├── hooks/                       # 组合式函数
│   ├── lang/                        # 国际化语言包
│   ├── layout/                      # 布局组件
│   ├── plugins/                     # 插件
│   ├── router/                      # 路由配置
│   ├── store/                       # 状态管理 (Pinia)
│   ├── types/                       # TypeScript 类型定义
│   ├── utils/                       # 工具函数
│   ├── views/                       # 页面组件
│   ├── animate.ts                   # 动画配置
│   ├── App.vue                      # 根组件
│   ├── main.ts                      # 入口文件
│   ├── permission.ts                # 路由权限守卫
│   └── settings.ts                  # 系统配置
├── package.json                     # 项目依赖配置
├── tsconfig.json                    # TypeScript 配置
├── vite.config.ts                   # Vite 构建配置
└── README.md                        # 项目说明文档
```

---

## 二、页面组件目录 (src/views/)

### 2.1 首页与认证页面

| 文件路径 | 组件名称 | 功能说明 |
|---------|---------|---------|
| `/views/index.vue` | Index | 系统首页（工作台） |
| `/views/login.vue` | Login | 用户登录页 |
| `/views/register.vue` | Register | 用户注册页 |
| `/views/redirect/index.vue` | Redirect | 重定向页面 |
| `/views/error/404.vue` | NotFound | 404 错误页 |
| `/views/error/401.vue` | NoPermission | 401 无权限页 |

### 2.2 系统管理模块 (system/)

| 文件路径 | 组件名称 | 功能说明 |
|---------|---------|---------|
| `/views/system/tenant/index.vue` | Tenant | 租户管理 |
| `/views/system/tenantPackage/index.vue` | TenantPackage | 租户套餐管理 |
| `/views/system/user/index.vue` | User | 用户管理 |
| `/views/system/user/profile/index.vue` | Profile | 个人中心 |
| `/views/system/user/profile/userInfo.vue` | UserInfo | 个人信息修改 |
| `/views/system/user/profile/resetPwd.vue` | ResetPwd | 重置密码 |
| `/views/system/user/profile/userAvatar.vue` | UserAvatar | 修改头像 |
| `/views/system/user/profile/thirdParty.vue` | ThirdParty | 第三方绑定 |
| `/views/system/user/profile/onlineDevice.vue` | OnlineDevice | 在线设备 |
| `/views/system/user/authRole.vue` | AuthRole | 分配角色 |
| `/views/system/role/index.vue` | Role | 角色管理 |
| `/views/system/role/authUser.vue` | AuthUser | 角色授权用户 |
| `/views/system/role/selectUser.vue` | SelectUser | 选择用户 |
| `/views/system/dept/index.vue` | Dept | 部门管理 |
| `/views/system/post/index.vue` | Post | 岗位管理 |
| `/views/system/menu/index.vue` | Menu | 菜单管理 |
| `/views/system/dict/index.vue` | Dict | 字典类型管理 |
| `/views/system/dict/data.vue` | DictData | 字典数据管理 |
| `/views/system/config/index.vue` | Config | 参数配置管理 |
| `/views/system/notice/index.vue` | Notice | 通知公告管理 |
| `/views/system/client/index.vue` | Client | 客户端管理 |
| `/views/system/oss/index.vue` | Oss | 文件管理 |
| `/views/system/oss/config.vue` | OssConfig | 文件配置管理 |

### 2.3 监控模块 (monitor/)

| 文件路径 | 组件名称 | 功能说明 |
|---------|---------|---------|
| `/views/monitor/online/index.vue` | Online | 在线用户监控 |
| `/views/monitor/logininfor/index.vue` | Logininfor | 登录日志 |
| `/views/monitor/operlog/index.vue` | Operlog | 操作日志 |
| `/views/monitor/operlog/oper-info-dialog.vue` | OperInfoDialog | 操作日志详情对话框 |
| `/views/monitor/cache/index.vue` | Cache | 缓存监控 |
| `/views/monitor/admin/index.vue` | Admin | 服务监控 |
| `/views/monitor/snailjob/index.vue` | Snailjob | 分布式任务调度 |

### 2.4 工具模块 (tool/)

| 文件路径 | 组件名称 | 功能说明 |
|---------|---------|---------|
| `/views/tool/gen/index.vue` | Gen | 代码生成 |
| `/views/tool/gen/basicInfoForm.vue` | BasicInfoForm | 代码生成 - 基本信息表单 |
| `/views/tool/gen/editTable.vue` | EditTable | 代码生成 - 编辑表结构 |
| `/views/tool/gen/genInfoForm.vue` | GenInfoForm | 代码生成 - 生成配置表单 |
| `/views/tool/gen/importTable.vue` | ImportTable | 代码生成 - 导入表 |

### 2.5 工作流模块 (workflow/)

| 文件路径 | 组件名称 | 功能说明 |
|---------|---------|---------|
| `/views/workflow/processDefinition/index.vue` | ProcessDefinition | 流程定义管理 |
| `/views/workflow/processDefinition/design.vue` | ProcessDesign | 流程设计器 |
| `/views/workflow/processInstance/index.vue` | ProcessInstance | 流程实例管理 |
| `/views/workflow/task/taskWaiting.vue` | TaskWaiting | 待办任务 |
| `/views/workflow/task/taskFinish.vue` | TaskFinish | 已办任务 |
| `/views/workflow/task/myDocument.vue` | MyDocument | 我的文档 |
| `/views/workflow/task/taskCopyList.vue` | TaskCopyList | 任务抄送 |
| `/views/workflow/task/allTaskWaiting.vue` | AllTaskWaiting | 全部待办 |
| `/views/workflow/leave/index.vue` | Leave | 请假申请 |
| `/views/workflow/leave/leaveEdit.vue` | LeaveEdit | 请假编辑 |
| `/views/workflow/category/index.vue` | Category | 流程分类 |
| `/views/workflow/spel/index.vue` | Spel | SpEL 表达式配置 |

### 2.6 演示模块 (demo/)

| 文件路径 | 组件名称 | 功能说明 |
|---------|---------|---------|
| `/views/demo/demo/index.vue` | Demo | 功能演示 |
| `/views/demo/tree/index.vue` | TreeDemo | 树形组件演示 |

---

## 三、路由配置 (src/router/)

### 3.1 路由文件结构

| 文件路径 | 说明 |
|---------|------|
| `/router/index.ts` | 主路由配置文件 |

### 3.2 公共路由 (constantRoutes)

| 路径 | 组件 | 名称 | 说明 |
|-----|------|------|------|
| `/redirect` | Layout | - | 重定向父路由 |
| `/redirect/:path(.*)` | Redirect | - | 重定向页面 |
| `/social-callback` | SocialCallback | - | 社交登录回调 |
| `/login` | Login | - | 登录页（隐藏） |
| `/register` | Register | - | 注册页（隐藏） |
| `/:pathMatch(.*)*` | NotFound | - | 404 页面（隐藏） |
| `/401` | NoPermission | - | 401 页面（隐藏） |
| `/` | Layout | - | 根路由，重定向到首页 |
| `/index` | Index | Index | 首页（工作台） |
| `/user` | Layout | - | 用户中心父路由（隐藏） |
| `/user/profile` | Profile | Profile | 个人中心 |

### 3.3 动态路由 (dynamicRoutes)

动态路由基于用户权限动态加载，通过后端菜单 API 获取。

---

## 四、API 接口目录 (src/api/)

### 4.1 认证相关

| 文件路径 | 说明 |
|---------|------|
| `/api/login.ts` | 登录认证接口 |
| `/api/menu.ts` | 菜单获取接口 |
| `/api/types.ts` | API 类型定义 |

### 4.2 系统管理 API (system/)

| 目录 | 模块 | 文件 |
|-----|------|------|
| `/api/system/tenant/` | 租户管理 | `index.ts`, `types.ts` |
| `/api/system/tenantPackage/` | 租户套餐 | `index.ts`, `types.ts` |
| `/api/system/user/` | 用户管理 | `index.ts`, `types.ts` |
| `/api/system/role/` | 角色管理 | `index.ts`, `types.ts` |
| `/api/system/dept/` | 部门管理 | `index.ts`, `types.ts` |
| `/api/system/post/` | 岗位管理 | `index.ts`, `types.ts` |
| `/api/system/menu/` | 菜单管理 | `index.ts`, `types.ts` |
| `/api/system/dict/type/` | 字典类型 | `index.ts`, `types.ts` |
| `/api/system/dict/data/` | 字典数据 | `index.ts`, `types.ts` |
| `/api/system/config/` | 参数配置 | `index.ts`, `types.ts` |
| `/api/system/notice/` | 通知公告 | `index.ts`, `types.ts` |
| `/api/system/client/` | 客户端管理 | `index.ts`, `types.ts` |
| `/api/system/oss/` | 文件管理 | `index.ts`, `types.ts` |
| `/api/system/ossConfig/` | 文件配置 | `index.ts`, `types.ts` |
| `/api/system/social/auth.ts` | 社交认证 | `auth.ts` |

### 4.3 监控 API (monitor/)

| 目录 | 模块 | 文件 |
|-----|------|------|
| `/api/monitor/online/` | 在线用户 | `index.ts`, `types.ts` |
| `/api/monitor/loginInfo/` | 登录日志 | `index.ts`, `types.ts` |
| `/api/monitor/operlog/` | 操作日志 | `index.ts`, `types.ts` |
| `/api/monitor/cache/` | 缓存监控 | `index.ts`, `types.ts` |

### 4.4 工具 API (tool/)

| 目录 | 模块 | 文件 |
|-----|------|------|
| `/api/tool/gen/` | 代码生成 | `index.ts`, `types.ts` |

### 4.5 工作流 API (workflow/)

| 目录 | 模块 | 文件 |
|-----|------|------|
| `/api/workflow/definition/` | 流程定义 | `index.ts`, `types.ts` |
| `/api/workflow/instance/` | 流程实例 | `index.ts`, `types.ts` |
| `/api/workflow/task/` | 任务管理 | `index.ts`, `types.ts` |
| `/api/workflow/leave/` | 请假流程 | `index.ts`, `types.ts` |
| `/api/workflow/category/` | 流程分类 | `index.ts`, `types.ts` |
| `/api/workflow/spel/` | SpEL 表达式 | `index.ts`, `types.ts` |
| `/api/workflow/workflowCommon/` | 工作流通用 | `index.ts`, `types.ts` |

### 4.6 演示 API (demo/)

| 目录 | 模块 | 文件 |
|-----|------|------|
| `/api/demo/demo/` | 功能演示 | `index.ts`, `types.ts` |
| `/api/demo/tree/` | 树形演示 | `index.ts`, `types.ts` |

---

## 五、组件目录 (src/components/)

### 5.1 基础组件

| 组件路径 | 组件名称 | 功能说明 |
|---------|---------|---------|
| `/components/Breadcrumb/` | Breadcrumb | 面包屑导航 |
| `/components/Pagination/` | Pagination | 分页组件 |
| `/components/RightToolbar/` | RightToolbar | 右侧工具栏 |
| `/components/TopNav/` | TopNav | 顶部导航 |
| `/components/ParentView/` | ParentView | 父级视图（用于嵌套路由） |

### 5.2 业务组件

| 组件路径 | 组件名称 | 功能说明 |
|---------|---------|---------|
| `/components/DictTag/` | DictTag | 字典标签 |
| `/components/Editor/` | Editor | 富文本编辑器 |
| `/components/FileUpload/` | FileUpload | 文件上传 |
| `/components/ImageUpload/` | ImageUpload | 图片上传 |
| `/components/ImagePreview/` | ImagePreview | 图片预览 |
| `/components/IconSelect/` | IconSelect | 图标选择器 |
| `/components/RoleSelect/` | RoleSelect | 角色选择器 |
| `/components/UserSelect/` | UserSelect | 用户选择器 |
| `/components/LangSelect/` | LangSelect | 语言选择器 |
| `/components/SizeSelect/` | SizeSelect | 尺寸选择器 |
| `/components/Screenfull/` | Screenfull | 全屏切换 |
| `/components/Hamburger/` | Hamburger | 折叠按钮 |
| `/components/SvgIcon/` | SvgIcon | SVG 图标 |
| `/components/iFrame/` | iFrame | iframe 嵌入 |
| `/components/RuoYiDoc/` | RuoYiDoc | 文档链接 |
| `/components/RuoYiGit/` | RuoYiGit | 代码仓库链接 |

### 5.3 流程组件 (Process/)

| 组件路径 | 组件名称 | 功能说明 |
|---------|---------|---------|
| `/components/Process/flowChart.vue` | FlowChart | 流程图 |
| `/components/Process/flowChartImg.vue` | FlowChartImg | 流程图图片 |
| `/components/Process/approvalButton.vue` | ApprovalButton | 审批按钮 |
| `/components/Process/approvalRecord.vue` | ApprovalRecord | 审批记录 |
| `/components/Process/MessageType.vue` | MessageType | 消息类型 |
| `/components/Process/processMeddle.vue` | ProcessMeddle | 流程干预 |
| `/components/Process/submitVerify.vue` | SubmitVerify | 提交验证 |

---

## 六、状态管理目录 (src/store/)

### 6.1 Store 结构

| 文件路径 | 模块名 | 功能说明 |
|---------|-------|---------|
| `/store/index.ts` | - | Store 初始化 |
| `/store/modules/app.ts` | app | 应用全局状态 |
| `/store/modules/user.ts` | user | 用户信息状态 |
| `/store/modules/permission.ts` | permission | 权限路由状态 |
| `/store/modules/settings.ts` | settings | 系统设置状态 |
| `/store/modules/tagsView.ts` | tagsView | 标签页视图状态 |
| `/store/modules/dict.ts` | dict | 字典数据状态 |
| `/store/modules/notice.ts` | notice | 通知公告状态 |

---

## 七、其他目录

### 7.1 工具函数 (src/utils/)

| 目录/文件 | 说明 |
|----------|------|
| `/utils/auth.ts` | 认证工具（Token 管理） |
| `/utils/dict.ts` | 字典工具 |
| `/utils/dynamicTitle.ts` | 动态标题工具 |
| `/utils/errorCode.ts` | 错误码定义 |
| `/utils/index.ts` | 通用工具函数 |
| `/utils/permission.ts` | 权限判断工具 |
| `/utils/remotefile.ts` | 远程文件工具 |
| `/utils/request.ts` | Axios 请求封装 |
| `/utils/ruoyi.ts` | 若依工具函数 |
| `/utils/theme.ts` | 主题工具 |
| `/utils/validate.ts` | 表单验证工具 |

### 7.2 自定义指令 (src/directive/)

| 文件 | 指令名 | 功能说明 |
|-----|-------|---------|
| `/directive/permission/index.ts` | v-hasPermi | 权限指令 |
| `/directive/common/index.ts` | v-hasRole | 角色指令 |

### 7.3 枚举定义 (src/enums/)

| 文件 | 说明 |
|-----|------|
| `/enums/business.ts` | 业务类型枚举 |
| `/enums/common.ts` | 通用枚举 |
| `/enums/gender.ts` | 性别枚举 |
| `/enums/http.ts` | HTTP 相关枚举 |
| `/enums/menu.ts` | 菜单类型枚举 |
| `/enums/notice.ts` | 公告类型枚举 |
| `/enums/operType.ts` | 操作类型枚举 |
| `/enums/status.ts` | 状态枚举 |

### 7.4 组合式函数 (src/hooks/)

| 文件 | 说明 |
|-----|------|
| `/hooks/useDownload.ts` | 文件下载钩子 |

### 7.5 布局组件 (src/layout/)

| 目录 | 说明 |
|-----|------|
| `/layout/components/` | 布局子组件（Sidebar, Navbar, TagsView 等） |
| `/layout/index.vue` | 主布局组件 |

---

## 八、模块统计

### 8.1 页面组件统计

| 模块分类 | 页面数量 |
|---------|---------|
| 首页与认证 | 6 |
| 系统管理 | 23 |
| 监控模块 | 7 |
| 工具模块 | 5 |
| 工作流模块 | 12 |
| 演示模块 | 2 |
| **总计** | **55** |

### 8.2 API 接口统计

| 模块分类 | API 模块数 |
|---------|-----------|
| 系统管理 | 14 |
| 监控模块 | 4 |
| 工具模块 | 1 |
| 工作流模块 | 7 |
| 演示模块 | 2 |
| **总计** | **28** |

### 8.3 公共组件统计

| 组件分类 | 组件数量 |
|---------|---------|
| 基础组件 | 5 |
| 业务组件 | 17 |
| 流程组件 | 7 |
| **总计** | **29** |

---

## 九、技术栈说明

- **框架：** Vue 3 (Composition API)
- **语言：** TypeScript
- **UI 库：** Element Plus
- **构建工具：** Vite
- **状态管理：** Pinia
- **路由：** Vue Router 4
- **HTTP 客户端：** Axios
- **CSS 预处理：** Sass/SCSS
- **代码规范：** ESLint + Prettier

---

**文档生成完成**
