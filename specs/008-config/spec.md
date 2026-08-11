# 008-参数配置 - 功能规格 (spec.md)

**模块编号：** 008
**模块名称：** 参数配置 (Config Management)
**所属模块：** 系统管理 (System)
**版本：** 6.0.0 (plus-ui)
**最后更新：** 2026-08-10

---

## 一、模块概述

### 1.1 定位

参数配置是 RuoYi-Vue-Plus-UI 系统管理模块的子模块，为管理员提供系统级动态参数的集中管理界面。系统参数以键值对形式存储在后端，前端通过 Axios 与 REST API 通信，支持参数的新增、修改、删除、按类型筛选切换、列表内联编辑以及缓存刷新。所有操作受基于权限标识的按钮级权限控制。

v6 版本相比 v5 简化了交互：将系统内置/自定义类型的筛选从搜索表单的 select 下拉改为左侧 el-tabs 竖向标签页切换，取消了创建时间范围筛选，新增了参数键值的内联编辑能力（表格内直接修改后通过 `updateConfigByKey` 接口提交），搜索面板支持折叠展开，样式方案由 Tailwind CSS 切换为 UnoCSS (Wind3)。删除操作仅支持单行删除，不再支持批量多选。

### 1.2 解决的问题

- 管理员需要一个统一的界面来维护系统运行时动态参数（如初始密码、验证码开关、OSS 预览开关等）
- 参数需要按"系统内置"和"自定义配置"两类进行分组查看和管理
- 参数键值需要支持快速修改，无需打开弹窗即可在表格中直接编辑提交
- 参数修改后缓存不会自动同步，需要提供手动刷新缓存的入口
- 参数数据需要支持导出为 Excel 文件

### 1.3 范围

**包含：**
- 参数分页列表查询（支持按参数名称、参数键名模糊搜索，按系统内置类型分 tab 切换）
- 参数新增 / 修改（el-dialog 弹窗表单，含参数名称、参数键名、参数键值、系统内置、备注字段）
- 参数键值内联编辑（表格行内 el-input，blur 或 Enter 触发 `updateConfigByKey` 确认保存）
- 参数单行删除（含二次确认对话框）
- 参数数据导出 Excel
- 系统参数缓存手动刷新
- 权限控制（v-hasPermi 指令驱动操作按钮可见性）

**不包含：**
- 后端接口实现与数据库表设计
- 参数值按 key 查询的公共组件封装
- 批量删除功能（v6 版本未实现多选）
- 参数键名的前端格式正则校验（由后端负责唯一性校验）

---

## 二、用户故事

### US-008-01：管理员管理参数列表
作为**管理员**，我可以在参数配置页面通过搜索条件（参数名称、参数键名）筛选参数，通过左侧标签页按系统内置类型（全部 / 系统内置 / 自定义配置）切换视图，查看分页的参数数据表格，以便快速定位和管理系统参数。

### US-008-02：管理员新增参数
作为**管理员**，我可以点击"新增"按钮打开弹窗，填写参数名称、参数键名、参数键值等必填字段后提交，以便向系统添加新的运行参数。

### US-008-03：管理员修改参数
作为**管理员**，我可以点击表格行操作列的编辑按钮，在弹窗中修改参数的各项信息并提交，以便更新参数配置。我也可以在表格中直接修改参数键值列的内联输入框，按 Enter 或失焦后确认保存，以便快速调整参数值。

### US-008-04：管理员删除参数
作为**管理员**，我可以点击表格行操作列的删除按钮，经二次确认后删除某个自定义参数，以便清理不再使用的配置项。系统内置参数（configType=Y）由后端保护，前端不额外限制。

### US-008-05：管理员刷新缓存
作为**管理员**，我可以在修改参数后点击"刷新缓存"按钮，调用后端接口使参数变更立即生效，以便避免因缓存导致的数据不一致。

---

## 三、功能详细设计

### 3.1 参数列表 (FR-008-001)

**页面路径：** `/system/config`

**搜索条件（可折叠）：**
| 字段 | 类型 | 说明 |
|------|------|------|
| configName | el-input | 参数名称，模糊匹配 |
| configKey | el-input | 参数键名，模糊匹配 |

**类型分类筛选（左侧标签页）：**
| Tab | 值 | 说明 |
|-----|-----|------|
| 全部 | '' | 显示所有参数 |
| 系统内置 | 'Y' | 仅显示系统内置参数 |
| 自定义配置 | 'N' | 仅显示自定义参数 |

**表格列：**
| 列名 | 字段 | 宽度 | 特性 |
|------|------|------|------|
| 参数名称 | configName | min 160px | 纯文本 |
| 参数键名 | configKey | min 160px | 纯文本 |
| 参数键值 | configValue | min 160px | el-input 内联编辑，blur/Enter 触发保存 |
| 备注 | remark | min 180px | show-overflow-tooltip，空值时显示 '-' |
| 操作 | - | 80px | 编辑按钮 + 删除按钮 |

**分页：** pagination 组件，默认每页 10 条。

**权限标识：** `system:config:list`

### 3.2 新增参数 (FR-008-002)

**入口：** 表格面板 header 的"新增"按钮（权限：`system:config:add`）

**表单字段：**
| 字段 | 组件 | 必填 | 验证规则 |
|------|------|------|---------|
| 参数名称 | el-input | 是 | 不能为空 |
| 参数键名 | el-input | 是 | 不能为空 |
| 参数键值 | el-input (type="textarea") | 是 | 不能为空 |
| 系统内置 | el-radio-group | 否 | 默认 'Y'，选项来自 sys_yes_no 字典 |
| 备注 | el-input (type="textarea") | 否 | - |

**提交逻辑：** 表单验证通过后，调用 `addConfig(form)`，成功后关闭弹窗并刷新列表。

**权限标识：** `system:config:add`

### 3.3 修改参数 (FR-008-003)

**入口：** 表格行操作列"编辑"按钮（权限：`system:config:edit`）

**行为：** 点击后调用 `getConfig(configId)` 获取参数详情，将数据回填至表单弹窗，弹窗标题为"修改参数"。编辑模式下 `configId` 有值，提交时调用 `updateConfig(form)`。

**权限标识：** `system:config:edit`

### 3.4 参数键值内联编辑 (FR-008-004)

**入口：** 表格中参数键值列的 el-input 内联输入框

**行为：**
1. 用户修改表格行内的参数键值输入框内容
2. 输入框失焦（blur）或按 Enter 键触发 `handleInlineSave`
3. 弹出 ElMessageBox 确认对话框：`确认要保存对参数"{configKey}"的修改吗？`
4. 用户确认后调用 `updateConfigByKey(configKey, configValue)` 提交
5. 成功后提示"修改成功"，无需刷新列表

**权限控制：** 无独立权限标识，依赖 `system:config:edit`

### 3.5 删除参数 (FR-008-005)

**入口：** 表格行操作列"删除"按钮（权限：`system:config:remove`）

**行为：**
1. 点击后弹出 ElMessageBox 确认对话框
2. 用户确认后调用 `delConfig(configId)`
3. 删除成功后刷新列表并提示"删除成功"

**注意：** v6 版本仅支持单行删除，不支持批量多选删除。系统内置参数（configType=Y）由后端校验拒绝删除。

**权限标识：** `system:config:remove`

### 3.6 刷新缓存 (FR-008-006)

**入口：** 表格面板 header 的"刷新缓存"按钮（权限：`system:config:remove`）

**行为：** 调用 `refreshCache()`（`DELETE /system/config/refreshCache`），成功后提示"刷新缓存成功"。

注意该功能与删除共用同一个权限标识 `system:config:remove`。

**权限标识：** `system:config:remove`

### 3.7 数据导出 (FR-008-007)

**入口：** 表格面板 header 的"导出"按钮（权限：`system:config:export`）

**行为：** 调用 `requestDownload('system/config/export', queryParams)`，文件名格式 `config_{timestamp}.xlsx`，将当前查询条件下的参数数据导出为 Excel。

**权限标识：** `system:config:export`

---

## 四、权限设计

### 4.1 权限标识清单

| 权限标识 | 权限名称 | 作用范围 |
|---------|---------|---------|
| `system:config:list` | 参数查询 | 页面访问、列表查询 |
| `system:config:add` | 参数新增 | "新增"按钮可见性 |
| `system:config:edit` | 参数修改 | "编辑"按钮可见性、内联编辑权限 |
| `system:config:remove` | 参数删除 / 缓存刷新 | "删除"按钮可见性、"刷新缓存"按钮可见性 |
| `system:config:export` | 导出参数 | "导出"按钮可见性 |

---

## 五、数据模型

详见类型定义文件 `src/api/system/config/types.ts`：

### 5.1 ConfigVO（视图对象）
```typescript
interface ConfigVO extends BaseEntity {
  configId: number | string;
  configName: string;
  configKey: string;
  configValue: string;
  configType: string;
  remark: string;
}
```

### 5.2 ConfigForm（表单对象）
```typescript
interface ConfigForm {
  configId: number | string | undefined;
  configName: string;
  configKey: string;
  configValue: string;
  configType: string;
  remark: string;
}
```

### 5.3 ConfigQuery（查询对象）
```typescript
interface ConfigQuery extends PageQuery {
  configName: string;
  configKey: string;
  configType: string;
}
```

**configType 枚举值：**
| 值 | 含义 |
|---|------|
| 'Y' | 系统内置 |
| 'N' | 自定义配置 |

---

## 六、业务规则

1. **参数键名唯一性：** configKey 在全系统必须唯一，由后端校验
2. **内置参数保护：** 系统内置参数（configType=Y）由后端拒绝删除，前端不额外拦截
3. **缓存同步：** 参数修改后不会自动刷新缓存，需手动点击"刷新缓存"按钮使变更立即生效
4. **表单必填校验：** 参数名称、参数键名、参数键值三者均为必填
5. **内联编辑确认：** 每次内联修改参数键值均需弹窗二次确认后提交

---

## 七、v6 相比 v5 关键变更

| 变更项 | v5 | v6 |
|--------|-----|-----|
| 类型筛选 | 搜索表单 select 下拉 | 左侧 el-tabs 竖向标签页 |
| 创建时间筛选 | 支持 | 移除 |
| 搜索面板 | 始终展开 | 可折叠（useSearchToggle） |
| 内联编辑 | 不支持 | 表格内直接编辑 configValue 并提交 |
| 批量删除 | 支持多选 | 仅支持单行删除 |
| 脚本语法 | Options API | `<script setup>` + Composition API |
| 逻辑抽象 | 页面内联 | composable hooks（useLoading, useFormDialog, useSearchReset, useSearchToggle） |
| 样式方案 | Tailwind CSS | UnoCSS (Wind3) |
| 构建工具 | Vite 4 | Vite 8.1.5 + Rolldown |

---

**文档状态：** ✅ 完成
