# 009-通知公告 - 测试用例 (test-cases.md)

**模块编号：** 009
**模块名称：** 通知公告 (Notice Management)
**版本：** 6.0.0 (plus-ui)
**最后更新：** 2026-08-10
**对应规格：** [spec.md](./spec.md)
**对应方案：** [plan.md](./plan.md)

---

## 测试环境说明

| 项目 | 说明 |
|------|------|
| 测试类型 | UI 功能测试（手动 / 自动化） |
| 前置条件 | 用户已登录且拥有对应权限标识（若无特别说明，默认拥有全部通知公告管理权限） |
| 浏览器 | Chrome >= 87, Edge >= 88 |
| 分辨率 | 1920x1080（桌面端标准） |

---

## 一、公告列表页加载与展示

### TC-009-001：页面初始化加载公告列表

- **对应需求：** FR-009-001, FR-009-002, FR-009-004
- **Given** 管理员已登录，导航到 `/system/notice` 页面
- **When** 页面完成挂载（`onMounted`）
- **Then** 表格以 loading 状态开始，数据加载完成后显示分页的公告列表
- **And** 表格包含以下列：多选框、公告标题（溢出显示 tooltip）、公告类型（dict-tag）、状态（dict-tag）、创建者、创建时间、操作（详情/修改/删除按钮）
- **And** 分页组件显示总记录数，默认每页 10 条

### TC-009-002：搜索区域默认展开

- **对应需求：** FR-009-003
- **Given** 管理员导航到 `/system/notice` 页面
- **When** 页面加载完成
- **Then** 搜索区域（search-panel）默认展开，显示三个筛选字段：公告标题、操作人员、类型
- **And** 搜索和重置按钮可见

### TC-009-003：搜索区域折叠/展开

- **对应需求：** FR-009-003
- **Given** 搜索区域当前为展开状态
- **When** 点击搜索面板标题栏（panel-heading）
- **Then** 搜索面板折叠，筛选表单隐藏，面板增加 `is-collapsed` class
- **When** 再次点击标题栏
- **Then** 搜索面板重新展开

### TC-009-004：按标题搜索

- **对应需求：** FR-009-001
- **Given** 公告列表已加载
- **When** 在"公告标题"输入框输入关键词"系统升级"，按 Enter 键
- **Then** 表格刷新，仅显示标题包含"系统升级"的公告
- **And** 分页重置到第 1 页

### TC-009-005：按操作人员搜索

- **对应需求：** FR-009-001
- **Given** 公告列表已加载
- **When** 在"操作人员"输入框输入某用户名，点击"搜索"按钮
- **Then** 表格根据 `createByName` 筛选后刷新

### TC-009-006：按类型筛选

- **对应需求：** FR-009-001
- **Given** 公告列表已加载
- **When** 在"类型"下拉框中选择"通知"，点击"搜索"
- **Then** 表格仅显示类型为"通知"的公告（`noticeType='1'`）

### TC-009-007：组合条件搜索

- **对应需求：** FR-009-001
- **Given** 公告列表已加载
- **When** 同时填写标题关键词并选择类型，点击"搜索"
- **Then** 表格显示同时满足所有条件的公告列表
- **And** 分页重置到第 1 页

### TC-009-008：重置搜索条件

- **对应需求：** FR-009-003
- **Given** 搜索表单中已填写多个查询条件
- **When** 点击"重置"按钮
- **Then** 所有搜索条件恢复为初始值（空字符串/空选择）
- **And** 公告列表自动刷新，显示全部公告
- **And** 分页重置到第 1 页

### TC-009-009：分页切换

- **对应需求：** FR-009-002
- **Given** 公告列表有多页数据
- **When** 点击分页组件的第 2 页按钮，或修改每页条数为 20
- **Then** 表格数据更新为对应页码的数据
- **And** `queryParams.pageNum` 和 `queryParams.pageSize` 同步更新

### TC-009-010：表格列类型 Tag 正确渲染

- **对应需求：** FR-009-002
- **Given** 公告列表中存在类型为"通知"和"公告"的记录
- **When** 查看表格"公告类型"列
- **Then** "通知"类型记录显示对应 dict-tag（el-tag），值与 `sys_notice_type` 字典匹配
- **And** "公告"类型记录显示对应 dict-tag

### TC-009-011：表格列状态 Tag 正确渲染

- **对应需求：** FR-009-002
- **Given** 公告列表中存在状态为"正常"和"关闭"的记录
- **When** 查看表格"状态"列
- **Then** "正常"状态显示对应 dict-tag，值与 `sys_notice_status` 字典匹配
- **And** "关闭"状态显示对应 dict-tag

### TC-009-012：创建时间格式化

- **对应需求：** FR-009-002
- **Given** 公告列表已加载
- **When** 查看表格"创建时间"列
- **Then** 时间格式为 `{y}-{m}-{d}`（如 `2026-08-10`），通过 `parseTime` 函数格式化

---

## 二、公告新增

### TC-009-013：打开新增公告弹窗

- **对应需求：** FR-009-006, FR-009-009
- **Given** 管理员拥有 `system:notice:add` 权限
- **When** 点击工具栏"新增"按钮
- **Then** 打开标题为"添加公告"的 el-dialog 弹窗（宽度 780px）
- **And** 表单包含四个字段：公告标题（el-input）、公告类型（el-select，选项来自 `sys_notice_type` 字典）、状态（el-radio-group，选项来自 `sys_notice_status` 字典，默认选中"正常"）、内容（Editor 富文本编辑器, min-height 192px）
- **And** 表单初始数据为空（标题空、类型空、状态='0'、内容空）

### TC-009-014：新增公告必填校验

- **对应需求：** FR-009-007
- **Given** 新增公告弹窗已打开
- **When** 不填写公告标题和类型，直接点击"确定"
- **Then** "公告标题"输入框显示"公告标题不能为空"
- **And** "公告类型"选择器显示"公告类型不能为空"
- **And** 弹窗不关闭，不发送 API 请求

### TC-009-015：新增公告提交成功

- **对应需求：** FR-009-006, FR-009-008, FR-009-012
- **Given** 新增公告弹窗已打开，已填写标题、选择类型、设置状态、输入富文本内容
- **When** 点击"确定"按钮
- **Then** `noticeFormRef.validate` 通过校验
- **And** 调用 `addNotice(form.value)`（POST `/system/notice`）
- **And** 提交成功后显示 `modal.msgSuccess('操作成功')`
- **And** 弹窗关闭，表单重置为 `initFormData`
- **And** 公告列表自动刷新，新公告出现在列表中

### TC-009-016：新增弹窗关闭后表单重置

- **对应需求：** FR-009-008, NFR-009-005
- **Given** 新增公告弹窗已打开，已填写部分内容
- **When** 点击"取消"按钮或关闭弹窗
- **Then** 弹窗关闭
- **And** `handleDialogClosed` 触发 `reset()`，表单恢复到 `initFormData`
- **When** 再次点击"新增"打开弹窗
- **Then** 表单为空白初始状态，无上次残留数据

### TC-009-017：富文本编辑器图片上传

- **对应需求：** FR-009-022, FR-009-023
- **Given** 新增公告弹窗已打开
- **When** 在 Editor 中点击插入图片，选择一张 JPEG 图片（小于 5MB）
- **Then** 图片上传到 OSS（`POST /resource/oss/upload`）
- **And** 上传成功后图片显示在编辑器中
- **And** 图片的 src 属性为 OSS 真实 URL（编辑态），组件内部建立 `ossUrlToId` 映射

### TC-009-018：富文本编辑器视频上传

- **对应需求：** FR-009-022, FR-009-023
- **Given** 新增公告弹窗已打开
- **When** 在 Editor 中点击插入视频，选择 MP4 视频（小于 100MB）
- **Then** 视频上传到 OSS
- **And** 上传成功后视频显示在编辑器中

### TC-009-019：富文本编辑器图片格式校验

- **对应需求：** FR-009-023
- **Given** 新增公告弹窗已打开
- **When** 在 Editor 中点击插入图片，选择一个非 JPEG/PNG/SVG 格式的文件（如 BMP）
- **Then** 显示错误提示"图片格式错误!"
- **And** 图片不插入编辑器

### TC-009-020：富文本编辑器图片大小校验

- **对应需求：** FR-009-023
- **Given** 新增公告弹窗已打开
- **When** 在 Editor 中点击插入图片，选择一个超过 5MB 的图片
- **Then** 显示错误提示"上传图片大小不能超过 5 MB!"
- **And** 图片不插入编辑器

### TC-009-021：富文本编辑器视频格式校验

- **对应需求：** FR-009-023
- **Given** 新增公告弹窗已打开
- **When** 在 Editor 中点击插入视频，选择一个非 MP4/WebM/OGG 格式的文件
- **Then** 显示错误提示"视频格式错误, 请上传 mp4/webm/ogg 格式!"
- **And** 视频不插入编辑器

### TC-009-022：富文本 OSS 标记编码

- **对应需求：** FR-009-024
- **Given** 新增公告弹窗已打开，已在 Editor 中上传了一张图片（OSS URL 为 `https://oss.example.com/abc.jpg`）
- **When** 点击"确定"提交表单
- **Then** `form.noticeContent` 中图片 src 为 `oss://{ossId}` 标记（而非真实 URL）
- **And** 数据库中存储的是 `oss://{ossId}` 标记格式

---

## 三、公告修改

### TC-009-023：工具栏"修改"按钮打开编辑弹窗

- **对应需求：** FR-009-010, FR-009-011, FR-009-013
- **Given** 管理员拥有 `system:notice:edit` 权限，表格中选中了一条公告
- **When** 点击工具栏"修改"按钮
- **Then** 打开标题为"修改公告"的 el-dialog 弹窗
- **And** 表单回显该公告的当前信息（标题、类型、状态、富文本内容）
- **And** 富文本内容中的 `oss://{ossId}` 标记被解析为真实 OSS URL

### TC-009-024：操作列编辑按钮

- **对应需求：** FR-009-010
- **Given** 公告列表中某行数据显示了编辑图标按钮（el-tooltip "修改"）
- **When** 点击该按钮
- **Then** 同 TC-009-023，打开修改弹窗并回显公告信息

### TC-009-025：修改公告提交成功

- **对应需求：** FR-009-012, FR-009-013
- **Given** 修改公告弹窗已打开，已修改标题和内容
- **When** 点击"确定"按钮
- **Then** 调用 `updateNotice(form.value)`（PUT `/system/notice`）
- **And** 提交成功后显示"操作成功"消息提示
- **And** 弹窗关闭，表单重置
- **And** 公告列表自动刷新

### TC-009-026：未选中公告时修改按钮禁用

- **对应需求：** FR-009-016
- **Given** 公告列表页表格中未选中任何行，或选中了多行
- **When** 查看工具栏
- **Then** "修改"按钮处于 disabled 状态（`single` 计算属性为 false）

### TC-009-027：修改弹窗状态切换

- **对应需求：** FR-009-006
- **Given** 修改公告弹窗已打开，当前状态为"正常"（el-radio 选中 '0'）
- **When** 点击"关闭" radio（值 '1'）
- **Then** `form.status` 更新为 '1'
- **When** 提交后
- **Then** 列表中该公告状态显示为"关闭" tag

---

## 四、公告删除

### TC-009-028：删除单个公告

- **对应需求：** FR-009-014, FR-009-015, FR-009-017
- **Given** 管理员拥有 `system:notice:remove` 权限，表格中某公告行
- **When** 点击该行操作列的"删除"按钮
- **Then** 弹出确认对话框，显示"是否确认删除公告编号为\"XXX\"的数据项？"
- **When** 点击确认
- **Then** 调用 `delNotice(noticeId)`（DELETE `/system/notice/{noticeId}`）
- **And** 成功后显示"删除成功"消息提示
- **And** 公告列表刷新，被删除的公告不再显示

### TC-009-029：删除确认取消

- **对应需求：** FR-009-015, NFR-009-003
- **Given** 删除确认对话框已弹出
- **When** 点击"取消"按钮
- **Then** 对话框关闭，不发送删除请求，列表不变

### TC-009-030：批量删除公告

- **对应需求：** FR-009-014
- **Given** 管理员在表格中勾选了多条公告
- **When** 点击工具栏"删除"按钮
- **Then** 弹出确认对话框，显示所有被选中公告的 ID
- **When** 点击确认
- **Then** 批量调用 `delNotice(ids)`，删除成功后列表刷新

### TC-009-031：未选中公告时删除按钮禁用

- **对应需求：** FR-009-016
- **Given** 公告列表页表格中未选中任何行
- **When** 查看工具栏
- **Then** "删除"按钮处于 disabled 状态（`multiple` 计算属性为 true）

---

## 五、公告详情

### TC-009-032：打开公告详情弹窗

- **对应需求：** FR-009-018, FR-009-021
- **Given** 公告列表已加载
- **When** 点击某公告操作列的"详情"按钮（View 图标）
- **Then** 打开标题为"公告详情"的 el-dialog 弹窗（宽度 820px）
- **And** 弹窗显示公告标题（22px 粗体文字）
- **And** 显示 meta 信息行：类型（dict-tag）、状态（dict-tag）、创建者（文本）、创建时间（格式 `{y}-{m}-{d} {h}:{i}:{s}`）
- **And** 分隔线后显示渲染的富文本内容

### TC-009-033：详情页 OSS 内容解析

- **对应需求：** FR-009-019
- **Given** 某公告的 `noticeContent` 包含 `oss://abc123` 标记
- **When** 打开该公告的详情弹窗
- **Then** `resolveOssContent` 将 `oss://abc123` 替换为真实 OSS URL
- **And** 富文本中的图片以真实 URL 正常显示

### TC-009-034：详情页 XSS 安全过滤

- **对应需求：** FR-009-019, NFR-009-001
- **Given** 某公告的 `noticeContent` 包含恶意脚本 `<script>alert('xss')</script>` 或 `<img src=x onerror="alert(1)">`
- **When** 打开该公告的详情弹窗
- **Then** `sanitizeHtml` 过滤后 `<script>` 标签被移除，`onerror` 属性被移除
- **And** 内容安全渲染，不执行任何脚本

### TC-009-035：详情页空内容占位

- **对应需求：** FR-009-021
- **Given** 某公告的 `noticeContent` 为空字符串或 null
- **When** 打开该公告的详情弹窗
- **Then** 内容区域显示默认占位文本 `<p>暂无公告内容</p>`

### TC-009-036：通过路由参数打开详情

- **对应需求：** FR-009-020
- **Given** 用户导航到 `/system/notice?noticeId=123`
- **When** 页面加载，`watch route.query.noticeId` 检测到 `noticeId='123'`
- **Then** 自动调用 `getNotice('123')` 获取公告数据
- **And** 详情弹窗自动打开，展示公告 123 的完整信息

### TC-009-037：详情弹窗关闭后清理路由参数

- **对应需求：** FR-009-020
- **Given** 详情弹窗已通过路由参数 `?noticeId=123` 打开
- **When** 关闭详情弹窗
- **Then** `handleDetailDialogClosed` 触发，调用 `router.replace` 将 `noticeId` 参数设为 `undefined`
- **And** URL 变为 `/system/notice`（或其他已有 query 参数，但 noticeId 被移除）
- **And** `routeDetailSyncing` 标志位防止 watch 再次触发导致循环

### TC-009-038：详情弹窗关闭后重新打开

- **对应需求：** FR-009-018
- **Given** 公告详情弹窗已打开
- **When** 关闭弹窗，再点击另一公告的"详情"按钮
- **Then** 新弹窗打开，展示新公告的数据
- **And** `detailForm` 内容已更新为新公告的数据

---

## 六、实时推送

### TC-009-039：SSE 连接建立

- **对应需求：** FR-009-026
- **Given** 用户已登录，且 `VITE_APP_MESSAGE_ENABLED !== 'false'`，`VITE_APP_MESSAGE_TRANSPORT` 为 `sse`（或未设置）
- **When** 应用调用 `initPush()`
- **Then** SSE 连接建立，URL 为 `${VITE_APP_BASE_API}/resource/message?Authorization=Bearer <token>&clientid=<clientId>`
- **And** `useEventSource` 配置自动重连（5 次，间隔 5s）

### TC-009-040：WebSocket 连接建立

- **对应需求：** FR-009-026
- **Given** 用户已登录，`VITE_APP_MESSAGE_TRANSPORT` 设置为 `websocket`
- **When** 应用调用 `initPush()`
- **Then** WebSocket 连接建立
- **And** 心跳机制启动（10s 间隔发送 `ping`，2s pong 超时触发重连）

### TC-009-041：收到通知公告推送消息

- **对应需求：** FR-009-027
- **Given** 用户已登录，SSE 连接正常
- **When** 管理员发布一条新公告，后端通过推送通道发送消息（`type='notice'` 或 `source='notice'`）
- **Then** `handlePushMessage` 接收并解析消息
- **And** `resolveNoticeGroup` 返回 `'notice'`
- **And** `resolveNoticeTitle` 返回 `'通知公告消息'`
- **And** ElNotification 桌面通知弹出，标题为"通知公告消息"，内容为消息文本，持续 3 秒

### TC-009-042：推送消息写入消息 Store

- **对应需求：** FR-009-028
- **Given** 收到一条通知公告推送消息
- **When** `appendNotice` 执行
- **Then** `useNoticeStore().addNotice()` 被调用，传入 NoticeItem（含 messageId, title='通知公告消息', category='notice', type, source, message, content, data, read, timestamp, time）
- **And** 若相同 key（messageId 或 type:source:timestamp:message）已存在，更新该条记录；否则插入列表头部
- **And** `unreadCount` 计算属性自动更新

### TC-009-043：消息已读状态判断

- **对应需求：** FR-009-028
- **Given** 收到一条推送消息，messageId 为 `999`
- **When** `isMessageRead(userId, messageId)` 检查
- **Then** 若该消息已在 localStorage 记录为已读，`notice.read` 为 `true`
- **And** 若未记录，`notice.read` 为 `false`，增加未读计数

### TC-009-044：历史消息拉取

- **对应需求：** FR-009-029
- **Given** 用户已登录，消息推送功能已启用
- **When** 应用调用 `initMessageBox()`
- **Then** 请求 `getMessageBox()` GET 接口
- **And** 从 `data.noticeList` 中提取公告消息列表
- **And** 合并 `systemList` 和 `workflowList` 后统一调用 `useNoticeStore().setNotices()`

### TC-009-045：SSE 连接失败降级

- **对应需求：** NFR-009-006
- **Given** SSE 连接失败，已重试 5 次
- **When** 第 5 次重连失败
- **Then** `autoReconnect.onFailed` 回调触发，控制台输出警告
- **And** 不影响页面正常使用，公告 CRUD 功能仍正常

### TC-009-046：被踢出后推送恢复

- **对应需求：** NFR-009-006
- **Given** 用户被强制踢出（收到 `kicked` 消息），SSE 连接已关闭
- **When** 用户重新登录后页面可见
- **Then** `resumePushIfNeeded` 检测到 token 存在且页面可见
- **And** 重新调用 `initMessageBox()` 和 `initPush()`，恢复推送连接

---

## 七、权限控制

### TC-009-047：无新增权限时隐藏新增按钮

- **对应需求：** FR-009-009
- **Given** 当前用户没有 `system:notice:add` 权限
- **When** 查看公告列表页工具栏
- **Then** "新增"按钮不显示

### TC-009-048：无编辑权限时隐藏修改按钮

- **对应需求：** FR-009-013
- **Given** 当前用户没有 `system:notice:edit` 权限
- **When** 查看公告列表页工具栏和操作列
- **Then** 工具栏"修改"按钮不显示，操作列"修改"按钮不显示

### TC-009-049：无删除权限时隐藏删除按钮

- **对应需求：** FR-009-017
- **Given** 当前用户没有 `system:notice:remove` 权限
- **When** 查看公告列表页工具栏和操作列
- **Then** 工具栏"删除"按钮不显示，操作列"删除"按钮不显示

### TC-009-050：有全部权限时所有按钮可见

- **对应需求：** FR-009-009, FR-009-013, FR-009-017
- **Given** 当前用户拥有 `system:notice:add`、`system:notice:edit`、`system:notice:remove` 三项权限
- **When** 查看公告列表页
- **Then** "新增"、"修改"、"删除"按钮均可见（修改和删除按钮初始 disabled 直到选中行）

---

## 八、边界与异常场景

### TC-009-051：列表为空时的展示

- **对应需求：** FR-009-002
- **Given** 数据库中无任何公告数据
- **When** 页面加载
- **Then** 表格显示 "暂无数据"（Element Plus 默认空状态）
- **And** 分页组件不显示（`v-show="total > 0"`）

### TC-009-052：公告标题过长时的溢出处理

- **对应需求：** FR-009-002
- **Given** 某公告标题超长（超过表格列宽）
- **When** 查看列表表格
- **Then** 标题列显示省略号，鼠标悬停时显示完整标题（`show-overflow-tooltip="true"`）

### TC-009-053：富文本内容包含大量图片时的详情渲染

- **对应需求：** FR-009-019
- **Given** 某公告内容包含多张图片
- **When** 打开详情弹窗
- **Then** 所有 `oss://` 标记成功解析为真实 URL
- **And** 内容区最大高度限制为 60vh，超出部分可滚动
- **And** 图片正常显示

### TC-009-054：OSS 解析失败时的降级展示

- **对应需求：** NFR-009-002
- **Given** 某公告的 `noticeContent` 包含 `oss://invalid_id` 标记，但 `listByIds` 请求失败
- **When** 打开详情弹窗
- **Then** `resolveOssContent` catch 返回原 HTML
- **And** `oss://invalid_id` 标记保持原样，不显示为图片

### TC-009-055：网络中断时列表加载

- **对应需求：** 基础鲁棒性
- **Given** 网络连接中断
- **When** 页面加载或点击搜索
- **Then** Axios 全局错误拦截器捕获异常，显示错误提示
- **And** loading 状态正确结束，不会永久卡在 loading
