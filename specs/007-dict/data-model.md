# 007-字典管理 - 数据模型

**模块编号：** 007  
**模块名称：** 字典管理  
**版本：** 1.0 (plus-ui)  
**最后更新：** 2026-03-17

---

## 一、核心数据表

### 1.1 字典类型表 (sys_dict_type)

**表名：** `sys_dict_type`

| 字段名 | 类型 | 长度 | 必填 | 默认值 | 说明 |
|-------|------|------|------|--------|------|
| dict_id | BIGINT | - | YES | - | 字典 ID（主键） |
| tenant_id | VARCHAR | 20 | NO | '000000' | 租户编号 |
| dict_name | VARCHAR | 100 | YES | - | 字典名称 |
| dict_type | VARCHAR | 100 | YES | - | 字典类型 |
| del_flag | CHAR | 1 | NO | '0' | 删除标志 |
| create_by | BIGINT | - | NO | NULL | 创建者 |
| create_time | DATETIME | - | NO | NULL | 创建时间 |
| update_by | BIGINT | - | NO | NULL | 更新者 |
| update_time | DATETIME | - | NO | NULL | 更新时间 |
| remark | VARCHAR | 500 | NO | - | 备注 |

**索引：** 
- PRIMARY KEY (`dict_id`)
- UNIQUE KEY `uk_dict_type` (`dict_type`)

**约束：**
- `dict_type` 唯一

### 1.2 字典数据表 (sys_dict_data)

| 字段名 | 类型 | 说明 |
|-------|------|------|
| dict_code | BIGINT | 字典编码（主键） |
| dict_sort | INT | 字典排序 |
| dict_label | VARCHAR | 字典标签 |
| dict_value | VARCHAR | 字典键值 |
| dict_type | VARCHAR | 字典类型（外键） |
| css_class | VARCHAR | 样式属性 |
| list_class | VARCHAR | 表格样式 |
| is_default | CHAR | 是否默认 |
| status | CHAR | 状态 |
| remark | VARCHAR | 备注 |

---

## 二、前端数据对象

### 2.1 DictTypeVO (视图对象)

```typescript
export interface DictTypeVO extends BaseEntity {
  dictId: number | string;
  dictName: string;
  dictType: string;
  remark: string;
}
```

### 2.2 DictTypeForm (表单对象)

```typescript
export interface DictTypeForm {
  dictId: number | string | undefined;
  dictName: string;
  dictType: string;
  remark: string;
}
```

### 2.3 DictTypeQuery (查询对象)

```typescript
export interface DictTypeQuery extends PageQuery {
  dictName: string;
  dictType: string;
}
```

---

## 三、数据状态说明

### 3.1 删除标志 (delFlag)

| 值 | 说明 |
|---|------|
| 0 | 存在 |
| 1 | 删除 |

---

## 四、表单验证规则

| 字段 | 规则 | 说明 |
|------|------|------|
| dictName | 必填 | 字典名称不能为空 |
| dictType | 必填 | 字典类型不能为空 |

---

## 五、字典数据属性说明

| 属性 | 说明 | 用途 |
|------|------|------|
| dictLabel | 字典标签 | 前端显示文本 |
| dictValue | 字典键值 | 后端存储值 |
| cssClass | 样式属性 | 前端样式扩展 |
| listClass | 表格样式 | 表格列样式 |
| isDefault | 是否默认 | 默认选中项 |

---

**最后更新：** 2026-03-17  
**文档状态：** ✅ 完成
