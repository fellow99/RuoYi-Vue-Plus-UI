# 014-缓存监控 - 数据模型文档

**模块编号：** 014  
**模块名称：** 缓存监控 (Cache Monitor)  
**版本：** 5.X (plus-ui)  
**创建日期：** 2026-03-17

---

## 一、数据模型概述

缓存监控模块主要涉及以下数据模型：

- **CacheVO（缓存视图对象）**：返回给前端的缓存信息

---

## 二、数据模型详细

### 2.1 CacheVO（缓存视图对象）

**说明：** 包含 Redis 缓存的详细信息

| 字段名 | 类型 | 说明 |
|--------|------|------|
| commandStats | Array | 命令统计 [{name, value}] |
| dbSize | number | 键数量 |
| info | Object | Redis 信息（键值对） |

### 2.2 Redis 信息字段 (info)

| 字段名 | 说明 |
|--------|------|
| redis_version | Redis 版本 |
| redis_mode | 运行模式（standalone/cluster） |
| tcp_port | 端口 |
| connected_clients | 客户端数 |
| uptime_in_days | 运行时间（天） |
| used_memory_human | 使用内存（人类可读） |
| used_cpu_user_children | 使用 CPU |
| maxmemory_human | 内存配置 |
| aof_enabled | AOF 是否开启 |
| rdb_last_bgsave_status | RDB 是否成功 |
| instantaneous_input_kbps | 网络入口速率 |
| instantaneous_output_kbps | 网络出口速率 |

---

## 三、数据来源

- **数据来源**：Redis INFO 命令
- **更新方式**：实时查询
- **存储方式**：不存储，实时从 Redis 获取
