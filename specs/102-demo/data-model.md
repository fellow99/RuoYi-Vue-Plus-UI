# 102-演示模块 - 数据模型

**模块编号：** 102  
**模块名称：** 演示模块  
**版本：** 5.5.3 (plus-ui)  
**最后更新：** 2026-03-17

---

## 一、概述

演示模块主要用于展示框架特性，不涉及复杂的业务数据模型。以下是示例中使用的数据结构。

---

## 二、数据传输对象（前端）

### 2.1 Redis 示例

**RedisSetForm:**
```typescript
export interface RedisSetForm {
  key: string;
  value: string;
  expire?: number; // 过期时间（秒）
}
```

### 2.2 Excel 示例

**ExcelExportQuery:**
```typescript
export interface ExcelExportQuery {
  name?: string; // 文件名
}
```

**ExcelImportResult:**
```typescript
export interface ExcelImportResult {
  total: number;   // 总记录数
  success: number; // 成功数
  fail: number;    // 失败数
}
```

### 2.3 树形示例

**TreeNode:**
```typescript
export interface TreeNode {
  id: number | string;
  label: string;
  children?: TreeNode[];
}
```

**TreeQuery:**
```typescript
export interface TreeQuery {
  keyword?: string; // 搜索关键字
}
```

---

## 三、示例数据

### 3.1 测试用户数据

```json
[
  {
    "id": 1,
    "username": "zhangsan",
    "phone": "13800138000",
    "email": "zhangsan@example.com",
    "address": "北京市朝阳区 xxx"
  },
  {
    "id": 2,
    "username": "lisi",
    "phone": "13900139000",
    "email": "lisi@example.com",
    "address": "上海市浦东新区 xxx"
  }
]
```

### 3.2 树形测试数据

```json
[
  {
    "id": 1,
    "label": "根节点 1",
    "children": [
      {
        "id": 11,
        "label": "子节点 1-1",
        "children": [
          {
            "id": 111,
            "label": "孙节点 1-1-1"
          }
        ]
      },
      {
        "id": 12,
        "label": "子节点 1-2"
      }
    ]
  },
  {
    "id": 2,
    "label": "根节点 2",
    "children": [
      {
        "id": 21,
        "label": "子节点 2-1"
      }
    ]
  }
]
```

---

## 四、数据流转

### 4.1 Redis 缓存流程

```
前端设置 → 后端存储到 Redis → 前端获取 → 后端从 Redis 读取
```

### 4.2 Excel 导入流程

```
前端上传文件 → 后端解析 Excel → 数据处理 → 返回结果
```

### 4.3 Excel 导出流程

```
前端请求导出 → 后端查询数据 → 生成 Excel → 返回文件流
```

### 4.4 树形数据流程

```
前端查询 → 后端构建树形结构 → 返回树形数据 → 前端展示
```

---

## 五、注意事项

1. 示例数据仅用于演示，不应包含真实敏感信息
2. Redis 示例应设置合理的过期时间
3. Excel 导入应限制文件大小和格式
4. 树形数据应注意性能，避免过深的层级

---

**文档版本：** 1.0  
**创建日期：** 2026-03-17  
**审核状态：** 待审核
