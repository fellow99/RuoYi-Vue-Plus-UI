# 013-定时任务 - 数据模型文档

**模块编号：** 013  
**模块名称：** 定时任务 (Job)  
**版本：** 5.X (plus-ui)  
**创建日期：** 2026-03-17

---

## 一、数据模型概述

定时任务模块的数据模型由 SnailJob 管理，主要包括：

- **JobInfo（任务信息）**：任务配置信息
- **JobLog（任务日志）**：任务执行日志

---

## 二、数据模型详细

### 2.1 JobInfo（任务信息）

| 字段名 | 类型 | 说明 |
|--------|------|------|
| jobId | Long | 任务 ID |
| jobName | String | 任务名称 |
| jobGroup | String | 任务分组 |
| cronExpression | String | Cron 表达式 |
| jobType | String | 任务类型 |
| jobConfig | String | 任务配置（JSON） |
| status | Integer | 状态（0-停止 1-运行） |
| createTime | Date | 创建时间 |

### 2.2 JobLog（任务执行日志）

| 字段名 | 类型 | 说明 |
|--------|------|------|
| logId | Long | 日志 ID |
| jobId | Long | 任务 ID |
| executeTime | Date | 执行时间 |
| status | String | 执行状态 |
| duration | Long | 执行时长 |
| result | String | 执行结果 |
| errorMsg | String | 错误信息 |

---

## 三、数据存储

- **存储方式**：MySQL（由 SnailJob 管理）
- **任务配置**：存储在数据库
- **执行日志**：存储在数据库，支持归档
