# 013-定时任务 - API 接口文档

**模块编号：** 013  
**模块名称：** 定时任务 (Job)  
**版本：** 5.X (plus-ui)  
**创建日期：** 2026-03-17

---

## 一、接口概述

定时任务模块采用 iframe 嵌入 SnailJob 控制台的方式，所有 API 调用由 SnailJob 控制台直接处理。

**SnailJob 控制台地址：** 由环境变量 `VITE_APP_SNAILJOB_ADMIN` 配置

---

## 二、SnailJob API 参考

SnailJob 提供以下主要 API（由 SnailJob 控制台调用）：

| 接口名称 | 请求方法 | 接口路径 | 说明 |
|----------|----------|----------|------|
| 创建任务 | POST | /job/info | 创建新任务 |
| 更新任务 | PUT | /job/info | 更新任务配置 |
| 删除任务 | DELETE | /job/info/{jobId} | 删除任务 |
| 启动任务 | POST | /job/info/{jobId}/start | 启动任务 |
| 停止任务 | POST | /job/info/{jobId}/stop | 停止任务 |
| 手动触发 | POST | /job/info/{jobId}/trigger | 手动触发任务 |
| 查询任务列表 | GET | /job/info/list | 查询任务列表 |
| 查询执行日志 | GET | /job/log/list | 查询任务执行日志 |

---

## 三、前端实现

```vue
<!-- src/views/monitor/snailjob/index.vue -->
<template>
  <div>
    <i-frame v-model:src="url"></i-frame>
  </div>
</template>

<script setup lang="ts">
const url = ref(import.meta.env.VITE_APP_SNAILJOB_ADMIN);
</script>
```

---

## 四、环境配置

```bash
# .env 文件
VITE_APP_SNAILJOB_ADMIN=http://localhost:9000/admin
```
