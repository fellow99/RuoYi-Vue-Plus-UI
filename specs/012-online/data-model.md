# 012-在线用户 - 数据模型文档

**模块编号：** 012  
**模块名称：** 在线用户 (Online User)  
**版本：** 5.X (plus-ui)  
**创建日期：** 2026-03-17

---

## 一、数据模型概述

在线用户模块主要涉及以下数据模型：

- **OnlineUser（在线用户）**：表示当前在线的用户会话
- **OnlineQuery（查询参数）**：查询在线用户的请求参数
- **OnlineVO（视图对象）**：返回给前端的在线用户数据

---

## 二、数据模型详细

### 2.1 OnlineUser（在线用户）

**说明：** 表示当前在线的用户会话（存储在 Redis 中）

| 字段名 | 类型 | 必填 | 说明 | 示例 |
|--------|------|------|------|------|
| tokenId | String | 是 | 会话编号（主键） | xxx-xxx-xxx |
| deptName | String | 否 | 部门名称 | 研发部门 |
| userName | String | 是 | 用户名称 | admin |
| clientKey | String | 是 | 客户端 | default |
| deviceType | String | 是 | 设备类型 | pc |
| ipaddr | String | 是 | 登录 IP 地址 | 192.168.1.1 |
| loginLocation | String | 否 | 登录地点 | 北京 |
| browser | String | 否 | 浏览器 | Chrome 120 |
| os | String | 否 | 操作系统 | Windows 10 |
| loginTime | Long | 是 | 登录时间（时间戳） | 1705291800000 |

**业务规则：**

1. tokenId 由 Sa-Token 生成（UUID 格式）
2. loginTime 为登录时的时间戳
3. 数据存储在 Redis 中，键格式：`online_token:{tokenId}`
4. 会话有过期时间，由 Sa-Token 管理

---

### 2.2 设备类型字典 (sys_device_type)

| 类型值 | 类型名称 | 说明 |
|--------|----------|------|
| pc | PC 端 | 电脑浏览器 |
| app | 移动端 | 手机 APP |
| wx | 微信 | 微信小程序/公众号 |

---

## 三、数据存储

### 3.1 存储方式

- **存储介质**：Redis
- **键格式**：`online_token:{tokenId}`
- **过期策略**：Sa-Token 自动续期

### 3.2 数据流转

```
用户登录 → 生成 Token → 存储会话到 Redis → 返回 Token
用户请求 → 验证 Token → 更新会话时间 → 处理请求
强制踢出 → 删除 Redis 会话 → 用户下线
```

---

## 四、索引建议

由于数据存储在 Redis 中，查询在内存中进行：

1. 按 tokenId 精确查询（主键）
2. 按 userName 过滤
3. 按 ipaddr 过滤
4. 按 loginTime 排序
