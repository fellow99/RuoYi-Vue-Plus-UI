# 012-在线用户 - API 接口文档

**模块编号：** 012  
**模块名称：** 在线用户 (Online User)  
**版本：** 5.X (plus-ui)  
**创建日期：** 2026-03-17

---

## 一、接口概述

| 接口名称 | 请求方法 | 接口路径 | 权限标识 | 说明 |
|----------|----------|----------|----------|------|
| 查询在线用户列表 | GET | /monitor/online/list | monitor:online:list | 分页查询在线用户 |
| 强制踢出用户 | DELETE | /monitor/online/{tokenId} | monitor:online:forceLogout | 强制用户下线 |
| 获取当前用户设备 | GET | /monitor/online | - | 获取当前用户的在线设备 |
| 删除当前用户设备 | DELETE | /monitor/online/myself/{tokenId} | - | 删除自己的在线设备 |

---

## 二、接口详细

### 2.1 查询在线用户列表

**接口路径：** `GET /monitor/online/list`

**权限标识：** `monitor:online:list`

**请求参数：**

| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| pageNum | Integer | 否 | 页码，默认 1 |
| pageSize | Integer | 否 | 每页数量，默认 10 |
| ipaddr | String | 否 | IP 地址（模糊查询） |
| userName | String | 否 | 登录账号（模糊查询） |

**响应数据：**

```json
{
  "code": 200,
  "msg": "操作成功",
  "data": {
    "rows": [
      {
        "tokenId": "xxx-xxx-xxx",
        "deptName": "研发部门",
        "userName": "admin",
        "ipaddr": "192.168.1.1",
        "loginLocation": "北京",
        "browser": "Chrome 120",
        "os": "Windows 10",
        "loginTime": 1705291800000
      }
    ],
    "total": 10
  }
}
```

---

### 2.2 强制踢出用户

**接口路径：** `DELETE /monitor/online/{tokenId}`

**权限标识：** `monitor:online:forceLogout`

**请求参数：**

| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| tokenId | String | 是 | 会话 ID（路径参数） |

**响应数据：**

```json
{
  "code": 200,
  "msg": "强退成功"
}
```

---

### 2.3 获取当前用户设备

**接口路径：** `GET /monitor/online`

**权限标识：** 登录用户

**响应数据：**

```json
{
  "code": 200,
  "msg": "操作成功",
  "data": {
    "rows": [...],
    "total": 2
  }
}
```

---

### 2.4 删除当前用户设备

**接口路径：** `DELETE /monitor/online/myself/{tokenId}`

**权限标识：** 登录用户

**请求参数：**

| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| tokenId | String | 是 | 会话 ID（路径参数） |

---

## 三、TypeScript 类型定义

```typescript
export interface OnlineQuery extends PageQuery {
  ipaddr: string;
  userName: string;
}

export interface OnlineVO extends BaseEntity {
  tokenId: string;
  deptName: string;
  userName: string;
  ipaddr: string;
  loginLocation: string;
  browser: string;
  os: string;
  loginTime: number;
}
```

---

## 四、前端 API 封装

```typescript
// src/api/monitor/online/index.ts

// 查询在线用户列表
export function list(query: OnlineQuery): AxiosPromise<OnlineVO[]> {
  return request({
    url: '/monitor/online/list',
    method: 'get',
    params: query
  });
}

// 强退用户
export function forceLogout(tokenId: string) {
  return request({
    url: '/monitor/online/' + tokenId,
    method: 'delete'
  });
}

// 获取当前用户登录在线设备
export function getOnline() {
  return request({
    url: '/monitor/online',
    method: 'get'
  });
}

// 删除当前在线设备
export function delOnline(tokenId: string) {
  return request({
    url: '/monitor/online/myself/' + tokenId,
    method: 'delete'
  });
}
```
