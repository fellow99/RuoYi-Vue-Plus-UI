# 012-online — 功能规格 (Feature Specification)

**模块编号：** 012
**模块名称：** 在线用户 (Online User)
**所属分组：** 系统监控 (Monitor)
**版本：** 6.0.0 (plus-ui)
**创建日期：** 2026-08-10

---

## 一、功能概述 (Overview)

在线用户模块提供对当前已登录系统用户会话的实时监控与管理能力。管理员可以查看所有活跃会话的详细信息，按条件检索特定用户，并对异常会话执行强制下线（forceLogout）操作。

### 1.1 核心功能 (Core Features)

- **在线用户列表 (Online User List)**：分页展示当前所有在线用户会话
- **多条件检索 (Filtered Search)**：按登录账号 (userName) 或登录 IP 地址 (ipaddr) 模糊查询
- **强制踢出 (Force Logout)**：管理员对指定会话执行强退，用户立即下线
- **会话详情展示 (Session Details)**：展示会话编号、客户端标识、设备类型、所属部门、登录地点、操作系统、浏览器、登录时间

### 1.2 业务规则 (Business Rules)

1. **会话存储**：在线用户会话数据由后端基于 Redis 管理，使用 Sa-Token 框架
2. **权限控制**：列表查询需要 `monitor:online:list` 权限；强制踢出需要 `monitor:online:forceLogout` 权限
3. **二次确认**：强制踢出操作前 must 弹出确认对话框，防止误操作
4. **操作审计**：强制踢出操作由后端记录操作日志

---

## 二、用户场景 (User Scenarios)

### 场景 1 — 查询在线用户列表 (Priority: P1)

作为系统管理员，我需要查看当前所有在线用户，以便掌握系统实时使用情况。

**验收场景 (Acceptance Scenarios)：**

| # | Given | When | Then |
|---|-------|------|------|
| 1 | 已登录且有 `monitor:online:list` 权限 | 进入在线用户页面 | 自动加载并展示当前所有在线用户，含分页信息 |
| 2 | 页面已加载在线用户数据 | 输入用户名 "admin" 并点击搜索 | 列表仅显示用户名匹配 "admin" 的记录 |
| 3 | 页面已加载在线用户数据 | 输入 IP "192.168" 并点击搜索 | 列表仅显示 IP 匹配 "192.168" 的记录 |
| 4 | 已执行搜索，条件未清空 | 点击重置按钮 | 查询条件清空，列表恢复为全部在线用户 |

---

### 场景 2 — 强制踢出用户 (Priority: P2)

作为系统管理员，我需要强制指定用户下线，以应对安全事件或异常会话。

**验收场景 (Acceptance Scenarios)：**

| # | Given | When | Then |
|---|-------|------|------|
| 1 | 在线用户列表已加载，当前用户有 `monitor:online:forceLogout` 权限 | 点击某用户的"强退"按钮 | 弹出确认对话框："是否确认强退名称为'xxx'的用户?" |
| 2 | 确认对话框已弹出 | 点击确认 | 调用 forceLogout API，用户被踢出下线，列表自动刷新，提示"删除成功" |
| 3 | 确认对话框已弹出 | 点击取消 | 对话框关闭，不执行任何操作 |

---

### 场景 3 — 会话详情展示 (Priority: P1)

作为系统管理员，我需要查看每个在线会话的详细信息以进行审计。

**验收场景 (Acceptance Scenarios)：**

| # | Given | When | Then |
|---|-------|------|------|
| 1 | 在线用户列表已加载 | 查看列表行 | 每行显示：序号、会话编号(tokenId)、登录名称(userName)、客户端(clientKey)、设备类型(deviceType)、所属部门(deptName)、主机IP(ipaddr)、登录地点(loginLocation)、操作系统(os)、浏览器(browser)、登录时间(loginTime) |
| 2 | 列表中有不同设备类型的用户 | 查看设备类型列 | 通过 dict-tag 组件渲染 sys_device_type 字典值（如 PC端、移动端、微信） |
| 3 | 列表中有登录时间 | 查看登录时间列 | 时间以 parseTime() 格式化后的可读格式展示 |

---

## 三、功能需求 (Functional Requirements)

| ID | 需求描述 | 优先级 |
|----|---------|--------|
| FR-001 | 系统 MUST 支持分页查询在线用户列表，每页默认 10 条 | P1 |
| FR-002 | 系统 MUST 支持按登录账号 (userName) 模糊查询 | P2 |
| FR-003 | 系统 MUST 支持按登录 IP 地址 (ipaddr) 模糊查询 | P2 |
| FR-004 | 系统 MUST 展示会话编号、登录名称、客户端、设备类型、所属部门、主机IP、登录地点、操作系统、浏览器、登录时间共 11 列 | P1 |
| FR-005 | 系统 MUST 支持通过 tokenId 强制踢出指定会话 | P1 |
| FR-006 | 系统 MUST 在强制踢出前弹出二次确认对话框 | P2 |
| FR-007 | 强制踢出成功后 MUST 自动刷新列表并显示成功提示 | P2 |
| FR-008 | 强退按钮 MUST 受 `v-hasPermi` 指令控制，仅 `monitor:online:forceLogout` 权限用户可见 | P1 |
| FR-009 | 搜索支持回车键 (Enter) 快捷触发查询 | P3 |
| FR-010 | 设备类型列 MUST 通过 `sys_device_type` 字典渲染 (dict-tag) | P2 |

---

## 四、关键实体 (Key Entities)

### OnlineVO — 在线用户视图对象

| 字段 | 类型 | 说明 |
|------|------|------|
| tokenId | string | 会话编号（主键，由 Sa-Token 生成） |
| userName | string | 登录账号 |
| deptName | string | 所属部门 |
| clientKey | string | 客户端标识 |
| deviceType | string | 设备类型 (pc / app / wx) |
| ipaddr | string | 登录 IP 地址 |
| loginLocation | string | 登录地点（IP 归属地解析） |
| browser | string | 浏览器类型与版本 |
| os | string | 操作系统 |
| loginTime | number | 登录时间（Unix 时间戳，毫秒） |

### OnlineQuery — 查询参数

| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| pageNum | number | 1 | 页码 |
| pageSize | number | 10 | 每页条数 |
| ipaddr | string | '' | IP 地址（模糊查询） |
| userName | string | '' | 用户名称（模糊查询） |

---

## 五、成功标准 (Success Criteria)

| ID | 标准 | 衡量方式 |
|----|------|---------|
| SC-001 | 在线用户列表在页面加载后 2 秒内渲染完成 | 首屏加载时间 |
| SC-002 | 搜索查询响应时间 < 3 秒 | API 调用耗时 |
| SC-003 | 强制踢出操作从点击确认到列表刷新 < 2 秒 | 端到端耗时 |
| SC-004 | 分页切换无需重新请求，客户端即时响应 | 无额外网络请求 |
