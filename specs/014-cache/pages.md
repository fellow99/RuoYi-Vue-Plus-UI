# 014-缓存监控 - 页面文档

**模块编号：** 014  
**模块名称：** 缓存监控 (Cache Monitor)  
**版本：** 5.X (plus-ui)  
**创建日期：** 2026-03-17

---

## 一、页面概述

| 页面名称 | 路径 | 类型 |
|----------|------|------|
| 缓存监控 | src/views/monitor/cache/index.vue | 主页面 |

---

## 二、页面详细

### 2.1 缓存监控页面 (index.vue)

**页面路径：** `src/views/monitor/cache/index.vue`

**权限标识：** `monitor:cache:list`

#### 页面结构

```
┌─────────────────────────────────────────────────────────────┐
│  基本信息卡片 (全宽)                                          │
│  ┌─────────────────────────────────────────────────────┐    │
│  │ Redis 版本 | 运行模式 | 端口 | 客户端数 | ...        │    │
│  │ 运行时间 | 使用内存 | 使用 CPU | 内存配置 | ...      │    │
│  │ AOF 开启 | RDB 状态 | Key 数量 | 网络入口/出口 | ... │    │
│  └─────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────┘
┌───────────────────────────┬─────────────────────────────────┐
│  命令统计 (饼图)           │  内存信息 (仪表盘)               │
│                           │                                 │
│      ┌───────┐            │      ┌───────┐                 │
│      │ 饼图  │            │      │ 仪表盘 │                 │
│      └───────┘            │      └───────┘                 │
│                           │                                 │
└───────────────────────────┴─────────────────────────────────┘
```

#### 基本信息卡片

**展示字段：**

| 字段 | 说明 |
|------|------|
| Redis 版本 | info.redis_version |
| 运行模式 | standalone=单机，cluster=集群 |
| 端口 | info.tcp_port |
| 客户端数 | info.connected_clients |
| 运行时间 (天) | info.uptime_in_days |
| 使用内存 | info.used_memory_human |
| 使用 CPU | info.used_cpu_user_children |
| 内存配置 | info.maxmemory_human |
| AOF 是否开启 | aof_enabled='0' ? '否' : '是' |
| RDB 是否成功 | info.rdb_last_bgsave_status |
| Key 数量 | dbSize |
| 网络入口/出口 | instantaneous_input_kbps / instantaneous_output_kbps |

#### 命令统计图表

- **类型**：饼图（roseType）
- **数据**：commandStats
- **库**：ECharts

#### 内存信息图表

- **类型**：仪表盘
- **数据**：used_memory_human
- **库**：ECharts

#### 交互逻辑

1. **页面加载**：调用 getCache() 加载数据
2. **图表渲染**：使用 ECharts 渲染饼图和仪表盘
3. **窗口缩放**：监听 resize 事件，重新调整图表大小

---

## 三、组件依赖

### 3.1 外部组件

- el-row、el-col、el-card
- Monitor、PieChart、Odometer（图标）

### 3.2 图表库

- echarts：饼图、仪表盘

### 3.3 API

- getCache：获取缓存信息
