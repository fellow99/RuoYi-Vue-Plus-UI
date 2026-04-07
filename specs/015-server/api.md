# 015-服务监控 - API 接口文档

**模块编号：** 015  
**模块名称：** 服务监控 (Server Monitor)  
**版本：** 5.X (plus-ui)  
**创建日期：** 2026-03-17

---

## 一、接口概述

| 接口名称 | 请求方法 | 接口路径 | 权限标识 | 说明 |
|----------|----------|----------|----------|------|
| 获取服务器信息 | GET | /monitor/server | monitor:server:list | 获取服务器详细信息 |

---

## 二、接口详细

### 2.1 获取服务器信息

**接口路径：** `GET /monitor/server`

**权限标识：** `monitor:server:list`

**响应数据：**

```json
{
  "code": 200,
  "msg": "操作成功",
  "data": {
    "cpu": {
      "cpuNum": 4,
      "used": 25.5,
      "sys": 10.2,
      "wait": 5.3,
      "free": 59.0
    },
    "memory": {
      "total": 16.0,
      "used": 8.5,
      "free": 7.5,
      "usage": 53.1
    },
    "disk": [
      {
        "name": "/",
        "total": 500.0,
        "used": 250.0,
        "free": 250.0,
        "usage": 50.0
      }
    ],
    "jvm": {
      "total": 4.0,
      "used": 2.5,
      "free": 1.5,
      "threadCount": 50,
      "gcCount": 100
    },
    "sys": {
      "osName": "Linux",
      "osArch": "x86_64",
      "javaVersion": "17.0.0",
      "runTime": "30 天 10 小时 30 分"
    }
  }
}
```

---

## 三、TypeScript 类型定义

```typescript
export interface ServerInfo {
  cpu: CpuInfo;
  memory: MemoryInfo;
  disk: DiskInfo[];
  jvm: JvmInfo;
  sys: SysInfo;
}

export interface CpuInfo {
  cpuNum: number;      // CPU 核心数
  used: number;        // 使用率
  sys: number;         // 系统使用率
  wait: number;        // 等待率
  free: number;        // 空闲率
}

export interface MemoryInfo {
  total: number;       // 总内存 (GB)
  used: number;        // 已用内存 (GB)
  free: number;        // 剩余内存 (GB)
  usage: number;       // 使用率 (%)
}

export interface DiskInfo {
  name: string;        // 分区名称
  total: number;       // 总容量 (GB)
  used: number;        // 已用容量 (GB)
  free: number;        // 剩余容量 (GB)
  usage: number;       // 使用率 (%)
}

export interface JvmInfo {
  total: number;       // 总内存 (GB)
  used: number;        // 已用内存 (GB)
  free: number;        // 剩余内存 (GB)
  threadCount: number; // 线程数
  gcCount: number;     // GC 次数
}

export interface SysInfo {
  osName: string;      // 操作系统名称
  osArch: string;      // 系统架构
  javaVersion: string; // Java 版本
  runTime: string;     // 运行时间
}
```

---

## 四、前端 API 封装

```typescript
// src/api/monitor/server/index.ts

import request from '@/utils/request';
import { AxiosPromise } from 'axios';
import { ServerInfo } from './types';

// 获取服务器信息
export function getServer(): AxiosPromise<ServerInfo> {
  return request({
    url: '/monitor/server',
    method: 'get'
  });
}
```
