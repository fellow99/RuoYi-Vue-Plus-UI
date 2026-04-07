# 102-演示模块 - API 接口

**模块编号：** 102  
**模块名称：** 演示模块  
**版本：** 5.5.3 (plus-ui)  
**最后更新：** 2026-03-17

---

## 一、接口概述

**基础路径：** `/demo`  
**认证方式：** Sa-Token  
**数据格式：** JSON

---

## 二、接口清单

### 2.1 Redis 示例接口

| 接口名称 | 请求方式 | 接口路径 | 权限标识 | 说明 |
|---------|---------|---------|---------|------|
| 设置缓存 | POST | `/demo/redis/set` | `demo:redis:set` | 设置缓存 |
| 获取缓存 | GET | `/demo/redis/get/{key}` | `demo:redis:get` | 获取缓存 |
| 删除缓存 | DELETE | `/demo/redis/{key}` | `demo:redis:remove` | 删除缓存 |

### 2.2 Excel 示例接口

| 接口名称 | 请求方式 | 接口路径 | 权限标识 | 说明 |
|---------|---------|---------|---------|------|
| 导出 Excel | GET | `/demo/excel/export` | `demo:excel:export` | 导出 Excel |
| 导入 Excel | POST | `/demo/excel/import` | `demo:excel:import` | 导入 Excel |
| 下载模板 | GET | `/demo/excel/importTemplate` | `demo:excel:import` | 下载导入模板 |

### 2.3 树形示例接口

| 接口名称 | 请求方式 | 接口路径 | 权限标识 | 说明 |
|---------|---------|---------|---------|------|
| 树形列表 | GET | `/demo/tree/list` | `demo:tree:list` | 查询树形列表 |

### 2.4 其他示例接口

| 接口名称 | 请求方式 | 接口路径 | 权限标识 | 说明 |
|---------|---------|---------|---------|------|
| 加密示例 | GET | `/demo/encrypt/*` | `demo:encrypt:*` | 加密示例 |
| 脱敏示例 | GET | `/demo/sensitive/*` | `demo:sensitive:*` | 脱敏示例 |
| WebSocket | WS | `/demo/websocket` | `demo:websocket:*` | WebSocket 连接 |
| 队列示例 | GET | `/demo/queue/*` | `demo:queue:*` | 队列示例 |

---

## 三、接口详细定义

### 3.1 设置缓存

**接口：** `POST /demo/redis/set`

**权限：** `demo:redis:set`

**请求体：**

```json
{
  "key": "test_key",
  "value": "test_value",
  "expire": 3600
}
```

**响应示例：**

```json
{
  "code": 200,
  "msg": "操作成功"
}
```

---

### 3.2 获取缓存

**接口：** `GET /demo/redis/get/{key}`

**权限：** `demo:redis:get`

**路径参数：**
- `key`: String - 缓存键

**响应示例：**

```json
{
  "code": 200,
  "msg": "操作成功",
  "data": "test_value"
}
```

---

### 3.3 导出 Excel

**接口：** `GET /demo/excel/export`

**权限：** `demo:excel:export`

**请求参数：**

| 参数名 | 类型 | 必填 | 说明 |
|-------|------|------|------|
| name | String | 否 | 文件名 |

**响应：** Excel 文件（application/vnd.ms-excel）

---

### 3.4 导入 Excel

**接口：** `POST /demo/excel/import`

**权限：** `demo:excel:import`

**请求体：** FormData（文件上传）

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| file | File | 是 | Excel 文件 |

**响应示例：**

```json
{
  "code": 200,
  "msg": "导入成功",
  "data": {
    "total": 100,
    "success": 98,
    "fail": 2
  }
}
```

---

### 3.5 树形列表

**接口：** `GET /demo/tree/list`

**权限：** `demo:tree:list`

**响应示例：**

```json
{
  "code": 200,
  "msg": "查询成功",
  "data": [
    {
      "id": 1,
      "label": "节点 1",
      "children": [
        {
          "id": 11,
          "label": "子节点 1-1"
        }
      ]
    }
  ]
}
```

---

## 四、错误码说明

| 错误码 | 说明 |
|-------|------|
| 200 | 成功 |
| 401 | 未授权 |
| 403 | 无权限 |
| 500 | 服务器错误 |

---

## 五、安全要求

1. **权限验证**：所有接口需要 Sa-Token 权限验证
2. **演示限制**：示例模块仅供学习，生产环境谨慎使用
3. **日志记录**：示例操作记录日志

---

**文档版本：** 1.0  
**创建日期：** 2026-03-17  
**审核状态：** 待审核
