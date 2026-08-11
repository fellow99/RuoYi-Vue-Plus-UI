# 规格文档索引

**项目名称：** RuoYi-Vue-Plus-UI (plus-ui)  
**版本：** 6.0.0  
**技术栈：** Vue 3.5 + TypeScript 6.0 + Element Plus 2.14 + Vite 8.1 + Pinia 4.0 + UnoCSS  
**文档生成时间：** 2026-08-10  
**最后更新：** 2026-08-10

---

## 一、文档总览

| 层级 | 分类 | 文档数量 | 说明 |
|------|------|---------|------|
| 整体 | 项目级顶层文档 | 6 | 架构、技术、宪法等全局文档 |
| 整体 | 整体规格文档 | 5 | overall-* 系列文档 |
| 模块 | 系统管理模块 | 11 | 002~020 共 11 个功能模块（001 预留） |
| 模块 | 系统监控模块 | 6 | 010~015 共 6 个功能模块 |
| 模块 | 系统工具模块 | 1 | 017-gen |
| 模块 | 扩展模块 | 2 | 101~102 共 2 个功能模块 |
| 模块 | v6 新增模块 | 3 | feature-120~feature-122 共 3 个新增模块 |
| **合计** | **22 目录 / 77 文件** | | |

> 每个模块目录含 3 份标准文档：spec.md（功能规格）、plan.md（技术方案）、test-cases.md（测试用例）

---

## 二、项目级顶层文档

| 文档 | 路径 | 说明 |
|------|------|------|
| **方案总纲** | [ARCHITECTURE.md](./ARCHITECTURE.md) | 系统整体架构设计：分层架构、模块划分、数据流、安全、部署 |
| **技术选型** | [TECH.md](./TECH.md) | 核心技术栈选型理由、版本、v5→v6 变更 |
| **宪法原则** | [constitution.md](./constitution.md) | 项目开发原则、编码规范、治理规则 |
| **项目结构** | [STRUCTURE.md](./STRUCTURE.md) | 源码目录结构、55 页面路由清单、23 组件清单 |
| **检查清单** | [SPECS_CHECKLIST.md](./SPECS_CHECKLIST.md) | 规格文档完成度追踪 |

### 整体规格文档

| 文档 | 路径 | 说明 |
|------|------|------|
| **整体规格** | [overall-spec.md](./overall-spec.md) | 系统级功能规格：核心特性、用户故事、非功能需求 |
| **整体方案** | [overall-plan.md](./overall-plan.md) | 系统级技术方案：选型理由、架构决策、关键技术实现 |
| **数据模型** | [overall-data-model.md](./overall-data-model.md) | 全局数据实体定义：核心类型、实体关系、Store 状态 |
| **接口模型** | [overall-api.md](./overall-api.md) | 全局 API 规范：130+ 端点清单、认证机制、加密协议 |
| **测试用例索引** | [overall-test-cases.md](./overall-test-cases.md) | 全模块测试用例索引与通用测试模式 |

---

## 三、系统管理模块（002 ~ 020）

> 编号 001 为 v5 租户管理编号，v6 已移除，预留。

### 002 — 用户管理 (User)

> 系统用户 CRUD、导入导出、角色分配、密码重置、个人中心（资料/头像/密码/第三方绑定/在线设备）。

| 文档 | 链接 | 说明 |
|------|------|------|
| 功能规格 | [002-user/spec.md](./002-user/spec.md) | 用户管理功能规格 |
| 技术方案 | [002-user/plan.md](./002-user/plan.md) | 用户管理技术实现方案 |
| 测试用例 | [002-user/test-cases.md](./002-user/test-cases.md) | 67 条 UI 功能测试用例 |

### 003 — 角色管理 (Role)

> 角色 CRUD、菜单权限树分配、6 种数据权限范围、用户分配。

| 文档 | 链接 | 说明 |
|------|------|------|
| 功能规格 | [003-role/spec.md](./003-role/spec.md) | 角色管理功能规格 |
| 技术方案 | [003-role/plan.md](./003-role/plan.md) | 角色管理技术实现方案 |
| 测试用例 | [003-role/test-cases.md](./003-role/test-cases.md) | 65 条 UI 功能测试用例 |

### 004 — 部门管理 (Dept)

> 组织机构（公司/部门/小组）树形结构，数据权限关联。

| 文档 | 链接 | 说明 |
|------|------|------|
| 功能规格 | [004-dept/spec.md](./004-dept/spec.md) | 部门管理功能规格 |
| 技术方案 | [004-dept/plan.md](./004-dept/plan.md) | 部门管理技术实现方案 |
| 测试用例 | [004-dept/test-cases.md](./004-dept/test-cases.md) | 46 条 UI 功能测试用例 |

### 005 — 岗位管理 (Post)

> 用户职务配置，部门树筛选，岗位与用户关联。

| 文档 | 链接 | 说明 |
|------|------|------|
| 功能规格 | [005-post/spec.md](./005-post/spec.md) | 岗位管理功能规格 |
| 技术方案 | [005-post/plan.md](./005-post/plan.md) | 岗位管理技术实现方案 |
| 测试用例 | [005-post/test-cases.md](./005-post/test-cases.md) | 40+ 条 UI 功能测试用例 |

### 006 — 菜单管理 (Menu)

> 菜单/按钮权限配置、路由管理、权限标识、动态路由基础。

| 文档 | 链接 | 说明 |
|------|------|------|
| 功能规格 | [006-menu/spec.md](./006-menu/spec.md) | 菜单管理功能规格 |
| 技术方案 | [006-menu/plan.md](./006-menu/plan.md) | 菜单管理技术实现方案 |
| 测试用例 | [006-menu/test-cases.md](./006-menu/test-cases.md) | 30 条 UI 功能测试用例 |

### 007 — 字典管理 (Dict)

> 字典类型 + 字典数据两级管理，缓存刷新，DictTag 组件全局使用。

| 文档 | 链接 | 说明 |
|------|------|------|
| 功能规格 | [007-dict/spec.md](./007-dict/spec.md) | 字典管理功能规格 |
| 技术方案 | [007-dict/plan.md](./007-dict/plan.md) | 字典管理技术实现方案 |
| 测试用例 | [007-dict/test-cases.md](./007-dict/test-cases.md) | 80 条 UI 功能测试用例 |

### 008 — 参数配置 (Config)

> 动态系统参数管理，键值对缓存，内联编辑，类型 Tab 筛选。

| 文档 | 链接 | 说明 |
|------|------|------|
| 功能规格 | [008-config/spec.md](./008-config/spec.md) | 参数配置功能规格 |
| 技术方案 | [008-config/plan.md](./008-config/plan.md) | 参数配置技术实现方案 |
| 测试用例 | [008-config/test-cases.md](./008-config/test-cases.md) | 42 条 UI 功能测试用例 |

### 009 — 通知公告 (Notice)

> 通知公告发布维护，富文本编辑，v6 新增 SSE/WebSocket 实时推送。

| 文档 | 链接 | 说明 |
|------|------|------|
| 功能规格 | [009-notice/spec.md](./009-notice/spec.md) | 通知公告功能规格 |
| 技术方案 | [009-notice/plan.md](./009-notice/plan.md) | 通知公告技术实现方案 |
| 测试用例 | [009-notice/test-cases.md](./009-notice/test-cases.md) | 55 条 UI 功能测试用例 |

### 019 — 客户端管理 (Client)

> OAuth2 多客户端管理，授权类型配置，Token 超时控制，白名单管理。

| 文档 | 链接 | 说明 |
|------|------|------|
| 功能规格 | [019-client/spec.md](./019-client/spec.md) | 客户端管理功能规格 |
| 技术方案 | [019-client/plan.md](./019-client/plan.md) | 客户端管理技术实现方案 |
| 测试用例 | [019-client/test-cases.md](./019-client/test-cases.md) | 56 条 UI 功能测试用例 |

### 020 — 文件管理 (OSS)

> 文件上传/下载/预览/删除，OSS 配置管理（MinIO/RustFS/S3），图片压缩/裁剪。

| 文档 | 链接 | 说明 |
|------|------|------|
| 功能规格 | [020-oss/spec.md](./020-oss/spec.md) | 文件管理功能规格 |
| 技术方案 | [020-oss/plan.md](./020-oss/plan.md) | 文件管理技术实现方案 |
| 测试用例 | [020-oss/test-cases.md](./020-oss/test-cases.md) | 22 条 UI 功能测试用例 |

---

## 四、系统监控模块（010 ~ 015）

### 010 — 操作日志 (OperLog)

> 操作日志查询、JSON 请求/响应详情、导出、清理。v6 新增 5 个查询字段。

| 文档 | 链接 | 说明 |
|------|------|------|
| 功能规格 | [010-operlog/spec.md](./010-operlog/spec.md) | 操作日志功能规格 |
| 技术方案 | [010-operlog/plan.md](./010-operlog/plan.md) | 操作日志技术实现方案 |
| 测试用例 | [010-operlog/test-cases.md](./010-operlog/test-cases.md) | 34 条 UI 功能测试用例 |

### 011 — 登录日志 (LoginLog)

> 登录记录查询、状态筛选、浏览器/OS 信息展示、删除/清理/解锁。

| 文档 | 链接 | 说明 |
|------|------|------|
| 功能规格 | [011-loginlog/spec.md](./011-loginlog/spec.md) | 登录日志功能规格 |
| 技术方案 | [011-loginlog/plan.md](./011-loginlog/plan.md) | 登录日志技术实现方案 |
| 测试用例 | [011-loginlog/test-cases.md](./011-loginlog/test-cases.md) | 50 条 UI 功能测试用例 |

### 012 — 在线用户 (Online)

> 在线用户监控、搜索筛选、强制踢出、会话信息展示。

| 文档 | 链接 | 说明 |
|------|------|------|
| 功能规格 | [012-online/spec.md](./012-online/spec.md) | 在线用户功能规格 |
| 技术方案 | [012-online/plan.md](./012-online/plan.md) | 在线用户技术实现方案 |
| 测试用例 | [012-online/test-cases.md](./012-online/test-cases.md) | 25 条 UI 功能测试用例 |

### 013 — 定时任务 (SnailJob)

> v6 用 SnailJob 替代 Quartz，iframe 嵌入 SnailJob Admin 控制台。

| 文档 | 链接 | 说明 |
|------|------|------|
| 功能规格 | [013-job/spec.md](./013-job/spec.md) | 定时任务功能规格 |
| 技术方案 | [013-job/plan.md](./013-job/plan.md) | 定时任务技术实现方案 |
| 测试用例 | [013-job/test-cases.md](./013-job/test-cases.md) | 34 条 UI 功能测试用例 |

### 014 — 缓存监控 (Cache)

> Redis 缓存信息仪表盘（信息表 + 命令统计饼图 + 内存仪表图），ECharts 可视化。

| 文档 | 链接 | 说明 |
|------|------|------|
| 功能规格 | [014-cache/spec.md](./014-cache/spec.md) | 缓存监控功能规格 |
| 技术方案 | [014-cache/plan.md](./014-cache/plan.md) | 缓存监控技术实现方案 |
| 测试用例 | [014-cache/test-cases.md](./014-cache/test-cases.md) | 36 条 UI 功能测试用例 |

### 015 — 服务监控 (Admin)

> SpringBootAdmin iframe 嵌入，CPU/内存/JVM/日志实时监控。

| 文档 | 链接 | 说明 |
|------|------|------|
| 功能规格 | [015-server/spec.md](./015-server/spec.md) | 服务监控功能规格 |
| 技术方案 | [015-server/plan.md](./015-server/plan.md) | 服务监控技术实现方案 |
| 测试用例 | [015-server/test-cases.md](./015-server/test-cases.md) | 25 条 UI 功能测试用例 |

---

## 五、系统工具模块（017）

### 017 — 代码生成 (Gen)

> v6 重大升级：多数据源代码生成，新增前端模板选择（Vue/React）、增强选项（导出/状态/唯一校验/排序）、树形增强选项。

| 文档 | 链接 | 说明 |
|------|------|------|
| 功能规格 | [017-gen/spec.md](./017-gen/spec.md) | 代码生成功能规格 |
| 技术方案 | [017-gen/plan.md](./017-gen/plan.md) | 代码生成技术实现方案 |
| 测试用例 | [017-gen/test-cases.md](./017-gen/test-cases.md) | 67 条 UI 功能测试用例 |

---

## 六、扩展模块（101 ~ 102）

### 101 — 工作流管理 (Workflow)

> Warm-Flow 工作流引擎，流程分类/定义/设计/实例/任务（待办/已办/抄送/我的单据/全部待办）/SpEL/请假示例。v6 任务管理拆分为 5 个独立页面。

| 文档 | 链接 | 说明 |
|------|------|------|
| 功能规格 | [101-workflow/spec.md](./101-workflow/spec.md) | 工作流功能规格 |
| 技术方案 | [101-workflow/plan.md](./101-workflow/plan.md) | 工作流技术实现方案 |
| 测试用例 | [101-workflow/test-cases.md](./101-workflow/test-cases.md) | 85 条 UI 功能测试用例 |

### 102 — 演示案例 (Demo)

> 框架功能演示（缓存/锁/限流/加密/脱敏/短信/邮件等）及树形组件演示。

| 文档 | 链接 | 说明 |
|------|------|------|
| 功能规格 | [102-demo/spec.md](./102-demo/spec.md) | 演示案例功能规格 |
| 技术方案 | [102-demo/plan.md](./102-demo/plan.md) | 演示案例技术实现方案 |
| 测试用例 | [102-demo/test-cases.md](./102-demo/test-cases.md) | 24 条 UI 功能测试用例 |

---

## 七、v6 新增模块（feature-120 ~ feature-122）

### feature-120 — AI 智能模块 (AI)

> v6 新增：SnailAI 智能聊天界面，iframe 嵌入，用户自动注册，TrustedCredential 认证。

| 文档 | 链接 | 说明 |
|------|------|------|
| 功能规格 | [feature-120-ai/spec.md](./feature-120-ai/spec.md) | AI 模块功能规格 |
| 技术方案 | [feature-120-ai/plan.md](./feature-120-ai/plan.md) | AI 模块技术实现方案 |
| 测试用例 | [feature-120-ai/test-cases.md](./feature-120-ai/test-cases.md) | 19 条 UI 功能测试用例 |

### feature-121 — 统一消息推送 (Message)

> v6 新增：SSE/WebSocket 双协议统一推送，Pinia Store + localStorage 已读缓存 + ElNotification 桌面通知，消息分类（system/notice/workflow）。

| 文档 | 链接 | 说明 |
|------|------|------|
| 功能规格 | [feature-121-message/spec.md](./feature-121-message/spec.md) | 消息推送功能规格 |
| 技术方案 | [feature-121-message/plan.md](./feature-121-message/plan.md) | 消息推送技术实现方案 |
| 测试用例 | [feature-121-message/test-cases.md](./feature-121-message/test-cases.md) | 32 条功能测试用例 |

### feature-122 — SnailAI 控制台 (SnailAI Admin)

> v6 新增：SnailAI Admin Console iframe 嵌入，AI 模型管理与配置。

| 文档 | 链接 | 说明 |
|------|------|------|
| 功能规格 | [feature-122-snailai/spec.md](./feature-122-snailai/spec.md) | SnailAI 控制台功能规格 |
| 技术方案 | [feature-122-snailai/plan.md](./feature-122-snailai/plan.md) | SnailAI 控制台技术实现方案 |
| 测试用例 | [feature-122-snailai/test-cases.md](./feature-122-snailai/test-cases.md) | 20 条 UI 功能测试用例 |

---

## 八、模块编号一览

| 编号 | 模块名 | 英文名 | 分类 | 备注 |
|------|--------|--------|------|------|
| 001 | ～预留～ | — | — | v5 租户管理已移除 |
| 002 | 用户管理 | User | 系统管理 | |
| 003 | 角色管理 | Role | 系统管理 | |
| 004 | 部门管理 | Dept | 系统管理 | |
| 005 | 岗位管理 | Post | 系统管理 | |
| 006 | 菜单管理 | Menu | 系统管理 | |
| 007 | 字典管理 | Dict | 系统管理 | |
| 008 | 参数配置 | Config | 系统管理 | |
| 009 | 通知公告 | Notice | 系统管理 | |
| 010 | 操作日志 | OperLog | 系统监控 | |
| 011 | 登录日志 | LoginLog | 系统监控 | |
| 012 | 在线用户 | Online | 系统监控 | |
| 013 | 定时任务 | Job | 系统监控 | v6 改用 SnailJob |
| 014 | 缓存监控 | Cache | 系统监控 | |
| 015 | 服务监控 | Server | 系统监控 | |
| 017 | 代码生成 | Gen | 系统工具 | |
| 019 | 客户端管理 | Client | 系统管理 | |
| 020 | 文件管理 | OSS | 系统管理 | |
| 101 | 工作流管理 | Workflow | 扩展模块 | |
| 102 | 演示案例 | Demo | 扩展模块 | |
| 120 | AI 智能模块 | AI | v6 新增 | feature-120 |
| 121 | 统一消息推送 | Message | v6 新增 | feature-121 |
| 122 | SnailAI 控制台 | SnailAI | v6 新增 | feature-122 |

---

## 九、模块文档结构规范

每个模块目录 `NNN-name/` 或 `feature-NNN-name/` 下包含以下 3 份标准文档：

| 文件 | 命名 | 说明 |
|------|------|------|
| 功能规格 | `spec.md` | 定义模块的功能需求、用户故事、验收标准（技术无关） |
| 技术方案 | `plan.md` | 模块的技术实现方案、架构决策、组件设计、API 契约 |
| 测试用例 | `test-cases.md` | UI 功能测试用例，Given-When-Then 格式，可追溯至 spec 需求 |

---

## 十、快速导航

| 目标读者 | 推荐阅读顺序 |
|---------|-------------|
| **新加入开发者** | constitution.md → STRUCTURE.md → overall-spec.md → 具体模块 spec.md |
| **架构师 / Tech Lead** | ARCHITECTURE.md → TECH.md → overall-plan.md → overall-api.md |
| **前端开发** | STRUCTURE.md → 对应模块的 spec.md + plan.md + test-cases.md |
| **后端开发** | overall-api.md → overall-data-model.md → 对应模块的 plan.md |
| **测试 / QA** | overall-test-cases.md → SPECS_CHECKLIST.md → 各模块 test-cases.md |
| **产品经理** | overall-spec.md → 对应模块 spec.md |

---

**文档维护者：** RuoYi-Vue-Plus 开发团队  
**文档仓库：** `RuoYi-Vue-Plus-UI/specs/`  
**最后更新：** 2026-08-10
