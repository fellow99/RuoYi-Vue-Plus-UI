# 客户端管理规格文档 (spec.md)

**模块编号：** 019-client
**模块名称：** 客户端管理 (Client Management / OAuth2 Client)
**版本：** 6.0.0
**最后更新：** 2026-08-10
**技术栈：** Vue 3 + TypeScript + Element Plus + Vite

---

## 一、模块概述

### 1.1 业务定位

客户端管理是 RuoYi-Vue-Plus v6 新增的 OAuth2 多客户端认证配置模块，对应后端表 `sys_client`。作为系统认证授权体系的核心基础设施，它允许管理员为不同的接入渠道（Web 前端、移动 App、微信小程序、第三方应用等）注册独立的 OAuth2 客户端，并为每个客户端配置独立的授权类型、Token 过期策略、访问路径白名单和 IP 白名单。

在 v6 版本中，所有前端请求均携带 `clientid` 请求头（通过 `VITE_APP_CLIENT_ID` 环境变量配置），后端根据 clientId 匹配对应的客户端配置来执行认证和鉴权逻辑。

### 1.2 模块范围

本模块覆盖客户端信息的完整生命周期管理：

- 客户端的分页查询与多条件筛选（按 clientKey、clientSecret、状态）
- 客户端的新增、编辑、删除（支持单选和批量删除）
- 客户端 key（clientKey）和秘钥（clientSecret）的管理，新增后不可修改
- 授权类型（grantType）的多选配置（password、social、refresh_token 等）
- 设备类型（deviceType）的分类配置（PC、App、小程序等）
- 访问路径白名单（accessPath）配置，支持通配符和分隔符
- IP 白名单（ipWhitelist）配置，支持精确 IP、通配符和 CIDR 记法
- Token 活跃超时（activeTimeout）和固定超时（timeout）配置
- 客户端状态的启用/停用切换（el-switch inline 操作）
- 客户端列表数据导出为 Excel

### 1.3 用户故事

- 作为管理员，我可以为新的前端应用注册一个 OAuth2 客户端，生成唯一的 clientKey 和 clientSecret，以便该应用接入系统认证。
- 作为管理员，我可以为不同设备类型（PC、App、小程序）的客户端配置各自的授权类型，如 PC 端支持密码和刷新令牌，App 端额外支持短信登录。
- 作为管理员，我可以设置每个客户端的 Token 超时策略，控制活跃超时时间和绝对过期时间，以平衡安全性和用户体验。
- 作为管理员，我可以限制特定客户端只允许访问某些接口路径，或只允许来自特定 IP 的请求，以增强安全性。
- 作为管理员，我可以随时启用或停用某个客户端，在停用后该客户端将无法通过认证。

---

## 二、功能需求 (FR)

### FR-CLIENT-001：客户端列表查询

系统 MUST 提供客户端的分页列表查询功能，包含以下筛选条件：

| 筛选字段 | 类型 | 说明 |
|----------|------|------|
| clientKey | 文本输入 | 客户端 key，模糊匹配 |
| clientSecret | 文本输入 | 客户端秘钥，模糊匹配 |
| status | 下拉选择 | 客户端状态（0正常/1停用），字典值 `sys_normal_disable` |

查询结果以分页表格形式展示，包含以下列：

| 列 | 字段 | 说明 |
|----|------|------|
| 选择框 | — | 多选 checkbox，用于批量操作 |
| 客户端id | clientId | 客户端唯一标识（字符串类型） |
| 客户端key | clientKey | 客户端密钥标识，唯一 |
| 客户端秘钥 | clientSecret | 客户端密钥，脱敏显示或完整显示 |
| 授权类型 | grantTypeList | 多值标签展示，通过 `<dict-tag>` 渲染，字典类型 `sys_grant_type` |
| 设备类型 | deviceType | 设备类型标签，通过 `<dict-tag>` 渲染，字典类型 `sys_device_type` |
| 白名单路径 | accessPathList | 多值 Tag 标签展示，支持换行/逗号/分号分隔 |
| 白名单IP | ipWhitelistList | 多值 Tag 标签展示，精确 IP 以绿色 success 标签渲染 |
| Token活跃超时时间 | activeTimeout | 数值（单位：秒），默认 1800（30 分钟），-1 表示永不过期 |
| Token固定超时时间 | timeout | 数值（单位：秒），默认 604800（7 天），-1 表示永不过期 |
| 状态 | status | 正常/停用，以 el-switch 开关组件内联操作 |
| 操作 | — | 修改、删除按钮（tooltip + 图标按钮） |

**特殊说明：**
- 表格包含一个 `v-if="false"` 隐藏列 `id`（table 主键），用于 selection-change 事件收集选中行的 ID。
- 白名单路径和 IP 列优先使用后端返回的 `accessPathList` / `ipWhitelistList` 数组，若无数组则按换行符、逗号、分号拆分原始字符串 `accessPath` / `ipWhitelist`。

### FR-CLIENT-002：客户端新增

系统 MUST 支持通过弹窗表单新增客户端。

**表单字段：**

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| clientKey | 文本输入 (el-input) | 是 | 客户端 key，新增后可编辑，非空校验 |
| clientSecret | 文本输入 (el-input) | 是 | 客户端秘钥，新增后可编辑，非空校验 |
| grantTypeList | 多选下拉 (el-select multiple) | 是 | 授权类型，数据源来自字典 `sys_grant_type`，至少选择一个 |
| deviceType | 单选下拉 (el-select) | 是 | 设备类型，数据源来自字典 `sys_device_type` |
| accessPath | 文本域 (el-input textarea) | 否 | 允许访问路径，支持换行、逗号、分号分隔，通配符如 `/app/**`。为空表示允许访问所有接口路径 |
| ipWhitelist | 文本域 (el-input textarea) | 否 | IP 白名单，支持精确 IP（`127.0.0.1`）、通配符（`192.168.*.*`）、CIDR（`10.0.0.0/24`），支持换行、逗号、分号分隔。为空表示允许所有 IP |
| activeTimeout | 数字输入 (el-input) | 否 | Token 活跃超时时间（秒），默认 1800（30 分钟），tooltip 提示 |
| timeout | 数字输入 (el-input) | 否 | Token 固定超时时间（秒），默认 604800（7 天），tooltip 提示 |
| status | 单选框组 (el-radio-group) | 否 | 客户端状态，默认 "0"（正常），数据源来自字典 `sys_normal_disable` |

**交互规则：**
- 点击"新增"按钮 → 弹出"添加客户端管理"对话框，宽度 760px
- 表单字段初始化为默认值（status = '0'）
- 提交前进行前端表单校验（必填项检查：clientKey、clientSecret、grantTypeList、deviceType）
- clientKey 和 clientSecret 在新增模式下可编辑（`form.id != null` 时为 disabled）
- 提交成功后关闭对话框，刷新列表，显示"修改成功"提示

### FR-CLIENT-003：客户端编辑

系统 MUST 支持通过弹窗表单编辑已有客户端。

**交互规则：**
- 点击行内"修改"按钮或选中单条记录后点击工具栏"修改"按钮
- 先调用 `getClient(clientId)` 接口获取客户端详情
- 将接口返回数据回填到表单（Object.assign）
- 弹窗标题切换为"修改客户端管理"
- **clientKey 和 clientSecret 在编辑模式下禁用**（`:disabled="form.id != null"`），新增后不可修改
- 提交时根据 `form.id` 是否存在判断调用 addClient 还是 updateClient

### FR-CLIENT-004：客户端删除

系统 MUST 支持客户端的单条删除和批量删除。

**交互规则：**
- 删除前弹出确认对话框：`是否确认删除客户端管理编号为"<clientIds>"的数据项？`
- 调用 `delClient(clientIds)` 接口
- 支持批量删除：表格多选后点击工具栏"删除"按钮
- 单条删除：inline 行操作按钮
- 删除成功后刷新列表，显示"删除成功"提示

### FR-CLIENT-005：客户端状态切换

系统 MUST 支持在列表页通过 el-switch 开关组件直接切换客户端的启用/停用状态。

**交互规则：**
- 列表中状态列以 el-switch 开关组件渲染，`active-value="0"` / `inactive-value="1"`
- 切换前弹出确认对话框：`确认要"启用"吗?` 或 `确认要"停用"吗?`
- 调用 `changeStatus(clientId, status)` 接口
- 成功：显示"启用成功"或"停用成功"提示
- 失败（用户取消或接口报错）：将 switch 值回滚到切换前状态（`row.status = row.status === '0' ? '1' : '0'`）

### FR-CLIENT-006：数据导出

系统 MUST 支持将客户端列表数据导出为 Excel 文件。

**交互规则：**
- 点击"导出"按钮，调用 download 工具函数
- 导出 URL：`system/client/export`
- 携带当前查询参数（queryParams）
- 导出文件名格式：`client_<timestamp>.xlsx`
- 需要 `system:client:export` 权限

### FR-CLIENT-007：授权类型多选

系统 MUST 支持为每个客户端选择多个授权类型（grantType）。

**交互规则：**
- 表单中使用 `el-select` 组件，设置 `multiple` 属性，绑定 `grantTypeList` 数组
- 授权类型选项来自字典 `sys_grant_type`，典型值包括：
  - `password`（密码模式）
  - `social`（社交登录模式）
  - `refresh_token`（刷新令牌）
  - `sms`（短信登录）
  - `authorization_code`（授权码模式）
  - `client_credentials`（客户端凭证模式）
- 列表中以 `<dict-tag>` 组件渲染多值标签，标签宽度自适应换行（flex-wrap）

### FR-CLIENT-008：设备类型选择

系统 MUST 支持为每个客户端选择设备类型（deviceType）。

**交互规则：**
- 表单中使用 `el-select` 组件单选
- 设备类型选项来自字典 `sys_device_type`，典型值包括：`pc`、`app`、`miniapp` 等
- 列表中以 `<dict-tag>` 组件渲染标签

### FR-CLIENT-009：白名单路径配置

系统 MUST 支持为每个客户端配置允许访问的接口路径白名单。

**交互规则：**
- 表单中以 `el-input` textarea 组件呈现，4 行高度
- 多条路径支持换行（`\n`）、英文逗号（`,`）、英文分号（`;`）分隔
- 支持 Ant 风格通配符，如 `/app/**`、`/system/user/*`
- 含 tooltip 帮助说明：`多个路径可按换行、逗号或分号分隔；为空表示允许访问所有接口路径`
- 列表中以 Tag 标签呈现，优先使用后端返回的 `accessPathList` 数组
- 若 `accessPathList` 为空且 `accessPath` 也为空，显示"全部路径"文本（灰色次要色）

### FR-CLIENT-010：IP 白名单配置

系统 MUST 支持为每个客户端配置 IP 白名单。

**交互规则：**
- 表单中以 `el-input` textarea 组件呈现，4 行高度
- 支持三种 IP 格式：
  - 精确 IP：`127.0.0.1`
  - 通配符 IP：`192.168.*.*`
  - CIDR 记法：`10.0.0.0/24`
- 多个规则支持换行（`\n`）、英文逗号（`,`）、英文分号（`;`）分隔
- 含 tooltip 帮助说明：`支持精确IP、通配符和CIDR；多个规则可按换行、逗号或分号分隔；为空表示允许所有IP`
- 列表中以 Tag 标签呈现（type="success" 绿色），优先使用后端返回的 `ipWhitelistList` 数组
- 若 `ipWhitelistList` 为空且 `ipWhitelist` 也为空，显示"全部IP"文本（灰色次要色）

### FR-CLIENT-011：Token 超时配置

系统 MUST 支持为每个客户端配置两种 Token 超时策略。

**交互规则：**
- `activeTimeout`（Token 活跃超时时间）：指定时间内无操作则 Token 过期，单位秒。默认 1800（30 分钟）。表单中 label 旁有 tooltip 说明。
- `timeout`（Token 固定超时时间）：指定时间后 Token 必定过期，单位秒。默认 604800（7 天）。表单中 label 旁有 tooltip 说明。
- 两个字段均为非必填数字输入，后端会处理默认值
- 列表中以纯数字形式展示

---

## 三、数据模型

### 3.1 ClientVO（客户端视图对象）

```typescript
// 定义于 src/api/system/client/types.ts
interface ClientVO {
  id: string | number;           // 主键
  clientId: string;              // 客户端 ID（唯一标识，后端生成）
  clientKey: string;             // 客户端密钥标识
  clientSecret: string;          // 客户端密钥
  grantTypeList: string[];       // 授权类型列表（如 ["password", "social", "refresh_token"]）
  deviceType: string;            // 设备类型（pc / app / miniapp 等）
  accessPath?: string;           // 允许访问路径原始字符串
  accessPathList?: string[];     // 允许访问路径列表（前端按分隔符拆分或后端直接返回数组）
  ipWhitelist?: string;          // IP 白名单原始字符串
  ipWhitelistList?: string[];    // IP 白名单列表
  activeTimeout: number;         // Token 活跃超时时间（秒）
  timeout: number;               // Token 固定超时时间（秒）
  status: string;                // 状态（0正常/1停用）
}
```

### 3.2 ClientForm（客户端表单）

```typescript
// 定义于 src/api/system/client/types.ts
interface ClientForm extends BaseEntity {
  id?: string | number;          // 主键（新增时 undefined，编辑时有值）
  clientId?: string | number;    // 客户端 ID
  clientKey?: string;            // 客户端 key（编辑时禁用不可修改）
  clientSecret?: string;         // 客户端秘钥（编辑时禁用不可修改）
  grantTypeList?: string[];      // 授权类型列表
  deviceType?: string;           // 设备类型
  accessPath?: string;           // 允许访问路径
  accessPathList?: string[];     // 允许访问路径列表
  ipWhitelist?: string;          // IP 白名单
  ipWhitelistList?: string[];    // IP 白名单列表
  activeTimeout?: number;        // Token 活跃超时时间
  timeout?: number;              // Token 固定超时时间
  status?: string;               // 状态
}
```

继承自 `BaseEntity`：`createBy`, `createDept`, `createTime`, `updateBy`, `updateTime`

### 3.3 ClientQuery（客户端查询参数）

```typescript
// 定义于 src/api/system/client/types.ts
interface ClientQuery extends PageQuery {
  clientId?: string | number;    // 客户端 ID
  clientKey?: string;            // 客户端 key
  clientSecret?: string;         // 客户端秘钥
  grantType?: string;            // 授权类型（查询用，预留字段）
  deviceType?: string;           // 设备类型（查询用，预留字段）
  accessPath?: string;           // 访问路径（查询用，预留字段）
  ipWhitelist?: string;          // IP 白名单（查询用，预留字段）
  activeTimeout?: number;        // Token 活跃超时时间（查询用，预留字段）
  timeout?: number;              // Token 固定超时时间（查询用，预留字段）
  status?: string;               // 状态
}
```

继承自 `PageQuery`：`pageNum`, `pageSize`

**说明：** ClientQuery 包含多个预留查询字段（grantType、deviceType 等），当前前端搜索表单仅使用 clientKey、clientSecret、status 三个字段，其余字段为扩展预留。

---

## 四、权限控制

| 权限标识 | 控制范围 |
|----------|----------|
| `system:client:add` | 新增按钮的显示/隐藏（工具栏） |
| `system:client:edit` | 修改按钮的显示/隐藏（工具栏 + 行操作） |
| `system:client:remove` | 删除按钮的显示/隐藏（工具栏 + 行操作） |
| `system:client:export` | 导出按钮的显示/隐藏 |
| `system:client:query` | 菜单可见性（由后端菜单接口控制，前端不直接使用） |

权限通过 `v-hasPermi` 指令控制，如：

```html
<el-button v-hasPermi="['system:client:add']" @click="handleAdd">新增</el-button>
<el-button v-hasPermi="['system:client:edit']" :disabled="single" @click="handleUpdate()">修改</el-button>
<el-button v-hasPermi="['system:client:remove']" :disabled="multiple" @click="handleDelete()">删除</el-button>
<el-button v-hasPermi="['system:client:export']" @click="handleExport">导出</el-button>
```

**工具栏按钮状态逻辑：**
- 修改按钮：未选中任何记录或选中多条时禁用（`:disabled="single"` → `ids.length !== 1`）
- 删除按钮：未选中任何记录时禁用（`:disabled="multiple"` → `ids.length === 0`）

---

## 五、API 端点

| 方法 | 路径 | 用途 | 参数/请求体 |
|------|------|------|-------------|
| GET | `/system/client/list` | 分页查询客户端列表 | `ClientQuery` 查询参数 |
| GET | `/system/client/{id}` | 查询单个客户端详情 | `id` 主键 |
| POST | `/system/client` | 新增客户端 | `ClientForm` 请求体 |
| PUT | `/system/client` | 修改客户端 | `ClientForm` 请求体 |
| DELETE | `/system/client/{id}` | 删除客户端（支持批量，逗号分隔） | `id` 主键/ID列表 |
| PUT | `/system/client/changeStatus` | 切换客户端状态 | `{ clientId, status }` |
| POST | `/system/client/export` | 导出客户端 Excel | `ClientQuery` 查询参数（x-www-form-urlencoded） |

**API 函数映射（`src/api/system/client/index.ts`）：**

| 函数名 | HTTP 方法 | URL | 返回类型 |
|--------|----------|-----|----------|
| `listClient` | GET | `/system/client/list` | `AxiosPromise<PageResult<ClientVO>>` |
| `getClient` | GET | `/system/client/{id}` | `AxiosPromise<ClientVO>` |
| `addClient` | POST | `/system/client` | `AxiosPromise` |
| `updateClient` | PUT | `/system/client` | `AxiosPromise` |
| `delClient` | DELETE | `/system/client/{id}` | `AxiosPromise` |
| `changeStatus` | PUT | `/system/client/changeStatus` | `AxiosPromise` |

---

## 六、非功能性需求

### 6.1 性能

- 客户端列表查询 SHOULD 在 2 秒内返回并展示结果（正常数据量）
- 表单弹窗打开 SHOULD 无明显延迟（编辑时含一次 API 请求获取详情）
- 状态切换操作 SHOULD 在 1 秒内完成（含确认弹窗交互）

### 6.2 可用性

- 列表数据加载时 MUST 显示 loading 状态（`v-loading`）
- 增删改操作完成后 MUST 提供明确的成功/失败提示（`modal.msgSuccess`）
- 表单提交前 MUST 进行前端必填项校验（`ElFormRules`：clientKey、clientSecret、grantTypeList、deviceType）
- 删除操作前 MUST 弹出确认对话框（`modal.confirm`）
- 状态切换前 MUST 弹出确认对话框
- 搜索区域 MUST 支持折叠/展开（`showSearch` toggle）
- 输入框 Enter 键 MUST 触发搜索（`@keyup.enter="handleQuery"`）
- 编辑时 clientKey 和 clientSecret MUST 为禁用状态（不可修改），以 visual indication 告知用户
- 白名单路径和 IP 配置字段 MUST 提供 tooltip 帮助说明（格式说明）
- Token 超时字段 MUST 提供 tooltip 说明（默认值说明）
- 提交按钮 MUST 显示 loading 状态（`buttonLoading`），防止重复提交

### 6.3 安全性

- 所有操作按钮 MUST 受权限指令控制（`v-hasPermi`）
- clientKey 唯一性 MUST 由后端保证，前端仅展示错误提示
- 客户端 ID（clientId）MUST 由后端生成，前端不参与生成逻辑
- 输入内容 MUST 通过 Vue 模板自动转义（XSS 防护）

### 6.4 响应式布局

- 页面 MUST 使用标准 app-container 布局（`p-2 app-container`）
- 搜索面板和表格面板在窄屏下 SHOULD 保持良好的可用性
- 弹窗宽度固定 760px，在窄屏下 SHOULD 自动适配

---

## 七、与系统其他模块的关系

### 7.1 与认证模块的关系

- 登录接口（`/login`）的请求体中包含 `clientId` 和 `grantType` 字段，后端据此匹配客户端配置
- 每个 HTTP 请求通过 Axios 拦截器自动注入 `clientid` 请求头（`VITE_APP_CLIENT_ID` 环境变量）
- 客户端的授权类型（grantType）决定了该客户端支持的认证方式（密码/社交/短信等）

### 7.2 字典依赖

本模块依赖以下字典：

| 字典类型 | 字典名称 | 用途 |
|----------|----------|------|
| sys_normal_disable | 系统开关 | 客户端状态选项（正常/停用） |
| sys_grant_type | 授权类型 | 授权类型多选下拉选项 |
| sys_device_type | 设备类型 | 设备类型单选下拉选项 |

---

## 八、附录

### 8.1 与 v5 版本的差异

客户端管理模块为 RuoYi-Vue-Plus v6 新增模块，v5 中无对应功能。该模块配合后端 v6 的 OAuth2 多客户端认证架构设计。

### 8.2 关键设计决策

| 决策 | 说明 |
|------|------|
| clientKey / clientSecret 编辑时禁用 | 安全考虑：客户端凭证应在创建时确定，修改可能导致已有令牌失效。如需变更应删除后重建 |
| 授权类型多选 | 一个客户端可同时支持多种授权方式，例如 PC 端同时支持密码登录和刷新令牌 |
| Token 双超时策略 | activeTimeout（活跃超时）用于未操作自动过期，timeout（固定超时）用于强制过期。两者结合提供灵活的安全策略 |
| IP 白名单格式 | 支持精确 IP、通配符和 CIDR 三种格式，由后端 Sa-Token 框架解析。通配符如 `192.168.*.*` 匹配 B 类私有网络 |

---

**文档维护者：** RuoYi-Vue-Plus 开发团队
**对应计划文档：** `specs/019-client/plan.md`
**对应测试用例：** `specs/019-client/test-cases.md`
