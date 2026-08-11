# 014-缓存监控 - 功能规格 (spec.md)

**模块编号：** 014
**模块名称：** 缓存监控 (Cache Monitor)
**所属模块：** 系统监控 (Monitor)
**归属菜单：** 系统监控 -> 缓存监控
**版本：** 6.0.0 (plus-ui)
**最后更新：** 2026-08-10

---

## 一、模块概述

### 1.1 定位

缓存监控模块是 RuoYi-Vue-Plus-UI 系统监控子模块，为运维人员提供 Redis 缓存运行状态的实时可视化监控界面。通过单一数据接口获取 Redis INFO 命令的全部输出，前端将其解析并展示为基本信息表、命令统计饼图、内存消耗仪表盘三个区域。

v6 版本相比 v5 简化了页面结构：移除了缓存键值浏览和缓存清理功能（这些功能在 v6 后端中已通过独立管理端口或 SBA 面板替代），前端仅保留只读监控仪表盘。页面使用 UnoCSS 原子类 + Element Plus 卡片组件构建，ECharts 展示两种图表。

### 1.2 解决的问题

- 运维人员需要快速了解 Redis 服务器版本、运行模式（单机/集群）、端口、客户端连接数
- 需要监控 Redis 运行时长、内存占用、CPU 消耗、最大内存配置
- 需要查看 AOF 持久化是否开启、RDB 快照是否成功
- 需要了解当前缓存 Key 总数和网络 I/O 吞吐
- 需要通过可视图表直观了解哪些 Redis 命令被频繁调用、内存消耗趋势

### 1.3 范围

**包含：**
- Redis 基本信息表格展示（12 个字段：版本、运行模式、端口、客户端数、运行天数、使用内存、使用 CPU、内存配置、AOF、RDB、Key 数量、网络 I/O）
- 命令统计玫瑰饼图 (RoseType Pie Chart)
- 内存消耗仪表盘 (Gauge Chart)
- 页面窗口 resize 时图表自适应重绘
- 组件卸载时图表实例 dispose 清理

**不包含：**
- 缓存键名列表查询、缓存值查看（v5 有此功能，v6 移除）
- 缓存清理操作（v5 有此功能，v6 移除）
- Redis 服务端启停控制
- 历史数据趋势图

---

## 二、用户故事

### US-014-01：运维人员查看 Redis 运行概览
作为**运维人员**，我可以打开缓存监控页面一次性看到 Redis 服务器的全部关键指标，包括版本、模式、端口、客户端数、运行时长、内存/CPU、持久化状态、Key 总量和网络吞吐，以便快速评估 Redis 健康状态。

### US-014-02：运维人员分析命令调用分布
作为**运维人员**，我可以查看命令统计玫瑰饼图，直观了解各 Redis 命令（GET、SET、HGET 等）的调用占比，以便识别热点命令和优化方向。

### US-014-03：运维人员监控内存消耗
作为**运维人员**，我可以查看内存消耗仪表盘，直观看到当前内存占用与峰值的关系，以便判断是否需要扩容或清理。

---

## 三、功能需求

### FR-014-001：Redis 基本信息展示
系统 MUST 以表格形式展示以下 Redis 基本信息字段：

| 字段 | 数据来源 | 显示格式 |
|------|---------|---------|
| Redis 版本 | `info.redis_version` | 原始字符串 (如 7.0.0) |
| 运行模式 | `info.redis_mode` | `standalone` -> "单机"，其他 -> "集群" |
| 端口 | `info.tcp_port` | 原始数字 |
| 客户端数 | `info.connected_clients` | 原始数字 |
| 运行时间(天) | `info.uptime_in_days` | 原始数字 |
| 使用内存 | `info.used_memory_human` | 原始字符串 (如 100M) |
| 使用 CPU | `info.used_cpu_user_children` | 保留两位小数 (`parseFloat().toFixed(2)`) |
| 内存配置 | `info.maxmemory_human` | 原始字符串 |
| AOF 是否开启 | `info.aof_enabled` | `'0'` -> "否"，其他 -> "是" |
| RDB 是否成功 | `info.rdb_last_bgsave_status` | 原始字符串 |
| Key 数量 | `dbSize` | 原始数字 |
| 网络入口/出口 | `info.instantaneous_input_kbps` / `info.instantaneous_output_kbps` | `{input}kps/{output}kps` |

### FR-014-002：命令统计玫瑰饼图
系统 MUST 使用 ECharts 渲染一张玫瑰饼图 (roseType: 'radius')，数据源为 `commandStats` 数组。每个数据项包含 `name`（命令名）和 `value`（调用次数）。使用 "macarons" 主题。

### FR-014-003：内存消耗仪表盘
系统 MUST 使用 ECharts 渲染一张仪表盘 (type: 'gauge')，显示当前内存消耗，范围为 0-1000。表盘中心数字显示 `used_memory_human` 值。使用 "macarons" 主题。

### FR-014-004：响应式图表
系统 MUST 监听 `window.resize` 事件，在窗口尺寸变化时调用图表实例的 `resize()` 方法保持图表大小同步。

### FR-014-005：图表生命周期管理
系统 MUST 在组件卸载时 (`onBeforeUnmount`) 移除 resize 监听器并 dispose 所有图表实例，防止内存泄漏。

### FR-014-006：数据加载反馈
系统 MUST 在数据请求期间通过 `modal.loading()` 显示加载提示（"正在加载缓存监控数据，请稍候！"），请求完成或失败后通过 `modal.closeLoading()` 关闭。

### FR-014-007：权限控制
系统 MUST 使用 `monitor:cache:list` 权限标识控制页面路由访问。

---

## 四、数据模型

### 4.1 CacheVO（缓存视图对象）

```typescript
// src/api/monitor/cache/types.ts
export interface CacheVO {
  commandStats: Array<{ name: string; value: string }>;
  dbSize: number;
  info: { [key: string]: string };
}
```

### 4.2 info 对象中的关键字段

| 字段名 | 类型 | 说明 |
|--------|------|------|
| `redis_version` | string | Redis 版本号 |
| `redis_mode` | string | 运行模式 (standalone / cluster) |
| `tcp_port` | string | TCP 监听端口 |
| `connected_clients` | string | 已连接客户端数 |
| `uptime_in_days` | string | 运行天数 |
| `used_memory_human` | string | 已用内存（可读格式） |
| `used_cpu_user_children` | string | 用户态 CPU 消耗 |
| `maxmemory_human` | string | 最大内存配置（可读格式） |
| `aof_enabled` | string | AOF 是否开启 (0/1) |
| `rdb_last_bgsave_status` | string | 最后一次 RDB 保存状态 |
| `instantaneous_input_kbps` | string | 瞬时输入流量 (kbps) |
| `instantaneous_output_kbps` | string | 瞬时输出流量 (kbps) |

---

## 五、成功标准

| 编号 | 标准 | 衡量方式 |
|------|------|---------|
| SC-014-001 | 缓存监控数据在 3 秒内加载完成 | 计时 GET /monitor/cache 响应 + 渲染 |
| SC-014-002 | 图表渲染在 2 秒内完成 | 计时 echarts.init + setOption 耗时 |
| SC-014-003 | 窗口 resize 后图表在 500ms 内完成重绘 | 手动测试 resize |
| SC-014-004 | 页面离开后无内存泄漏（图表实例已 dispose） | Chrome DevTools Memory Profiler |
| SC-014-005 | 所有 12 个基本信息字段正确显示 | 对比 Redis INFO 命令输出 |

---

## 六、接口概览

| 函数 | 方法 | 端点 | 权限标识 | 说明 |
|------|------|------|---------|------|
| `getCache()` | GET | `/monitor/cache` | `monitor:cache:list` | 获取缓存详细信息 |

---

## 七、页面路由

| 路由路径 | 组件 | 菜单名称 |
|---------|------|---------|
| `/monitor/cache` | `src/views/monitor/cache/index.vue` | 缓存监控 |
