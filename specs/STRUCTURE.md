# plus-ui 项目目录结构与路由清单

**项目名称：** RuoYi-Vue-Plus-UI (plus-ui)  
**技术栈：** Vue 3.5 + TypeScript 6.0 + Element Plus 2.14 + Vite 8.1  
**版本：** 6.0.0  
**生成时间：** 2026-08-10

---

## 一、项目根目录结构

```
RuoYi-Vue-Plus-UI/
├── .claude/                          # Claude AI 配置
├── .codegraph/                       # Codegraph 知识图谱索引
├── .codex/                           # Codex 配置
├── .editorconfig                     # 编辑器配置
├── .env.development                  # 开发环境变量
├── .env.production                   # 生产环境变量
├── .gitignore                        # Git 忽略配置
├── .omo/                             # OMO 工作流配置
├── .oxfmtrc.json                     # oxfmt 格式化配置
├── .oxlintrc.json                    # oxlint 代码检查配置
├── gen/                              # 代码生成器输出目录（gitignored）
├── index.html                        # 入口 HTML
├── LICENSE                           # MIT 许可证
├── package.json                      # 项目依赖与脚本
├── pnpm-lock.yaml                    # pnpm 依赖锁定
├── pnpm-workspace.yaml               # pnpm 工作空间配置
├── public/                           # 静态资源（不经过编译）
├── src/                              # 源代码目录 ★
├── tsconfig.json                     # TypeScript 配置
├── uno.config.ts                     # UnoCSS 配置
├── vite/                             # Vite 构建插件目录
│   └── plugins/                      # 构建插件（压缩、SVG、自动导入等）
├── vite.config.ts                    # Vite 构建配置
└── specs/                            # 规范文档目录（本文档所在）
```

---

## 二、源代码目录结构（src/）

```
src/
├── animate.ts                        # Animate.css 动画引入
├── api/                              # API 接口层
│   ├── ai/                           # AI 模块接口
│   │   ├── agent/                    # AI Agent 相关接口
│   │   └── index.ts
│   ├── demo/                         # 演示案例接口
│   │   ├── demo/                     # Demo 页面接口
│   │   └── tree/                     # Tree 演示接口
│   ├── login.ts                      # 登录/注册/登出接口
│   ├── menu.ts                       # 菜单/路由接口
│   ├── monitor/                      # 监控模块接口
│   │   ├── cache/                    # 缓存监控接口
│   │   ├── loginInfo/                # 登录日志接口
│   │   ├── online/                   # 在线用户接口
│   │   └── operlog/                  # 操作日志接口
│   ├── system/                       # 系统管理接口
│   │   ├── client/                   # 客户端管理接口
│   │   ├── config/                   # 参数配置接口
│   │   ├── dept/                     # 部门管理接口
│   │   ├── dict/                     # 字典管理接口
│   │   ├── menu/                     # 菜单管理接口
│   │   ├── message/                  # 统一消息推送接口
│   │   ├── notice/                   # 通知公告接口
│   │   ├── oss/                      # 文件管理接口
│   │   ├── ossConfig/                # 文件配置管理接口
│   │   ├── post/                     # 岗位管理接口
│   │   ├── role/                     # 角色管理接口
│   │   ├── social/                   # 社交登录接口
│   │   └── user/                     # 用户管理接口
│   ├── tool/                         # 系统工具接口
│   │   └── gen/                      # 代码生成接口
│   ├── types.ts                      # 通用 API 类型定义
│   └── workflow/                     # 工作流接口
│       ├── category/                 # 流程分类接口
│       ├── definition/               # 流程定义接口
│       ├── instance/                 # 流程实例接口
│       ├── leave/                    # 请假流程接口
│       ├── spel/                     # SpEL 表达式接口
│       ├── task/                     # 任务管理接口
│       └── workflowCommon/           # 工作流通用接口
├── assets/                           # 静态资源
│   ├── icons/                        # SVG 图标
│   ├── images/                       # 图片资源
│   └── styles/                       # 全局样式
├── components/                       # 公共组件
│   ├── Breadcrumb/                   # 面包屑导航
│   ├── DictTag/                      # 字典标签
│   ├── Editor/                       # 富文本编辑器（WangEditor）
│   ├── FileUpload/                   # 文件上传
│   ├── Hamburger/                    # 侧边栏折叠按钮
│   ├── IconSelect/                   # 图标选择器
│   ├── iFrame/                       # iframe 内嵌页面
│   ├── ImagePreview/                 # 图片预览
│   ├── ImageUpload/                  # 图片上传（含裁剪）
│   ├── LangSelect/                   # 语言切换
│   ├── Pagination/                   # 分页组件
│   ├── ParentView/                   # 父级路由视图
│   ├── Process/                      # 流程设计器
│   ├── RightToolbar/                 # 右侧工具栏
│   ├── RoleSelect/                   # 角色选择器
│   ├── RuoYiDoc/                     # 项目文档链接
│   ├── RuoYiGit/                     # 项目仓库链接
│   ├── Screenfull/                   # 全屏切换
│   ├── SizeSelect/                   # 布局大小切换
│   ├── SvgIcon/                      # SVG 图标组件
│   ├── TopNav/                       # 顶部导航
│   ├── TreePanel/                    # 树面板通用组件
│   └── UserSelect/                   # 用户选择器
├── directive/                        # 自定义指令
│   ├── common/                       # 通用指令（防抖、拖拽等）
│   ├── index.ts                      # 指令注册入口
│   └── permission/                   # 权限指令（v-hasPermi, v-hasRole）
├── enums/                            # 枚举常量
├── hooks/                            # 组合式函数（Composables）
│   ├── async/                        # 异步操作 hooks
│   ├── dialog/                       # 弹窗 hooks
│   ├── form/                         # 表单 hooks
│   ├── table/                        # 表格 hooks
│   └── tree/                         # 树 hooks
├── lang/                             # 国际化
│   ├── en_US.ts                      # 英文语言包
│   ├── index.ts                      # i18n 初始化
│   └── zh_CN.ts                      # 中文语言包
├── layout/                           # 布局组件
│   ├── components/                   # 布局子组件
│   │   ├── AppMain.vue               # 主内容区
│   │   ├── Navbar.vue                # 导航栏
│   │   ├── Settings/                 # 布局设置面板
│   │   ├── Sidebar/                  # 侧边栏
│   │   ├── SocialCallback/           # 社交登录回调
│   │   └── TagsView/                 # 标签页视图
│   └── index.vue                     # 布局根组件
├── plugins/                          # 插件模块
│   ├── auth.ts                       # 认证插件
│   ├── cache.ts                      # 缓存插件
│   ├── download.ts                   # 文件下载插件
│   ├── index.ts                      # 插件注册入口
│   ├── modal.ts                      # 模态框插件
│   ├── svgicon.ts                    # SVG 图标插件
│   └── tab.ts                        # 标签页插件
├── router/                           # 路由
│   └── index.ts                      # 路由配置（常量路由 + 动态路由）
├── store/                            # Pinia 状态管理
│   ├── index.ts                      # Pinia 初始化
│   └── modules/                      # Store 模块
│       ├── app.ts                    # 应用全局状态（侧边栏、设备类型）
│       ├── dict.ts                   # 字典缓存
│       ├── notice.ts                 # 消息通知（SSE/WebSocket）
│       ├── permission.ts             # 权限路由状态
│       ├── settings.ts               # 系统设置
│       ├── tagsView.ts               # 标签页状态
│       └── user.ts                   # 用户状态（Token、用户信息）
├── types/                            # 全局类型定义
├── utils/                            # 工具函数
│   ├── auth.ts                       # Token 工具
│   ├── request.ts                    # Axios 请求封装
│   └── ...                           # 其他工具函数
├── views/                            # 页面视图 ★
│   ├── ai/                           # AI 模块
│   │   └── chat/                     # AI 聊天页面
│   ├── demo/                         # 演示案例
│   │   ├── demo/                     # Demo 示例
│   │   └── tree/                     # 树形演示
│   ├── error/                        # 错误页面
│   │   ├── 401.vue                   # 无权限页
│   │   └── 404.vue                   # 页面不存在
│   ├── index.vue                     # 首页（工作台）
│   ├── login.vue                     # 登录页
│   ├── monitor/                      # 系统监控
│   │   ├── admin/                    # 服务监控（SpringBootAdmin）
│   │   ├── cache/                    # 缓存监控
│   │   ├── logininfo/                # 登录日志
│   │   ├── online/                   # 在线用户
│   │   ├── operlog/                  # 操作日志
│   │   ├── snailai/                  # SnailAI 控制台
│   │   └── snailjob/                 # SnailJob 调度中心
│   ├── redirect/                     # 重定向页
│   ├── register.vue                  # 注册页
│   ├── system/                       # 系统管理
│   │   ├── client/                   # 客户端管理
│   │   ├── config/                   # 参数配置
│   │   ├── dept/                     # 部门管理
│   │   ├── dict/                     # 字典管理
│   │   ├── menu/                     # 菜单管理
│   │   ├── notice/                   # 通知公告
│   │   ├── oss/                      # 文件管理
│   │   ├── post/                     # 岗位管理
│   │   ├── role/                     # 角色管理
│   │   └── user/                     # 用户管理
│   ├── tool/                         # 系统工具
│   │   └── gen/                      # 代码生成
│   └── workflow/                     # 工作流
│       ├── category/                 # 流程分类
│       ├── leave/                    # 请假示例
│       ├── processDefinition/        # 流程定义
│       ├── processInstance/          # 流程实例
│       ├── spel/                     # SpEL 表达式
│       └── task/                     # 任务管理
├── animate.ts                        # 动画引入
├── App.vue                           # 根组件
├── main.ts                           # 应用入口
├── permission.ts                     # 路由权限守卫
└── settings.ts                       # 全局系统设置
```

---

## 三、页面与路由清单

### 3.1 公共路由（constantRoutes）

| 路由路径 | 页面组件 | 名称 | 说明 | 侧边栏 |
|----------|----------|------|------|--------|
| `/index` | `views/index.vue` | Index | 首页（工作台） | 显示 |
| `/login` | `views/login.vue` | — | 用户登录页 | 隐藏 |
| `/register` | `views/register.vue` | — | 用户注册页 | 隐藏 |
| `/social-callback` | `layout/components/SocialCallback/index.vue` | — | 社交登录回调 | 隐藏 |
| `/redirect/:path(.*)` | `views/redirect/index.vue` | — | 重定向页面 | 隐藏 |
| `/user/profile` | `views/system/user/profile/index.vue` | Profile | 个人中心 | 隐藏 |
| `/:pathMatch(.*)*` | `views/error/404.vue` | — | 404 页面 | 隐藏 |
| `/401` | `views/error/401.vue` | — | 401 无权限页 | 隐藏 |

### 3.2 系统管理模块（system/）

| 路由路径 | 页面组件 | 名称 | 功能说明 |
|----------|----------|------|----------|
| `/system/user` | `views/system/user/index.vue` | User | 用户管理列表 |
| `/system/user/authRole/:id` | `views/system/user/authRole.vue` | — | 用户分配角色 |
| `/system/role` | `views/system/role/index.vue` | Role | 角色管理列表 |
| `/system/role/authUser/:id` | `views/system/role/authUser.vue` | — | 角色分配用户 |
| `/system/role/selectUser` | `views/system/role/selectUser.vue` | — | 选择用户 |
| `/system/dept` | `views/system/dept/index.vue` | Dept | 部门管理（树形） |
| `/system/post` | `views/system/post/index.vue` | Post | 岗位管理列表 |
| `/system/menu` | `views/system/menu/index.vue` | Menu | 菜单管理（树形） |
| `/system/dict` | `views/system/dict/index.vue` | Dict | 字典类型管理 |
| `/system/dict/data/:id` | `views/system/dict/data.vue` | — | 字典数据管理 |
| `/system/config` | `views/system/config/index.vue` | Config | 参数配置列表 |
| `/system/notice` | `views/system/notice/index.vue` | Notice | 通知公告列表 |
| `/system/client` | `views/system/client/index.vue` | Client | 客户端管理列表 |
| `/system/oss` | `views/system/oss/index.vue` | Oss | 文件管理列表 |
| `/system/oss/config` | `views/system/oss/config.vue` | — | 文件配置管理 |

### 3.3 系统监控模块（monitor/）

| 路由路径 | 页面组件 | 名称 | 功能说明 |
|----------|----------|------|----------|
| `/monitor/operlog` | `views/monitor/operlog/index.vue` | Operlog | 操作日志查询 |
| `/monitor/logininfo` | `views/monitor/logininfo/index.vue` | LoginInfo | 登录日志查询 |
| `/monitor/online` | `views/monitor/online/index.vue` | Online | 在线用户监控 |
| `/monitor/job` | SnailJob 外部跳转 | Job | 定时任务（SnailJob） |
| `/monitor/cache` | `views/monitor/cache/index.vue` | Cache | 缓存监控 |
| `/monitor/admin` | `views/monitor/admin/index.vue` | Admin | 服务监控（SpringBootAdmin） |
| `/monitor/snailai` | `views/monitor/snailai/index.vue` | SnailAI | SnailAI 控制台 |

### 3.4 系统工具模块（tool/）

| 路由路径 | 页面组件 | 名称 | 功能说明 |
|----------|----------|------|----------|
| `/tool/gen` | `views/tool/gen/index.vue` | Gen | 代码生成列表 |
| `/tool/gen/editTable` | `views/tool/gen/editTable.vue` | — | 编辑生成配置 |
| `/tool/gen/importTable` | `views/tool/gen/importTable.vue` | — | 导入数据表 |

### 3.5 工作流模块（workflow/）

| 路由路径 | 页面组件 | 名称 | 功能说明 |
|----------|----------|------|----------|
| `/workflow/category` | `views/workflow/category/index.vue` | Category | 流程分类管理 |
| `/workflow/definition` | `views/workflow/processDefinition/index.vue` | Definition | 流程定义管理 |
| `/workflow/definition/design/:id` | `views/workflow/processDefinition/design.vue` | — | 流程设计器 |
| `/workflow/instance` | `views/workflow/processInstance/index.vue` | Instance | 流程实例管理 |
| `/workflow/task` | `views/workflow/task/*.vue` | Task | 任务管理（待办/已办/抄送/我的单据） |
| `/workflow/spel` | `views/workflow/spel/index.vue` | Spel | SpEL 表达式管理 |
| `/workflow/leave` | `views/workflow/leave/index.vue` | Leave | 请假流程示例 |

### 3.6 演示案例模块（demo/）

| 路由路径 | 页面组件 | 名称 | 功能说明 |
|----------|----------|------|----------|
| `/demo/demo` | `views/demo/demo/index.vue` | Demo | 功能演示（缓存/锁/限流/加密等） |
| `/demo/tree` | `views/demo/tree/index.vue` | Tree | 树形组件演示 |

### 3.7 AI 模块（ai/）

| 路由路径 | 页面组件 | 名称 | 功能说明 |
|----------|----------|------|----------|
| `/ai/chat` | `views/ai/chat/index.vue` | Chat | AI 智能聊天 |

---

## 四、状态管理模块（Pinia Store）

| Store 模块 | 文件路径 | 功能说明 |
|-----------|----------|----------|
| `useAppStore` | `store/modules/app.ts` | 侧边栏状态、设备类型、布局大小 |
| `useDictStore` | `store/modules/dict.ts` | 字典数据缓存 |
| `useNoticeStore` | `store/modules/notice.ts` | SSE/WebSocket 消息通知 |
| `usePermissionStore` | `store/modules/permission.ts` | 动态路由、菜单权限 |
| `useSettingsStore` | `store/modules/settings.ts` | 系统设置（主题、布局等） |
| `useTagsViewStore` | `store/modules/tagsView.ts` | 标签页导航状态 |
| `useUserStore` | `store/modules/user.ts` | 用户信息、Token、权限列表 |

---

## 五、公共组件清单

| 组件 | 路径 | 功能说明 |
|------|------|----------|
| Breadcrumb | `components/Breadcrumb/` | 面包屑导航 |
| DictTag | `components/DictTag/` | 字典标签渲染 |
| Editor | `components/Editor/` | 富文本编辑器（WangEditor） |
| FileUpload | `components/FileUpload/` | 通用文件上传 |
| Hamburger | `components/Hamburger/` | 侧边栏折叠切换 |
| IconSelect | `components/IconSelect/` | 图标选择器 |
| iFrame | `components/iFrame/` | 内嵌 iframe 页面 |
| ImagePreview | `components/ImagePreview/` | 图片预览 |
| ImageUpload | `components/ImageUpload/` | 图片上传（含裁剪 vue-cropper） |
| LangSelect | `components/LangSelect/` | 语言切换（中/英） |
| Pagination | `components/Pagination/` | 通用分页组件 |
| ParentView | `components/ParentView/` | 路由父级容器 |
| Process | `components/Process/` | 流程设计器 |
| RightToolbar | `components/RightToolbar/` | 表格右侧工具栏（搜索/刷新） |
| RoleSelect | `components/RoleSelect/` | 角色下拉选择 |
| RuoYiDoc | `components/RuoYiDoc/` | 文档链接入口 |
| RuoYiGit | `components/RuoYiGit/` | 代码仓库链接入口 |
| Screenfull | `components/Screenfull/` | 全屏切换 |
| SizeSelect | `components/SizeSelect/` | Element 布局大小切换 |
| SvgIcon | `components/SvgIcon/` | SVG 图标渲染 |
| TopNav | `components/TopNav/` | 顶部导航栏 |
| TreePanel | `components/TreePanel/` | 树形面板通用组件 |
| UserSelect | `components/UserSelect/` | 用户下拉选择 |

---

## 六、关键技术配置文件

| 文件 | 用途 |
|------|------|
| `package.json` | 项目依赖、脚本、元信息 |
| `tsconfig.json` | TypeScript 编译配置（strict、路径别名 @/） |
| `vite.config.ts` | Vite 构建配置（代理、插件、CSS） |
| `uno.config.ts` | UnoCSS 原子化 CSS 配置 |
| `.env.development` | 开发环境变量（API 地址、加密密钥、SSE 配置） |
| `.env.production` | 生产环境变量 |
| `.oxlintrc.json` | oxlint 代码检查规则 |
| `.oxfmtrc.json` | oxfmt 代码格式化规则 |
| `pnpm-workspace.yaml` | pnpm 工作空间配置 |
