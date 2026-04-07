# 008-参数配置 - 数据模型

**模块编号：** 008  
**模块名称：** 参数配置  
**版本：** 1.0 (plus-ui)  
**最后更新：** 2026-03-17

---

## 一、核心数据表

### 1.1 参数配置表 (sys_config)

**表名：** `sys_config`

| 字段名 | 类型 | 长度 | 必填 | 默认值 | 说明 |
|-------|------|------|------|--------|------|
| config_id | BIGINT | - | YES | - | 参数主键（主键） |
| tenant_id | VARCHAR | 20 | NO | '000000' | 租户编号 |
| config_name | VARCHAR | 100 | YES | - | 参数名称 |
| config_key | VARCHAR | 100 | YES | - | 参数键名 |
| config_value | VARCHAR | 500 | NO | - | 参数键值 |
| config_type | CHAR | 1 | NO | 'N' | 系统内置（Y 是 N 否） |
| del_flag | CHAR | 1 | NO | '0' | 删除标志 |
| create_by | BIGINT | - | NO | NULL | 创建者 |
| create_time | DATETIME | - | NO | NULL | 创建时间 |
| update_by | BIGINT | - | NO | NULL | 更新者 |
| update_time | DATETIME | - | NO | NULL | 更新时间 |
| remark | VARCHAR | 500 | NO | - | 备注 |

**索引：** 
- PRIMARY KEY (`config_id`)
- UNIQUE KEY `uk_config_key` (`config_key`)

**约束：**
- `config_key` 唯一

---

## 二、前端数据对象

### 2.1 ConfigVO (视图对象)

```typescript
export interface ConfigVO extends BaseEntity {
  configId: number | string;
  configName: string;
  configKey: string;
  configValue: string;
  configType: string;
  remark: string;
}
```

### 2.2 ConfigForm (表单对象)

```typescript
export interface ConfigForm {
  configId: number | string | undefined;
  configName: string;
  configKey: string;
  configValue: string;
  configType: string;
  remark: string;
}
```

### 2.3 ConfigQuery (查询对象)

```typescript
export interface ConfigQuery extends PageQuery {
  configName: string;
  configKey: string;
  configType: string;
}
```

---

## 三、数据状态说明

### 3.1 系统内置 (configType)

| 值 | 说明 |
|---|------|
| Y | 是（系统内置） |
| N | 否（自定义） |

### 3.2 删除标志 (delFlag)

| 值 | 说明 |
|---|------|
| 0 | 存在 |
| 1 | 删除 |

---

## 四、表单验证规则

| 字段 | 规则 | 说明 |
|------|------|------|
| configName | 必填 | 参数名称不能为空 |
| configKey | 必填 | 参数键名不能为空 |
| configValue | 必填 | 参数键值不能为空 |

---

**最后更新：** 2026-03-17  
**文档状态：** ✅ 完成
