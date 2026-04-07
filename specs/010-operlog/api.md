# 010-操作日志 - API 接口文档

**模块编号：** 010  
**模块名称：** 操作日志 (Operation Log)  
**版本：** 5.X (plus-ui)  
**创建日期：** 2026-03-17

---

## 一、接口概述

操作日志模块提供以下 API 接口：

| 接口名称 | 请求方法 | 接口路径 | 权限标识 | 说明 |
|----------|----------|----------|----------|------|
| 查询操作日志列表 | GET | /monitor/operlog/list | monitor:operlog:list | 分页查询操作日志 |
| 删除操作日志 | DELETE | /monitor/operlog/{operId} | monitor:operlog:remove | 删除指定日志（支持批量） |
| 清空操作日志 | DELETE | /monitor/operlog/clean | monitor:operlog:remove | 清空所有日志 |
| 导出操作日志 | POST | /monitor/operlog/export | monitor:operlog:export | 导出日志为 Excel |

---

## 二、接口详细

### 2.1 查询操作日志列表

**接口路径：** `GET /monitor/operlog/list`

**权限标识：** `monitor:operlog:list`

**请求参数：**

| 参数名 | 类型 | 必填 | 说明 | 示例 |
|--------|------|------|------|------|
| pageNum | Integer | 否 | 页码，默认 1 | 1 |
| pageSize | Integer | 否 | 每页数量，默认 10 | 10 |
| operIp | String | 否 | 操作地址（模糊查询） | 192.168.1.1 |
| title | String | 否 | 系统模块（模糊查询） | 用户管理 |
| operName | String | 否 | 操作人员（模糊查询） | admin |
| businessType | String | 否 | 业务类型 | 1 |
| status | String | 否 | 操作状态（0 正常 1 失败） | 0 |
| orderByColumn | String | 否 | 排序字段 | operTime |
| isAsc | String | 否 | 排序方式（ascending/descending） | descending |

**响应数据：**

```json
{
  "code": 200,
  "msg": "操作成功",
  "data": {
    "rows": [
      {
        "operId": 1,
        "tenantId": "000000",
        "title": "用户管理",
        "businessType": 1,
        "businessTypes": null,
        "method": "com.ruoyi.web.controller.system.SysUserController.add",
        "requestMethod": "POST",
        "operatorType": 1,
        "operName": "admin",
        "deptName": "研发部门",
        "operUrl": "/system/user",
        "operIp": "192.168.1.1",
        "operLocation": "北京",
        "operParam": "{\"userId\":1,\"userName\":\"test\"}",
        "jsonResult": "{\"code\":200,\"msg\":\"操作成功\"}",
        "status": 0,
        "errorMsg": "",
        "operTime": "2024-01-15 10:30:00",
        "costTime": 150
      }
    ],
    "total": 100
  }
}
```

---

### 2.2 删除操作日志

**接口路径：** `DELETE /monitor/operlog/{operId}`

**权限标识：** `monitor:operlog:remove`

**请求参数：**

| 参数名 | 类型 | 必填 | 说明 | 示例 |
|--------|------|------|------|------|
| operId | String/Number | 是 | 日志 ID（支持多个，逗号分隔） | 1,2,3 |

**响应数据：**

```json
{
  "code": 200,
  "msg": "操作成功"
}
```

---

### 2.3 清空操作日志

**接口路径：** `DELETE /monitor/operlog/clean`

**权限标识：** `monitor:operlog:remove`

**请求参数：** 无

**响应数据：**

```json
{
  "code": 200,
  "msg": "操作成功"
}
```

---

### 2.4 导出操作日志

**接口路径：** `POST /monitor/operlog/export`

**权限标识：** `monitor:operlog:export`

**请求参数：** 同查询操作日志列表

**响应数据：** Excel 文件流

---

## 三、TypeScript 类型定义

### OperLogQuery

```typescript
export interface OperLogQuery extends PageQuery {
  operIp: string;
  title: string;
  operName: string;
  businessType: string;
  status: string;
  orderByColumn: string;
  isAsc: string;
}
```

### OperLogVO

```typescript
export interface OperLogVO extends BaseEntity {
  operId: string | number;
  tenantId: string;
  title: string;
  businessType: number;
  businessTypes: number[] | undefined;
  method: string;
  requestMethod: string;
  operatorType: number;
  operName: string;
  deptName: string;
  operUrl: string;
  operIp: string;
  operLocation: string;
  operParam: string;
  jsonResult: string;
  status: number;
  errorMsg: string;
  operTime: string;
  costTime: number;
}
```

### OperLogForm

```typescript
export interface OperLogForm {
  operId: number | string | undefined;
  tenantId: string | number | undefined;
  title: string;
  businessType: number;
  businessTypes: number[] | undefined;
  method: string;
  requestMethod: string;
  operatorType: number;
  operName: string;
  deptName: string;
  operUrl: string;
  operIp: string;
  operLocation: string;
  operParam: string;
  jsonResult: string;
  status: number;
  errorMsg: string;
  operTime: string;
  costTime: number;
}
```

---

## 四、前端 API 封装

```typescript
// src/api/monitor/operlog/index.ts

import request from '@/utils/request';
import { OperLogQuery, OperLogVO } from './types';
import { AxiosPromise } from 'axios';

// 查询操作日志列表
export function list(query: OperLogQuery): AxiosPromise<OperLogVO[]> {
  return request({
    url: '/monitor/operlog/list',
    method: 'get',
    params: query
  });
}

// 删除操作日志
export function delOperlog(operId: string | number | Array<string | number>) {
  return request({
    url: '/monitor/operlog/' + operId,
    method: 'delete'
  });
}

// 清空操作日志
export function cleanOperlog() {
  return request({
    url: '/monitor/operlog/clean',
    method: 'delete'
  });
}
```
