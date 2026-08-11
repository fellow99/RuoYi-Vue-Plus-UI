# 011-登录日志 - 功能规格 (spec.md)

**模块编号：** 011
**模块名称：** 登录日志 (Login Log / Login Info)
**所属模块：** 系统监控 (Monitor)
**版本：** 6.0.0 (plus-ui)
**最后更新：** 2026-08-10

---

## 一、模块概述

### 1.1 定位

登录日志是 RuoYi-Vue-Plus-UI 系统监控模块的子模块，为管理员提供系统登录记录的查询、导出、清理和账号解锁功能。该模块采用纯查询模式 (query-only)，不提供新增和编辑操作。每条登录记录包含访问编号、用户名称、客户端标识、设备类型、IP 地址、登录地点、操作系统、浏览器、登录状态（成功/失败）、描述信息和登录时间。页面支持多条件筛选、分页排序、批量删除、全量清空、账号解锁和 Excel 导出。

v6 版本相比 v5 的核心变化：使用 Composition API (`<script setup>`) 重构组件，引入可复用 hooks (`useLoading`, `useTableSortQuery`, `useDateRangeQuery`, `useSearchReset`, `useSearchToggle`, `useTableSelection`) 替代选项式 API 的反复制代码，字典数据通过 `useDict` 延迟加载并按需缓存，样式方案从 Tailwind CSS 升级为 UnoCSS (Wind3)。

### 1.2 解决的问题

- 管理员需要追踪所有用户的登录行为，包括登录成功和失败的记录
- 需要按 IP 地址、用户名、登录状态、时间范围等维度筛选登录日志
- 登录失败次数过多的账号需要管理员手动解锁
- 历史登录日志需要定期清理（单个删除或全量清空）
- 登录日志数据需要导出为 Excel 文件供离线分析或归档
- 登录设备信息（操作系统、浏览器、设备类型）需要可读展示而非原始 User-Agent 字符串

### 1.3 范围

**包含：**
- 登录日志分页列表查询（支持 IP、用户名、状态、日期范围四维筛选）
- 登录状态展示（成功/失败，通过 `sys_common_status` 字典渲染 dict-tag）
- 设备类型展示（通过 `sys_device_type` 字典渲染 dict-tag）
- 浏览器和操作系统信息展示（后端已解析 User-Agent，前端直接展示）
- 表格多选 + 批量删除（二次确认）
- 全量清空登录日志（二次确认）
- 选中用户账号解锁（二次确认，支持批量用户名）
- Excel 导出（基于当前查询条件）
- 表格排序（按用户名、登录时间，默认按登录时间降序）
- 搜索区域折叠/展开切换

**不包含：**
- 新增/编辑登录记录（登录日志由后端自动记录，前端不提供新增/编辑入口）
- User-Agent 解析逻辑（由后端解析后返回 `os`、`browser`、`deviceType` 字段，前端仅展示）
- IP 地址归属地查询逻辑（`loginLocation` 由后端通过 IP 库解析后返回）

---

## 二、用户故事

### US-011-01：管理员查询登录日志
作为**管理员**，我可以在登录日志页面通过 IP 地址、用户名称、登录状态（成功/失败）、登录时间范围四个维度筛选日志，查看分页的登录记录表格，以便追踪系统登录行为。

### US-011-02：管理员识别登录成功与失败
作为**管理员**，我可以在登录日志列表中直观区分成功登录（绿色 tag）和失败登录（红色 tag），并通过描述信息查看失败原因（如"密码错误"、"用户不存在"等），以便发现异常登录行为。

### US-011-03：管理员查看登录设备信息
作为**管理员**，我可以在列表中查看每次登录的设备类型（PC/移动端）、操作系统和浏览器信息，以便了解用户登录环境分布。

### US-011-04：管理员删除登录日志
作为**管理员**，我可以选中一条或多条登录日志后批量删除，或通过"清空"按钮删除全部历史日志，删除前需二次确认，以便释放数据库存储空间。

### US-011-05：管理员解锁账号
作为**管理员**，当某用户因多次登录失败被系统锁定后，我可以选中该用户的登录记录并点击"解锁"按钮，经二次确认后解除该用户的登录锁定状态。

### US-011-06：管理员导出登录日志
作为**管理员**，我可以点击"导出"按钮，将当前查询条件下的登录日志数据导出为 Excel 文件（`.xlsx`），以便离线分析或归档。

---

## 三、功能需求

### 3.1 登录日志列表与查询

| 编号 | 需求描述 | 来源文件 |
|------|---------|---------|
| FR-011-001 | 系统 MUST 在搜索区域提供四个筛选条件：登录地址（el-input, `ipaddr`，支持 Enter 键触发搜索）、用户名称（el-input, `userName`，支持 Enter 键触发搜索）、状态（el-select, `status`，选项来自 `sys_common_status` 字典）、登录时间（el-date-picker daterange，默认时间范围为当天 00:00:00 至 23:59:59） | `index.vue` 13-40 行 |
| FR-011-002 | 系统 MUST 以分页表格展示登录日志列表，包含多选框、访问编号、用户名称（溢出 tooltip，可排序）、客户端、设备类型（dict-tag, `sys_device_type` 字典）、地址、登录地点、操作系统、浏览器、登录状态（dict-tag, `sys_common_status` 字典）、描述（溢出 tooltip）、访问时间（可排序，格式化显示） | `index.vue` 95-143 行 |
| FR-011-003 | 系统 MUST 在搜索区域支持折叠/展开切换，搜索重置后自动触发查询并回到第 1 页 | `index.vue` useSearchToggle, useSearchReset |
| FR-011-004 | 系统 MUST 在页面加载（`onMounted`）时自动获取登录日志列表，默认按登录时间降序排列 | `index.vue` 266-268 行 |
| FR-011-005 | 权限标识：列表查看无独立权限标识，所有拥有菜单访问权限的用户均可查看列表 | `router/index.ts` LoginInfo 路由 |
| FR-011-006 | 系统 MUST 支持按用户名称和登录时间排序，默认排序字段为 `loginTime`，默认降序 | `index.vue` 100, 208-213 行 |

### 3.2 登录状态展示

| 编号 | 需求描述 | 来源文件 |
|------|---------|---------|
| FR-011-007 | 系统 MUST 通过 `sys_common_status` 字典渲染登录状态列（dict-tag），将后端返回的 `status` 字段值映射为可读的中文标签（"成功"/"失败"）和对应颜色的 el-tag | `index.vue` 125-129 行 |
| FR-011-008 | 系统 MUST 在状态下拉筛选中使用 `sys_common_status` 字典选项，支持清空选择以查询全部状态 | `index.vue` 25-28 行 |

### 3.3 设备信息展示

| 编号 | 需求描述 | 来源文件 |
|------|---------|---------|
| FR-011-009 | 系统 MUST 通过 `sys_device_type` 字典渲染设备类型列（dict-tag），将后端返回的 `deviceType` 字段值映射为可读标签 | `index.vue` 116-120 行 |
| FR-011-010 | 系统 MUST 在列表中直接展示后端返回的 `os` 字段（操作系统名称 + 版本）和 `browser` 字段（浏览器名称 + 版本），文本过长时通过 tooltip 展示完整内容 | `index.vue` 123-124 行 |

### 3.4 日志删除

| 编号 | 需求描述 | 来源文件 |
|------|---------|---------|
| FR-011-011 | 系统 MUST 支持多选登录日志后批量删除（通过操作列或工具栏"删除"按钮），删除前弹出确认对话框显示被删除的访问编号 | `index.vue` 234-240 行 |
| FR-011-012 | 系统 MUST 支持"清空"按钮一键删除所有登录日志，删除前弹出确认对话框 | `index.vue` 242-246 行 |
| FR-011-013 | 删除按钮和清空按钮 MUST 受 `monitor:logininfo:remove` 权限标识控制 | `index.vue` 59, 68 行 v-hasPermi |
| FR-011-014 | 未选中任何行时删除按钮 MUST 处于 disabled 状态（由 `useTableSelection` 的 `multiple` 计算属性控制） | `index.vue` 63 行 `:disabled="multiple"` |

### 3.5 账号解锁

| 编号 | 需求描述 | 来源文件 |
|------|---------|---------|
| FR-011-015 | 系统 MUST 支持选中登录日志后点击"解锁"按钮，将被选中记录对应的用户名传递给后端解锁接口，解锁前弹出确认对话框 | `index.vue` 249-253 行 |
| FR-011-016 | 解锁按钮 MUST 受 `monitor:logininfo:unlock` 权限标识控制 | `index.vue` 72 行 v-hasPermi |
| FR-011-017 | 解锁按钮 MUST 在未选中任何行时处于 disabled 状态（由 `useTableSelection` 的 `single` 计算属性控制） | `index.vue` 76 行 `:disabled="single"` |
| FR-011-018 | 系统 MUST 调用 `unlockLoginInfo(userName)`（GET `/monitor/loginInfo/unlock/{userName}`），支持传入单个用户名或用户名数组 | `api/loginInfo/index.ts` 24-29 行 |

### 3.6 日志导出

| 编号 | 需求描述 | 来源文件 |
|------|---------|---------|
| FR-011-019 | 系统 MUST 支持点击"导出"按钮将当前查询条件下的登录日志数据导出为 Excel 文件（`logininfo_{timestamp}.xlsx`） | `index.vue` 256-264 行 |
| FR-011-020 | 导出功能 MUST 通过 `requestDownload` 工具函数实现，请求 `monitor/loginInfo/export` 端点，携带当前 `queryParams` 作为请求参数 | `index.vue` 257-263 行 |
| FR-011-021 | 导出按钮 MUST 受 `monitor:logininfo:export` 权限标识控制 | `index.vue` 82 行 v-hasPermi |

---

## 四、关键实体

| 实体 | 说明 | 关键属性 | 对应类型 |
|------|------|---------|---------|
| LoginInfoVO | 登录日志视图对象（列表返回） | infoId, tenantId, userName, status, ipaddr, loginLocation, browser, os, clientKey, deviceType, msg, loginTime | `api/monitor/loginInfo/types.ts` LoginInfoVO（注：`clientKey` 和 `deviceType` 在类型定义中暂缺，运行时由后端返回） |
| LoginInfoQuery | 登录日志查询参数 | pageNum, pageSize, ipaddr, userName, status, orderByColumn, isAsc | `api/monitor/loginInfo/types.ts` LoginInfoQuery（继承 PageQuery） |
| PageQuery | 基础分页参数（全局类型） | pageNum: number, pageSize: number | `types/global.d.ts` PageQuery |
| PageResult\<T\> | 分页返回结果（全局类型） | rows: T[], total: number | `api/types.ts` PageResult |

### 字典依赖

| 字典键 | 用途 | 数据格式 |
|--------|------|---------|
| `sys_common_status` | 登录状态下拉选项和 Tag 渲染 | `{ label, value }` — `'0'`=成功, `'1'`=失败 |
| `sys_device_type` | 设备类型 Tag 渲染 | `{ label, value }` — 如 `'pc'`=电脑, `'mobile'`=移动端 |

### API 端点

| 函数 | 方法 | 端点 | 实现需求 |
|------|------|------|---------|
| `list(query)` | GET | `/monitor/loginInfo/list` | FR-011-001~006 |
| `delLoginInfo(infoId)` | DELETE | `/monitor/loginInfo/{infoId}` | FR-011-011~014 |
| `cleanLoginInfo()` | DELETE | `/monitor/loginInfo/clean` | FR-011-012~013 |
| `unlockLoginInfo(userName)` | GET | `/monitor/loginInfo/unlock/{userName}` | FR-011-015~018 |
| 导出 (内联 `requestDownload`) | GET (blob) | `/monitor/loginInfo/export` | FR-011-019~021 |

---

## 五、验收场景

### 场景 5.1：按状态筛选登录日志
- **Given** 管理员已登录，导航到登录日志页面
- **When** 在状态下拉框中选择"失败"，点击"搜索"
- **Then** 表格仅显示登录失败的记录（status='1'），状态列显示红色"失败" tag
- **And** 分页重置到第 1 页

### 场景 5.2：按 IP 地址搜索
- **Given** 登录日志页面已加载
- **When** 在"登录地址"输入框输入 IP "192.168.1.100"，按 Enter 键
- **Then** 表格刷新，仅显示来自该 IP 的登录记录

### 场景 5.3：按时间范围筛选
- **Given** 登录日志页面已加载
- **When** 选择日期范围 2026-08-01 至 2026-08-10，点击"搜索"
- **Then** 表格仅显示该时间段内的登录记录

### 场景 5.4：组合条件查询
- **Given** 登录日志页面已加载
- **When** 同时输入用户名称"admin"、选择状态"成功"、选择日期范围，点击"搜索"
- **Then** 表格显示同时满足所有条件的登录日志

### 场景 5.5：重置搜索条件
- **Given** 搜索表单中已填写多个查询条件
- **When** 点击"重置"按钮
- **Then** 所有搜索条件恢复为初始值（空字符串、空选择、日期范围清空），列表自动刷新显示全部日志

### 场景 5.6：删除单条登录日志
- **Given** 管理员拥有 `monitor:logininfo:remove` 权限，登录日志列表已加载
- **When** 勾选一条记录，点击"删除"按钮
- **Then** 弹出确认对话框，显示"是否确认删除访问编号为'XXX'的数据项？"
- **When** 点击确认
- **Then** 该记录被删除，列表刷新，显示"删除成功"提示

### 场景 5.7：批量删除登录日志
- **Given** 管理员勾选了多条登录日志
- **When** 点击"删除"按钮并确认
- **Then** 所有选中的记录被删除

### 场景 5.8：清空全部登录日志
- **Given** 管理员拥有删除权限
- **When** 点击"清空"按钮并确认
- **Then** 所有登录日志被清空，列表显示空状态

### 场景 5.9：删除确认取消
- **Given** 删除确认对话框已弹出
- **When** 点击"取消"
- **Then** 对话框关闭，不发送删除请求，列表不变

### 场景 5.10：解锁用户账号
- **Given** 管理员拥有 `monitor:logininfo:unlock` 权限，某用户（如"zhangsan"）因登录失败被锁定
- **When** 在列表中选中该用户的一条登录日志，点击"解锁"按钮
- **Then** 弹出确认对话框，显示"是否确认解锁用户'zhangsan'数据项？"
- **When** 点击确认
- **Then** 调用解锁接口，成功后显示"用户 zhangsan 解锁成功"提示

### 场景 5.11：批量解锁用户
- **Given** 管理员选中了多个用户（如 "zhangsan" 和 "lisi"）的登录日志
- **When** 点击"解锁"按钮并确认
- **Then** 调用解锁接口传入用户名数组 `['zhangsan', 'lisi']`，成功后显示"用户 zhangsan,lisi 解锁成功"提示

### 场景 5.12：导出登录日志
- **Given** 管理员拥有 `monitor:logininfo:export` 权限，已应用某些查询条件
- **When** 点击"导出"按钮
- **Then** 触发文件下载，文件名为 `logininfo_{timestamp}.xlsx`，内容为当前查询条件下的登录日志数据

### 场景 5.13：表格排序
- **Given** 登录日志列表已加载
- **When** 点击"用户名称"列头
- **Then** 表格按用户名称升序排列
- **When** 再次点击
- **Then** 表格按用户名称降序排列
- **When** 点击"访问时间"列头
- **Then** 表格按登录时间排序，默认行为为降序

### 场景 5.14：登录状态 Tag 正确渲染
- **Given** 登录日志列表中存在成功和失败的记录
- **When** 查看表格"登录状态"列
- **Then** 状态为 '0' 的记录显示"成功" dict-tag（绿色主题），状态为 '1' 的记录显示"失败" dict-tag（红色主题）

### 场景 5.15：设备类型 Tag 正确渲染
- **Given** 登录日志列表中存在不同设备类型的记录
- **When** 查看表格"设备类型"列
- **Then** 每种设备类型显示对应的 dict-tag，值与 `sys_device_type` 字典匹配

---

## 六、非功能需求

| 编号 | 需求描述 |
|------|---------|
| NFR-011-001 | 所有删除和清空操作 MUST 在发送请求前弹出 `modal.confirm` 确认对话框 |
| NFR-011-002 | 页面 MUST 使用 `useLoading` 组合式函数管理 loading 状态，防止并发请求导致的状态不一致 |
| NFR-011-003 | 搜索重置 MUST 通过 `useSearchReset` hook 实现，重置后自动触发查询并回到第 1 页 |
| NFR-011-004 | 日期范围选择 MUST 通过 `useDateRangeQuery` hook 管理，将 dateRange 映射为 `params.beginTime` 和 `params.endTime`，重置时清空日期范围 |
| NFR-011-005 | 表格排序 MUST 通过 `useTableSortQuery` hook 管理，仅在 `orderByColumn` 有值时附加排序参数，切换排序列时使用 `tableRef.clearSort()` 清除其他列排序 |
| NFR-011-006 | 表格多选状态 MUST 通过 `useTableSelection` hook 管理，通过 `single` 和 `multiple` 计算属性控制工具栏按钮 disabled 状态 |
| NFR-011-007 | 所有操作按钮 MUST 通过 `v-hasPermi` 指令控制可见性，权限标识与后端 Shiro 注解一致 |

---

## 七、依赖

| 依赖模块 | 编号 | 关联关系 | 说明 |
|---------|------|---------|------|
| 字典管理 | 007-dict | 多对一 | `useDict('sys_common_status', 'sys_device_type')` 获取登录状态和设备类型字典 |
| 用户管理 | 002-user | 多对一 | 解锁操作通过用户名解除用户登录锁定状态 |
| 权限工具 | - | 指令依赖 | `v-hasPermi` 指令控制删除、清空、解锁、导出按钮可见性 |
| 请求工具 | - | 工具依赖 | `requestDownload` 实现 Excel 文件导出下载 |
| 弹窗插件 | - | 工具依赖 | `modal.confirm()` 二次确认 + `modal.msgSuccess()` 操作提示 |

---

## 八、待澄清事项

- [NEEDS CLARIFICATION] FR-011-017: `useTableSelection` 的 `single` 计算属性在登录日志页面用于控制解锁按钮的 disabled 状态（`:disabled="single"`）。当前语义下 `single` 在某些 hook 实现中表示"恰好选中一项"，但在本页用于 disable 状态，需与 hook 实现对齐确认预期行为。
- [NEEDS CLARIFICATION] FR-011-020: 导出功能通过 `requestDownload` 以 GET blob 方式请求，若查询条件过多导致 URL 过长，可能需要评估切换为 POST 方式导出。
- [NEEDS CLARIFICATION] FR-011-010: 操作系统和浏览器字段（`os`、`browser`）由后端 User-Agent 解析库（如 uap-java）生成，若后端解析库版本升级导致字段格式变化，前端需同步调整展示逻辑。
