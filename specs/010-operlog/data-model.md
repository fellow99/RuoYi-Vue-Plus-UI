# 010-操作日志 - 数据模型文档

**模块编号：** 010  
**模块名称：** 操作日志 (Operation Log)  
**版本：** 5.X (plus-ui)  
**创建日期：** 2026-03-17

---

## 一、数据模型概述

操作日志模块主要涉及以下数据模型：

- **OperLog（操作日志）**：核心实体，记录用户操作行为
- **OperLogQuery（查询参数）**：查询操作日志的请求参数
- **OperLogVO（视图对象）**：返回给前端的操作日志数据
- **OperLogForm（表单对象）**：操作日志的表单数据

---

## 二、数据模型详细

### 2.1 OperLog（操作日志）

**说明：** 记录用户在系统中的所有操作行为

| 字段名 | 类型 | 必填 | 说明 | 示例 |
|--------|------|------|------|------|
| operId | Long | 是 | 日志 ID（主键） | 1 |
| tenantId | String | 是 | 租户 ID | 000000 |
| title | String | 是 | 操作模块（系统模块） | 用户管理 |
| businessType | Integer | 是 | 业务类型（0 其他 1 新增 2 修改 3 删除等） | 1 |
| businessTypes | Integer[] | 否 | 业务类型数组（用于多类型查询） | [1,2,3] |
| method | String | 是 | 方法名称（类名 + 方法） | com.ruoyi.web.controller.system.SysUserController.add |
| requestMethod | String | 是 | 请求方式（GET/POST/PUT/DELETE） | POST |
| operatorType | Integer | 是 | 操作人类别（0 其它 1 后台用户 2 手机端用户） | 1 |
| operName | String | 是 | 操作人员姓名 | admin |
| deptName | String | 否 | 部门名称 | 研发部门 |
| operUrl | String | 是 | 请求 URL | /system/user |
| operIp | String | 是 | 操作地址（IP） | 192.168.1.1 |
| operLocation | String | 否 | 操作地点 | 北京 |
| operParam | String | 否 | 请求参数（JSON 格式） | {"userId":1,"userName":"test"} |
| jsonResult | String | 否 | 返回参数（JSON 格式） | {"code":200,"msg":"操作成功"} |
| status | Integer | 是 | 操作状态（0 正常 1 失败） | 0 |
| errorMsg | String | 否 | 错误消息（失败时） | 系统异常 |
| operTime | Date | 是 | 操作时间 | 2024-01-15 10:30:00 |
| costTime | Long | 是 | 消耗时间（毫秒） | 150 |

**业务规则：**

1. operId 由数据库自增生成
2. operTime 默认为当前时间
3. status 为 1（失败）时，errorMsg 必填
4. operParam 和 jsonResult 为 JSON 字符串格式

---

### 2.2 业务类型字典 (sys_oper_type)

**说明：** 定义操作日志的业务类型

| 类型值 | 类型名称 | 说明 |
|--------|----------|------|
| 0 | 其他 | 其他操作 |
| 1 | 新增 | 新增操作 |
| 2 | 修改 | 修改操作 |
| 3 | 删除 | 删除操作 |
| 4 | 授权 | 授权操作 |
| 5 | 导出 | 导出操作 |
| 6 | 导入 | 导入操作 |
| 7 | 强退 | 强退操作 |
| 8 | 生成代码 | 代码生成 |
| 9 | 清空数据 | 清空数据 |

---

### 2.3 操作状态字典 (sys_common_status)

**说明：** 定义操作状态

| 状态值 | 状态名称 | 说明 |
|--------|----------|------|
| 0 | 正常 | 操作成功 |
| 1 | 失败 | 操作失败 |

---

## 三、数据关系

```
OperLog (操作日志)
├── 关联：SysUser (操作人员) - operName
├── 关联：SysDept (部门) - deptName
└── 独立：不依赖外键，日志为只读数据
```

---

## 四、数据流转

### 4.1 日志记录流程

```
用户操作 → AOP 拦截 → 收集操作信息 → 构建 OperLog 对象 → 异步写入数据库
```

### 4.2 日志查询流程

```
前端查询条件 → 构建 OperLogQuery → 调用 API → 后端查询数据库 → 返回 OperLogVO 列表
```

### 4.3 日志删除流程

```
前端选中日志 ID → 调用删除 API → 后端根据 ID 删除 → 返回操作结果
```

---

## 五、索引建议

为提高查询性能，建议在以下字段上建立索引：

1. **operTime**：按时间查询和排序（常用）
2. **operName**：按操作人员查询（常用）
3. **title**：按系统模块查询（常用）
4. **operIp**：按操作地址查询（常用）
5. **status**：按状态筛选（常用）
6. **businessType**：按业务类型筛选（常用）

**复合索引建议：**

- (operTime, status)：时间 + 状态组合查询
- (operName, operTime)：人员 + 时间组合查询

---

## 六、数据保留策略

**建议：**

- 操作日志数据量大，建议定期清理
- 可配置保留期限（如 3 个月、6 个月、1 年）
- 支持手动清空功能
- 重要操作日志可考虑归档
