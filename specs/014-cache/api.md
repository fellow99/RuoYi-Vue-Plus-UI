# 014-缓存监控 - API 接口文档

**模块编号：** 014  
**模块名称：** 缓存监控 (Cache Monitor)  
**版本：** 5.X (plus-ui)  
**创建日期：** 2026-03-17

---

## 一、接口概述

| 接口名称 | 请求方法 | 接口路径 | 权限标识 | 说明 |
|----------|----------|----------|----------|------|
| 获取缓存信息 | GET | /monitor/cache | monitor:cache:list | 获取缓存详细信息 |
| 获取缓存名称列表 | GET | /monitor/cache/getNames | monitor:cache:list | 获取缓存名称列表 |
| 获取缓存键名列表 | GET | /monitor/cache/getKeys/{cacheName} | monitor:cache:query | 获取指定缓存的键名 |
| 获取缓存内容 | GET | /monitor/cache/getValue/{cacheName}/{cacheKey} | monitor:cache:query | 获取缓存值 |
| 清理指定缓存 | DELETE | /monitor/cache/clearCacheName/{cacheName} | monitor:cache:clear | 清理指定名称缓存 |
| 清理指定键 | DELETE | /monitor/cache/clearCacheKey/{cacheName}/{cacheKey} | monitor:cache:clear | 清理指定键缓存 |
| 清理全部缓存 | DELETE | /monitor/cache/clearCacheAll | monitor:cache:clear | 清理全部缓存 |

---

## 二、接口详细

### 2.1 获取缓存信息

**接口路径：** `GET /monitor/cache`

**权限标识：** `monitor:cache:list`

**响应数据：**

```json
{
  "code": 200,
  "msg": "操作成功",
  "data": {
    "info": {
      "redis_version": "7.0.0",
      "redis_mode": "standalone",
      "tcp_port": "6379",
      "connected_clients": "10",
      "uptime_in_days": "30",
      "used_memory_human": "100M",
      "used_cpu_user_children": "0.5",
      "maxmemory_human": "1G",
      "aof_enabled": "0",
      "rdb_last_bgsave_status": "ok",
      "instantaneous_input_kbps": "100",
      "instantaneous_output_kbps": "50"
    },
    "dbSize": 1000,
    "commandStats": [
      {"name": "get", "value": "10000"},
      {"name": "set", "value": "5000"}
    ]
  }
}
```

---

## 三、TypeScript 类型定义

```typescript
export interface CacheVO {
  commandStats: Array<{ name: string; value: string }>;
  dbSize: number;
  info: { [key: string]: string };
}
```

---

## 四、前端 API 封装

```typescript
// src/api/monitor/cache/index.ts

// 查询缓存详细
export function getCache(): AxiosPromise<CacheVO> {
  return request({
    url: '/monitor/cache',
    method: 'get'
  });
}

// 查询缓存名称列表
export function listCacheName() {
  return request({
    url: '/monitor/cache/getNames',
    method: 'get'
  });
}

// 查询缓存键名列表
export function listCacheKey(cacheName: string) {
  return request({
    url: '/monitor/cache/getKeys/' + cacheName,
    method: 'get'
  });
}

// 查询缓存内容
export function getCacheValue(cacheName: string, cacheKey: string) {
  return request({
    url: '/monitor/cache/getValue/' + cacheName + '/' + cacheKey,
    method: 'get'
  });
}

// 清理指定名称缓存
export function clearCacheName(cacheName: string) {
  return request({
    url: '/monitor/cache/clearCacheName/' + cacheName,
    method: 'delete'
  });
}

// 清理指定键名缓存
export function clearCacheKey(cacheName: string, cacheKey: string) {
  return request({
    url: '/monitor/cache/clearCacheKey/' + cacheName + '/' + cacheKey,
    method: 'delete'
  });
}

// 清理全部缓存
export function clearCacheAll() {
  return request({
    url: '/monitor/cache/clearCacheAll',
    method: 'delete'
  });
}
```
