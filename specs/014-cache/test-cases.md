# 014-缓存监控 - 测试用例 (test-cases.md)

**模块编号：** 014
**模块名称：** 缓存监控 (Cache Monitor)
**版本：** 6.0.0 (plus-ui)
**最后更新：** 2026-08-10
**对应规格：** [spec.md](./spec.md)
**对应方案：** [plan.md](./plan.md)

---

## 测试环境说明

| 项目 | 说明 |
|------|------|
| 测试类型 | UI 功能测试（手动） |
| 前置条件 | 用户已登录且拥有 `monitor:cache:list` 权限标识；后端 Redis 服务正常运行 |
| 浏览器 | Chrome >= 87, Edge >= 88 |
| 分辨率 | 1920x1080（桌面端标准） |

---

## 一、页面初始化加载

### TC-014-001：页面正常加载并显示数据

- **对应需求：** FR-014-001, FR-014-006
- **Given** 管理员已登录，拥有 `monitor:cache:list` 权限
- **When** 导航到 `/monitor/cache` 页面
- **Then** 全局 loading 遮罩出现，显示文字"正在加载缓存监控数据，请稍候！"
- **And** 数据加载完成后 loading 遮罩关闭
- **And** 缓存概览卡片渲染，12 个基本信息字段全部显示
- **And** 命令统计卡片显示 ECharts 玫瑰饼图
- **And** 内存信息卡片显示 ECharts 仪表盘

### TC-014-002：页面加载时 API 失败处理

- **对应需求：** FR-014-001, FR-014-006
- **Given** 后端 Redis 服务不可用（GET `/monitor/cache` 返回 500）
- **When** 导航到 `/monitor/cache` 页面
- **Then** loading 遮罩出现后关闭
- **And** 页面不崩溃（try/finally 确保 loading 关闭）
- **And** 基本信息区域显示空白（`v-if="cache.info"` 条件不满足）
- **And** ECharts 图表不会初始化（数据为空时 disposeCharts 已调用但实例为 undefined）

### TC-014-003：页面挂载时注册 resize 监听

- **对应需求：** FR-014-004
- **Given** 页面已加载
- **When** 打开 DevTools Console，检查 `getEventListeners(window).resize`
- **Then** 存在 `handleResize` 事件监听器

### TC-014-004：页面卸载时清理资源

- **对应需求：** FR-014-005
- **Given** 缓存监控页面已加载
- **When** 导航到其他页面（组件 `onBeforeUnmount` 触发）
- **Then** `window.resize` 事件监听器被移除
- **And** ECharts 实例已调用 `dispose()`（`commandstatsInstance` 和 `usedmemoryInstance` 均为 undefined）

---

## 二、基本信息表格展示

### TC-014-005：Redis 版本正确显示

- **对应需求：** FR-014-001
- **Given** 缓存监控页面已加载，API 返回 `info.redis_version = "7.0.0"`
- **When** 查看基本信息区域第 1 行第 2 列
- **Then** 显示文本 `7.0.0`

### TC-014-006：运行模式显示为"单机"

- **对应需求：** FR-014-001
- **Given** 缓存监控页面已加载，API 返回 `info.redis_mode = "standalone"`
- **When** 查看基本信息区域第 1 行第 4 列
- **Then** 显示文本 `单机`

### TC-014-007：运行模式显示为"集群"

- **对应需求：** FR-014-001
- **Given** 缓存监控页面已加载，API 返回 `info.redis_mode = "cluster"`
- **When** 查看基本信息区域第 1 行第 4 列
- **Then** 显示文本 `集群`

### TC-014-008：端口正确显示

- **对应需求：** FR-014-001
- **Given** 缓存监控页面已加载，API 返回 `info.tcp_port = "6379"`
- **When** 查看基本信息区域第 1 行第 6 列
- **Then** 显示文本 `6379`

### TC-014-009：客户端数正确显示

- **对应需求：** FR-014-001
- **Given** 缓存监控页面已加载，API 返回 `info.connected_clients = "10"`
- **When** 查看基本信息区域第 1 行第 8 列
- **Then** 显示文本 `10`

### TC-014-010：运行时间正确显示

- **对应需求：** FR-014-001
- **Given** 缓存监控页面已加载，API 返回 `info.uptime_in_days = "30"`
- **When** 查看基本信息区域第 2 行第 2 列
- **Then** 显示文本 `30`

### TC-014-011：使用内存正确显示

- **对应需求：** FR-014-001
- **Given** 缓存监控页面已加载，API 返回 `info.used_memory_human = "100M"`
- **When** 查看基本信息区域第 2 行第 4 列
- **Then** 显示文本 `100M`

### TC-014-012：使用 CPU 保留两位小数

- **对应需求：** FR-014-001
- **Given** 缓存监控页面已加载，API 返回 `info.used_cpu_user_children = "0.5"`
- **When** 查看基本信息区域第 2 行第 6 列
- **Then** 显示文本 `0.50`（`parseFloat("0.5").toFixed(2)`）

### TC-014-013：CPU 值小数处理正确

- **对应需求：** FR-014-001
- **Given** 缓存监控页面已加载，API 返回 `info.used_cpu_user_children = "1.23456"`
- **When** 查看基本信息区域第 2 行第 6 列
- **Then** 显示文本 `1.23`（两位小数四舍五入）

### TC-014-014：内存配置正确显示

- **对应需求：** FR-014-001
- **Given** 缓存监控页面已加载，API 返回 `info.maxmemory_human = "1G"`
- **When** 查看基本信息区域第 2 行第 8 列
- **Then** 显示文本 `1G`

### TC-014-015：AOF 关闭状态显示"否"

- **对应需求：** FR-014-001
- **Given** 缓存监控页面已加载，API 返回 `info.aof_enabled = "0"`
- **When** 查看基本信息区域第 3 行第 2 列
- **Then** 显示文本 `否`

### TC-014-016：AOF 开启状态显示"是"

- **对应需求：** FR-014-001
- **Given** 缓存监控页面已加载，API 返回 `info.aof_enabled = "1"`
- **When** 查看基本信息区域第 3 行第 2 列
- **Then** 显示文本 `是`

### TC-014-017：RDB 状态正确显示

- **对应需求：** FR-014-001
- **Given** 缓存监控页面已加载，API 返回 `info.rdb_last_bgsave_status = "ok"`
- **When** 查看基本信息区域第 3 行第 4 列
- **Then** 显示文本 `ok`

### TC-014-018：Key 数量正确显示

- **对应需求：** FR-014-001
- **Given** 缓存监控页面已加载，API 返回 `dbSize = 1000`
- **When** 查看基本信息区域第 3 行第 6 列
- **Then** 显示文本 `1000`

### TC-014-019：网络入口/出口速率正确显示

- **对应需求：** FR-014-001
- **Given** 缓存监控页面已加载，API 返回 `info.instantaneous_input_kbps = "100"` 和 `info.instantaneous_output_kbps = "50"`
- **When** 查看基本信息区域第 3 行第 8 列
- **Then** 显示文本 `100kps/50kps`

### TC-014-020：info 为空时基本信息不渲染

- **对应需求：** FR-014-001
- **Given** 缓存监控页面已加载，API 返回 `data.info = {}` 或 `data.info` 为 undefined
- **When** 查看基本信息区域
- **Then** 所有数据单元格为空（`v-if="cache.info"` 条件不满足）

---

## 三、命令统计饼图

### TC-014-021：饼图类型为玫瑰图

- **对应需求：** FR-014-002
- **Given** 缓存监控页面已加载，API 返回非空 `commandStats` 数组
- **When** 页面渲染完成
- **Then** 命令统计区域显示一个 ECharts 饼图
- **And** 饼图使用 roseType: 'radius' 玫瑰图模式
- **And** 饼图主题为 "macarons"

### TC-014-022：饼图数据正确展示

- **对应需求：** FR-014-002
- **Given** API 返回 `commandStats = [{name: "get", value: "10000"}, {name: "set", value: "5000"}]`
- **When** 页面渲染完成
- **Then** 饼图显示 2 个扇区，分别标注 "get" 和 "set"
- **And** tooltip 显示格式 `命令 <br/>get : 10000 (66.67%)`

### TC-014-023：饼图空数据状态

- **对应需求：** FR-014-002
- **Given** API 返回 `commandStats = []`（空数组）
- **When** 页面渲染完成
- **Then** 饼图渲染为空图（ECharts 默认行为：无数据扇区）
- **And** 页面不崩溃

### TC-014-024：饼图动画效果

- **对应需求：** FR-014-002
- **Given** 缓存监控页面已加载
- **When** 页面渲染完成
- **Then** 饼图以 cubicInOut 缓动动画展开，持续时间约 1000ms

---

## 四、内存信息仪表盘

### TC-014-025：仪表盘正确展示内存值

- **对应需求：** FR-014-003
- **Given** 缓存监控页面已加载，API 返回 `info.used_memory_human = "100M"`
- **When** 页面渲染完成
- **Then** 仪表盘中心数字显示 `100M`
- **And** 仪表盘指针指向 `parseFloat("100M")` 对应的位置（即 100，在 0-1000 范围内）

### TC-014-026：仪表盘 tooltip 显示正确

- **对应需求：** FR-014-003
- **Given** 仪表盘已渲染，`used_memory_human = "100M"`
- **When** 鼠标悬停在仪表盘上
- **Then** tooltip 显示 `峰值 <br/>内存消耗 : 100M`

### TC-014-027：仪表盘数值范围

- **对应需求：** FR-014-003
- **Given** 仪表盘已渲染
- **When** 查看仪表盘刻度
- **Then** 最小值为 0，最大值为 1000

### TC-014-028：仪表盘主题

- **对应需求：** FR-014-003
- **Given** 缓存监控页面已加载
- **When** 页面渲染完成
- **Then** 仪表盘使用 "macarons" 主题

---

## 五、响应式图表

### TC-014-029：窗口 resize 后饼图自适应

- **对应需求：** FR-014-004
- **Given** 缓存监控页面已加载，饼图已渲染
- **When** 手动缩放浏览器窗口（宽度从 1920px 变为 1280px）
- **Then** 饼图自动调整大小以适应新的容器宽度
- **And** 仪表盘同样自适应调整

### TC-014-030：从移动端切换到桌面端

- **对应需求：** FR-014-004
- **Given** 页面在移动端视口（xs < 768px）加载，命令统计和内存信息卡片为全宽（col-xs-24）
- **When** 调整窗口到桌面端视口（lg >= 1200px）
- **Then** 命令统计和内存信息卡片变为各占一半宽度（col-lg-12）
- **And** 图表同步 resize 到新的容器尺寸

---

## 六、权限控制

### TC-014-031：有权限时正常访问

- **对应需求：** FR-014-007
- **Given** 当前登录用户拥有 `monitor:cache:list` 权限
- **When** 导航到 `/monitor/cache`
- **Then** 页面正常加载显示缓存监控内容

### TC-014-032：无权限时拒绝访问

- **对应需求：** FR-014-007
- **Given** 当前登录用户没有 `monitor:cache:list` 权限
- **When** 导航到 `/monitor/cache`
- **Then** 路由守卫拦截，无法进入该页面（重定向到 401 或无权限提示页）

---

## 七、边界情况

### TC-014-033：info 字段值为空字符串

- **对应需求：** FR-014-001
- **Given** API 返回 `info.redis_version = ""`（空字符串）
- **When** 查看基本信息区域 Redis 版本列
- **Then** 显示空字符串（不崩溃，不显示 undefined/null）

### TC-014-034：dbSize 为 0

- **对应需求：** FR-014-001
- **Given** API 返回 `dbSize = 0`
- **When** 查看基本信息区域 Key 数量列
- **Then** 显示 `0`

### TC-014-035：快速连续导航（图表防泄漏）

- **对应需求：** FR-014-005
- **Given** 缓存监控页面已加载
- **When** 快速切换到其他页面，再返回缓存监控页面，重复 5 次
- **Then** 每次返回时图表正确重新初始化
- **And** Chrome DevTools Memory Profiler 无 ECharts 实例累积

### TC-014-036：concurrent API 调用（重复进入页面）

- **对应需求：** FR-014-001
- **Given** 缓存监控页面已加载
- **When** 页面未卸载时再次触发 `getList()`（理论上不会发生，但测试防护）
- **Then** `disposeCharts()` 先销毁旧实例再创建新实例
- **And** 不会出现重复图表或闪烁
