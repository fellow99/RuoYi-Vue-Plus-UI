# 011-登录日志 - API 接口文档

**模块编号：** 011  
**模块名称：** 登录日志 (Login Log)  
**版本：** 5.X (plus-ui)  
**创建日期：** 2026-03-17

---

## 一、接口概述

登录日志模块提供以下 API 接口：

| 接口名称 | 请求方法 | 接口路径 | 权限标识 | 说明 |
|----------|----------|----------|----------|------|
| 查询登录日志列表 | GET | /monitor/logininfor/list | monitor:logininfor:list | 分页查询登录日志 |
| 删除登录日志 | DELETE | /monitor/logininfor/{infoId} | monitor:logininfor:remove | 删除指定日志（支持批量） |
| 清空登录日志 | DELETE | /monitor/logininfor/clean | monitor:logininfor:remove | 清空所有日志 |
| 解锁用户 | GET | /monitor/logininfor/unlock/{userName} | monitor:logininfor:unlock | 解锁被锁定的用户 |
| 导出登录日志 | POST | /monitor/logininfor/export | monitor:logininfor:export | 导出日志为 Excel |

---

## 二、接口详细

### 2.1 查询登录日志列表

**接口路径：** `GET /monitor/logininfor/list`

**权限标识：** `monitor:logininfor:list`

**请求参数：**

| 参数名 | 类型 | 必填 | 说明 | 示例 |
|--------|------|------|------|------|
| pageNum | Integer | 否 | 页码，默认 1 | 1 |
| pageSize | Integer | 否 | 每页数量，默认 10 | 10 |
| ipaddr | String | 否 | 登录地址（模糊查询） | 192.168.1.1 |
| userName | String | 否 | 用户名称（模糊查询） | admin |
| status | String | 否 | 登录状态（0 成功 1 失败） | 0 |
| orderByColumn | String | 否 | 排序字段 | loginTime |
| isAsc | String | 否 | 排序方式 | descending |

**响应数据：**

```json
{
  "code": 200,
  "msg": "操作成功",
  "data": {
    "rows": [
      {
        "infoId": 1,
        "tenantId": "000000",
        "userName": "admin",
        "status": "0",
        "ipaddr": "192.168.1.1",
        "loginLocation": "北京",
        "browser": "Chrome 120",
        "os": "Windows 10",
        "msg": "登录成功",
        "loginTime": "2024-01-15 10:30:00"
      }
    ],
    "total": 100
  }
}
```

---

### 2.2 删除登录日志

**接口路径：** `DELETE /monitor/logininfor/{infoId}`

**权限标识：** `monitor:logininfor:remove`

**请求参数：**

| 参数名 | 类型 | 必填 | 说明 | 示例 |
|--------|------|------|------|------|
| infoId | String/Number | 是 | 日志 ID（支持多个，逗号分隔） | 1,2,3 |

**响应数据：**

```json
{
  "code": 200,
  "msg": "操作成功"
}
```

---

### 2.3 清空登录日志

**接口路径：** `DELETE /monitor/logininfor/clean`

**权限标识：** `monitor:logininfor:remove`

**请求参数：** 无

**响应数据：**

```json
{
  "code": 200,
  "msg": "操作成功"
}
```

---

### 2.4 解锁用户

**接口路径：** `GET /monitor/logininfor/unlock/{userName}`

**权限标识：** `monitor:logininfor:unlock`

**请求参数：**

| 参数名 | 类型 | 必填 | 说明 | 示例 |
|--------|------|------|------|------|
| userName | String | 是 | 用户名称（支持多个，逗号分隔） | admin |

**响应数据：**

```json
{
  "code": 200,
  "msg": "用户 admin 解锁成功"
}
```

---

### 2.5 导出登录日志

**接口路径：** `POST /monitor/logininfor/export`

**权限标识：** `monitor:logininfor:export`

**请求参数：** 同查询登录日志列表

**响应数据：** Excel 文件流

---

## 三、TypeScript 类型定义

### LoginInfoQuery

```typescript
export interface LoginInfoQuery extends PageQuery {
  ipaddr: string;
  userName: string;
  status: string;
  orderByColumn: string;
  isAsc: string;
}
```

### LoginInfoVO

```typescript
export interface LoginInfoVO {
  infoId: string | number;
  tenantId: string | number;
  userName: string;
  status: string;
  ipaddr: string;
  loginLocation: string;
  browser: string;
  os: string;
  msg: string;
  loginTime: string;
}
```

---

## 四、前端 API 封装

```typescript
// src/api/monitor/loginInfo/index.ts

import request from '@/utils/request';
import { LoginInfoQuery, LoginInfoVO } from './types';
import { AxiosPromise } from 'axios';

// 查询登录日志列表
export function list(query: LoginInfoQuery): AxiosPromise<LoginInfoVO[]> {
  return request({
    url: '/monitor/logininfor/list',
    method: 'get',
    params: query
  });
}

// 删除登录日志
export function delLoginInfo(infoId: string | number | Array<string | number>) {
  return request({
    url: '/monitor/logininfor/' + infoId,
    method: 'delete'
  });
}

// 解锁用户登录状态
export function unlockLoginInfo(userName: string | Array<string>) {
  return request({
    url: '/monitor/logininfor/unlock/' + userName,
    method: 'get'
  });
}

// 清空登录日志
export function cleanLoginInfo() {
  return request({
    url: '/monitor/logininfor/clean',
    method: 'delete'
  });
}
```
