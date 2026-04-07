# 015-服务监控 - 数据模型文档

**模块编号：** 015  
**模块名称：** 服务监控 (Server Monitor)  
**版本：** 5.X (plus-ui)  
**创建日期：** 2026-03-17

---

## 一、数据模型概述

服务监控模块主要涉及以下数据模型：

- **ServerInfo（服务器信息）**：服务器详细信息
- **CpuInfo（CPU 信息）**：CPU 使用情况
- **MemoryInfo（内存信息）**：内存使用情况
- **DiskInfo（磁盘信息）**：磁盘分区信息
- **JvmInfo（JVM 信息）**：JVM 运行情况
- **SysInfo（系统信息）**：系统基本信息

---

## 二、数据模型详细

### 2.1 ServerInfo（服务器信息）

**说明：** 包含服务器的完整信息

| 字段名 | 类型 | 说明 |
|--------|------|------|
| cpu | CpuInfo | CPU 信息 |
| memory | MemoryInfo | 内存信息 |
| disk | DiskInfo[] | 磁盘信息列表 |
| jvm | JvmInfo | JVM 信息 |
| sys | SysInfo | 系统信息 |

### 2.2 CpuInfo（CPU 信息）

| 字段名 | 类型 | 说明 |
|--------|------|------|
| cpuNum | number | CPU 核心数 |
| used | number | 使用率 (%) |
| sys | number | 系统使用率 (%) |
| wait | number | 等待率 (%) |
| free | number | 空闲率 (%) |

### 2.3 MemoryInfo（内存信息）

| 字段名 | 类型 | 说明 |
|--------|------|------|
| total | number | 总内存 (GB) |
| used | number | 已用内存 (GB) |
| free | number | 剩余内存 (GB) |
| usage | number | 使用率 (%) |

### 2.4 DiskInfo（磁盘信息）

| 字段名 | 类型 | 说明 |
|--------|------|------|
| name | string | 分区名称 |
| total | number | 总容量 (GB) |
| used | number | 已用容量 (GB) |
| free | number | 剩余容量 (GB) |
| usage | number | 使用率 (%) |

### 2.5 JvmInfo（JVM 信息）

| 字段名 | 类型 | 说明 |
|--------|------|------|
| total | number | 总内存 (GB) |
| used | number | 已用内存 (GB) |
| free | number | 剩余内存 (GB) |
| threadCount | number | 线程数 |
| gcCount | number | GC 次数 |

### 2.6 SysInfo（系统信息）

| 字段名 | 类型 | 说明 |
|--------|------|------|
| osName | string | 操作系统名称 |
| osArch | string | 系统架构 |
| javaVersion | string | Java 版本 |
| runTime | string | 运行时间 |

---

## 三、数据来源

- **数据来源**：OSHI 库（系统硬件信息）、JVM MXBean（JVM 信息）
- **更新方式**：实时查询
- **存储方式**：不存储，实时从服务器获取
