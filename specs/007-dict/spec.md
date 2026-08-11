# 字典管理规格文档 (spec.md)

**模块编号：** 007-dict
**模块名称：** 字典管理 (Dict Management)
**版本：** 6.0.0
**最后更新：** 2026-08-10
**技术栈：** Vue 3 + TypeScript + Element Plus + Vite

---

## 一、模块概述

### 1.1 业务定位

字典管理是 RuoYi-Vue-Plus 系统管理域的核心模块之一，用于维护系统中频繁使用的固定数据（如性别、状态、类型等下拉选项）。字典模块采用 **主从（Master-Detail）双面板架构**：

- **字典类型（Dict Type）**：定义一组字典数据的分类标识，如 `sys_user_sex`（用户性别）、`sys_normal_disable`（系统开关）。每种类型拥有唯一的 type key。
- **字典数据（Dict Data）**：隶属于某个字典类型的键值对列表，如性别字典包含 `0=男`、`1=女`、`2=未知`。每条数据支持标签样式（listClass）和自定义 CSS（cssClass），可在 `<dict-tag>` 组件中渲染为 Element Plus Tag。

字典数据被系统内几乎所有模块消费（通过 `<dict-tag>` 组件或 Pinia dict store），因此模块提供 **缓存刷新** 功能来同步后端字典变更。

### 1.2 模块范围

本模块覆盖字典类型与字典数据的完整生命周期管理：

- 字典类型的分页查询、搜索（按名称/类型）、新增、编辑、删除、批量删除、导出
- 字典数据的分页查询（按选中类型 + 标签模糊搜索）、新增、编辑、删除、批量删除、导出
- 字典类型的选中联动：点击左侧类型 → 右侧自动加载该类型的数据列表
- 刷新字典缓存：清除后端 Redis 缓存 + 前端 Pinia store 缓存
- 字典数据在列表中以 Tag 标签形式预览（listClass / cssClass 样式）
- 字典数据在系统全局通过 `<dict-tag>` 组件渲染

### 1.3 用户故事

- 作为管理员，我可以查看字典类型列表，按名称或类型 key 搜索，以便快速定位某个字典分类。
- 作为管理员，我可以新增字典类型，定义其名称和唯一类型标识（如 `sys_user_sex`），以便创建新的字典分类。
- 作为管理员，我可以编辑或删除字典类型，以便维护字典分类的准确性。
- 作为管理员，我可以点击某个字典类型，在右侧面板查看该类型下的所有字典数据条目。
- 作为管理员，我可以为某个字典类型新增数据条目，填写标签、键值、排序、样式等信息，以便定义该字典的可选值。
- 作为管理员，我可以编辑或删除字典数据条目，以便维护字典选项的正确性。
- 作为管理员，我可以点击"刷新缓存"按钮来同步后端字典变更到前端缓存，以便系统其他模块立即看到最新的字典数据。

---

## 二、功能需求 (FR)

### FR-DICT-001：字典类型列表查询与搜索

系统 MUST 提供字典类型的分页列表查询功能，包含以下筛选条件：

| 筛选字段 | 类型 | 说明 |
|----------|------|------|
| dictName | 文本输入 | 字典名称，模糊匹配 |
| dictType | 文本输入 | 字典类型 key，模糊匹配 |

查询结果以分页表格形式展示，包含以下列：

| 列 | 字段 | 说明 |
|----|------|------|
| 选择框 | — | 多选 checkbox，用于批量操作 |
| 字典名称 | dictName | 字典的中文名称，如"用户性别" |
| 字典类型 | dictType | 字典类型唯一 key，如 `sys_user_sex`，可点击选中 |
| 备注 | remark | 备注信息 |
| 创建时间 | createTime | 创建时间（格式化显示） |
| 操作 | — | 修改、删除按钮 |

### FR-DICT-002：字典类型新增

系统 MUST 支持通过弹窗表单新增字典类型。

**表单字段：**

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| dictName | 文本输入 | 是 | 字典名称 |
| dictType | 文本输入 | 是 | 字典类型 key，最大 100 字符，tooltip 提示"数据存储中的Key值，如：sys_user_gender" |
| remark | 文本域 | 否 | 备注 |

**交互规则：**
- 点击"新增"按钮 → 弹出"添加字典类型"对话框，宽度 500px
- 表单必填项校验（dictName、dictType）
- 提交时前端校验通过后调用 addType 接口
- 提交成功后关闭对话框，刷新类型列表，显示"操作成功"

### FR-DICT-003：字典类型编辑

系统 MUST 支持通过弹窗表单编辑已有字典类型。

**交互规则：**
- 点击行内"修改"按钮或选中单条记录后点击工具栏"修改"按钮
- 先调用 `getType(dictId)` 获取详情，回填到表单
- 弹窗标题为"修改字典类型"
- 根据 form.dictId 是否存在自动选择 addType / updateType
- 修改成功后刷新列表

### FR-DICT-004：字典类型删除

系统 MUST 支持单条删除和批量删除。

**交互规则：**
- 删除前弹出确认：`是否确认删除字典编号为"<dictIds>"的数据项？`
- 调用 `delType(dictIds)` 接口
- 支持批量：表格多选 → 工具栏"删除"按钮
- 支持单条：行内操作按钮
- 删除成功后刷新列表，显示"删除成功"

### FR-DICT-005：字典类型选中联动（Master-Detail）

系统 MUST 支持点击字典类型行 → 右侧字典数据面板自动加载该类型的字典数据。

**交互规则：**
- 点击表格中的字典类型行（或类型列的 `<span>` 链接） → 该行高亮选中
- 右侧面板自动切换上下文：显示 `{dictName} / {dictType}` 副标题
- 右侧自动调用 `listData({ dictType, pageNum: 1, pageSize: 10, dictLabel: '' })` 加载数据
- 未选中任何类型时，右侧面板按钮全部禁用，搜索输入框禁用
- 页面首次加载时，自动选中类型列表的第一条记录

### FR-DICT-006：字典数据列表查询与搜索

系统 MUST 提供字典数据的分页列表查询功能。

**筛选条件：**

| 筛选字段 | 类型 | 说明 |
|----------|------|------|
| dictLabel | 文本输入 | 字典标签，模糊匹配 |
| dictType | 隐式传递 | 由选中类型决定，用户不可见 |

**表格列：**

| 列 | 字段 | 说明 |
|----|------|------|
| 选择框 | — | 多选 checkbox |
| 字典标签 | dictLabel | 显示标签文字。若 listClass 为 default/空且 cssClass 为空，显示为纯文本；否则以 el-tag 组件渲染 |
| 字典键值 | dictValue | 字典数据的 value，如 "0"、"1" |
| 字典排序 | dictSort | 排序号（数值） |
| 备注 | remark | 备注 |
| 创建时间 | createTime | 创建时间（格式化显示） |
| 操作 | — | 修改、删除按钮 |

### FR-DICT-007：字典数据新增

系统 MUST 支持通过弹窗表单新增字典数据条目。

**表单字段：**

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| dictType | 文本（只读） | — | 所属字典类型 key，由选中类型自动填充，不可编辑 |
| dictLabel | 文本输入 | 是 | 数据标签（显示文本） |
| dictValue | 文本输入 | 是 | 数据键值（存储值） |
| cssClass | 文本输入 | 否 | 自定义样式类名 |
| listClass | 下拉选择 | 否 | 回显样式，选项：default/primary/success/info/warning/danger |
| dictSort | 数字输入 | 是 | 显示排序，最小值 0 |
| remark | 文本域 | 否 | 备注 |

**交互规则：**
- 点击"新增"时，若未选中字典类型 → 弹出警告"请先选择字典"
- 表单 dictType 自动填充为 currentDict.dictType
- listClass 默认值 `'primary'`
- dictSort 默认值 `0`
- 提交成功后调用 `useDictStore().removeDict(dictType)` 清除该类型的本地缓存

### FR-DICT-008：字典数据编辑

系统 MUST 支持通过弹窗表单编辑已有字典数据条目。

**交互规则：**
- 点击行内"修改"或选中后工具栏"修改"
- 调用 `getData(dictCode)` 获取详情并回填
- 弹窗标题为"修改字典数据"
- 修改成功后清除该类型的本地字典缓存

### FR-DICT-009：字典数据删除

系统 MUST 支持单条删除和批量删除。

**交互规则：**
- 确认提示：`是否确认删除字典编码为"<dictCodes>"的数据项？`
- 删除成功后刷新数据列表，清除该类型的本地字典缓存

### FR-DICT-010：刷新缓存

系统 MUST 提供字典缓存刷新功能。

**交互规则：**
- 点击工具栏"刷新缓存"按钮
- 调用 `refreshCache()` 接口（`DELETE /system/dict/type/refreshCache`）
- 成功后调用 `useDictStore().cleanDict()` 清除前端所有字典缓存
- 显示"刷新成功"提示
- 需要 `system:dict:remove` 权限

### FR-DICT-011：数据导出

系统 MUST 支持字典类型和字典数据的 Excel 导出。

**交互规则：**
- 字典类型导出：`POST system/dict/type/export`，携带 typeQueryParams，文件名 `dict_<timestamp>.xlsx`
- 字典数据导出：`POST system/dict/data/export`，携带 dataQueryParams，文件名 `dict_data_<timestamp>.xlsx`
- 需要 `system:dict:export` 权限
- 字典数据导出需先选中类型，否则提示"请先选择字典"

### FR-DICT-012：搜索面板折叠

系统 MUST 支持搜索面板的折叠/展开切换。

**交互规则：**
- 左侧类型面板和右侧数据面板各有一个可折叠的搜索区域
- 通过点击面板标题栏区域（panel-heading）切换 `showTypeSearch` / `showDataSearch`
- 折叠时通过 CSS transition 动画平滑隐藏（max-height + opacity）

---

## 三、数据模型

### 3.1 DictTypeVO（字典类型视图对象）

```typescript
interface DictTypeVO extends BaseEntity {
  dictId: number | string;   // 主键
  dictName: string;           // 字典名称
  dictType: string;           // 字典类型 key（唯一）
  remark: string;             // 备注
}
```

继承自 `BaseEntity`：`createBy`, `createDept`, `createTime`, `updateBy`, `updateTime`

### 3.2 DictTypeForm（字典类型表单）

```typescript
interface DictTypeForm {
  dictId: number | string | undefined;
  dictName: string;
  dictType: string;
  remark: string;
}
```

### 3.3 DictTypeQuery（字典类型查询参数）

```typescript
interface DictTypeQuery extends PageQuery {
  dictName: string;
  dictType: string;
}
```

### 3.4 DictDataVO（字典数据视图对象）

```typescript
interface DictDataVO extends BaseEntity {
  dictCode: string;          // 字典编码（主键）
  dictLabel: string;         // 字典标签（显示值）
  dictValue: string;         // 字典键值（存储值）
  cssClass: string;          // 自定义样式类名
  listClass: ElTagType;      // 回显样式（default/primary/success/info/warning/danger）
  dictSort: number;          // 排序号
  remark: string;            // 备注
}
```

### 3.5 DictDataForm（字典数据表单）

```typescript
interface DictDataForm {
  dictType?: string;                      // 所属类型 key（只读，由选中类型自动赋值）
  dictCode: string | undefined;
  dictLabel: string;
  dictValue: string;
  cssClass: string;
  listClass: ElTagType;
  dictSort: number;
  remark: string;
}
```

### 3.6 DictDataQuery（字典数据查询参数）

```typescript
interface DictDataQuery extends PageQuery {
  dictName: string;
  dictType: string;         // 由选中类型自动赋值
  dictLabel: string;
}
```

### 3.7 DictDataOption（字典选项，全局类型）

```typescript
interface DictDataOption {
  label: string;
  value: string;
  elTagType?: ElTagType;
  elTagClass?: string;
}
```

此类型是 Pinia dict store 的缓存单元，也是 `<dict-tag>` 组件的 options prop 类型。`elTagType` 和 `elTagClass` 分别对应数据库中的 `listClass` 和 `cssClass`。

---

## 四、权限控制

| 权限标识 | 控制范围 |
|----------|----------|
| `system:dict:add` | 类型新增按钮 + 数据新增按钮（工具栏） |
| `system:dict:edit` | 类型修改按钮 + 数据修改按钮（工具栏 + 行操作） |
| `system:dict:remove` | 类型删除按钮 + 数据删除按钮 + 刷新缓存按钮（工具栏 + 行操作） |
| `system:dict:export` | 类型导出按钮 + 数据导出按钮（工具栏） |
| `system:dict:query` | 菜单可见性（由后端菜单接口控制，前端不直接使用） |

权限通过 `v-hasPermi` 指令控制：

```html
<el-button v-hasPermi="['system:dict:add']" @click="handleTypeAdd">新增</el-button>
<el-button v-hasPermi="['system:dict:edit']" :disabled="typeSingle" @click="handleTypeUpdate()">修改</el-button>
<el-button v-hasPermi="['system:dict:remove']" :disabled="typeMultiple" @click="handleTypeDelete()">删除</el-button>
<el-button v-hasPermi="['system:dict:export']" @click="handleTypeExport">导出</el-button>
<el-button v-hasPermi="['system:dict:remove']" @click="handleRefreshCache">刷新缓存</el-button>
```

**按钮禁用逻辑：**
- 修改按钮：未选中任何记录时禁用（`typeSingle` = `selection.length !== 1`）
- 删除按钮：未选中任何记录时禁用（`typeMultiple` = `selection.length === 0`）
- 右侧面板所有数据操作按钮：未选中字典类型时禁用（`!hasCurrentDict`）

---

## 五、API 端点

### 5.1 字典类型 API

| 方法 | 路径 | 用途 |
|------|------|------|
| GET | `/system/dict/type/list` | 分页查询字典类型列表 |
| GET | `/system/dict/type/{dictId}` | 查询单个字典类型详情 |
| GET | `/system/dict/type/optionselect` | 字典类型下拉选择列表 |
| POST | `/system/dict/type` | 新增字典类型 |
| PUT | `/system/dict/type` | 修改字典类型 |
| DELETE | `/system/dict/type/{dictId}` | 删除字典类型（支持批量，逗号分隔） |
| DELETE | `/system/dict/type/refreshCache` | 刷新字典缓存 |
| POST | `/system/dict/type/export` | 导出字典类型 Excel |

### 5.2 字典数据 API

| 方法 | 路径 | 用途 |
|------|------|------|
| GET | `/system/dict/data/list` | 分页查询字典数据列表（需传 dictType） |
| GET | `/system/dict/data/type/{dictType}` | 根据类型查询所有字典数据（不含分页，供缓存使用） |
| GET | `/system/dict/data/{dictCode}` | 查询单个字典数据详情 |
| POST | `/system/dict/data` | 新增字典数据 |
| PUT | `/system/dict/data` | 修改字典数据 |
| DELETE | `/system/dict/data/{dictCode}` | 删除字典数据（支持批量） |
| POST | `/system/dict/data/export` | 导出字典数据 Excel |

---

## 六、非功能性需求

### 6.1 性能

- 字典类型和数据的列表查询 SHOULD 在 2 秒内返回并展示
- 字典数据缓存 SHOULD 在首次请求后存入 Pinia store，后续使用不重复请求
- 编辑时回填数据 SHOULD 在 1 秒内完成（含一次详情 API 请求）

### 6.2 可用性

- 列表加载时 MUST 显示 loading 状态（`v-loading`）
- 增删改操作完成后 MUST 提供明确的成功提示（`modal.msgSuccess`）
- 表单提交前 MUST 进行前端必填项校验（`ElFormRules`）
- 删除操作前 MUST 弹出确认对话框（`modal.confirm`）
- 搜索区域 MUST 支持折叠/展开（`showTypeSearch` / `showDataSearch` toggle）
- 未选中类型时，数据面板所有交互控件 MUST 置灰禁用
- 字典数据修改/删除成功后 MUST 清除该类型的本地缓存

### 6.3 安全性

- 所有操作按钮 MUST 受权限指令控制（`v-hasPermi`）
- 字典类型 key 唯一性 MUST 由后端保证
- 缓存刷新 MUST 需要 `system:dict:remove` 权限
- 输入内容 MUST 通过 Vue 模板自动转义（XSS 防护）

### 6.4 响应式布局

- DESKTOP（lg ≥ 1200px）：类型面板和数据面板并排，各占 12/24 列宽
- MOBILE（xs < 768px）：两个面板各占满宽（24 列），垂直堆叠

---

## 七、附录

### 7.1 DictTag 组件（全局字典渲染）

`<dict-tag>` 组件（`src/components/DictTag/index.vue`）是字典数据在系统中的统一渲染入口：

- 接收 `options: DictDataOption[]`（来自 dict store）和 `value: string | number | Array<string | number>`
- 根据 `elTagType`（对应数据库 `listClass`）和 `elTagClass`（对应 `cssClass`）决定渲染为纯文本还是 `<el-tag>`
- 支持单值和多值（逗号分隔或数组）匹配
- 未匹配的值通过 `showValue` prop 控制是否以纯文本回退显示

### 7.2 Pinia Dict Store（字典缓存机制）

`useDictStore`（`src/store/modules/dict.ts`）使用 `Map<string, DictDataOption[]>` 维护字典缓存：

- `getDict(key)` — 获取缓存
- `setDict(key, value)` — 写入缓存
- `removeDict(key)` — 清除单个字典的缓存
- `cleanDict()` — 清空所有缓存

当字典数据发生增删改时，对应的 `removeDict(dictType)` 被调用以确保缓存一致性。刷新缓存时调用 `cleanDict()` 全部清除。

### 7.3 字典依赖关系

本模块为 **生产者**，不依赖其他业务模块。它被系统内几乎所有模块消费（通过 `<dict-tag>` 或 `useDict` composable）：

| 消费模块 | 使用的字典 | 用途 |
|----------|-----------|------|
| 用户管理 | `sys_user_sex` | 用户性别选项 |
| 角色/岗位/参数管理 | `sys_normal_disable` | 状态开关（正常/停用） |
| 菜单管理 | `sys_show_hide`, `sys_normal_disable` | 菜单显隐、状态 |
| 通知公告 | `sys_notice_type`, `sys_notice_status` | 公告类型、状态 |
| 操作日志 | `sys_oper_type`, `sys_common_status` | 操作类型、业务状态 |

---

**文档维护者：** RuoYi-Vue-Plus 开发团队
**对应计划文档：** `specs/007-dict/plan.md`
**对应测试用例：** `specs/007-dict/test-cases.md`
