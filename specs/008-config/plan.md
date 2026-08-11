# 008-参数配置 - 技术方案 (plan.md)

**模块编号：** 008
**模块名称：** 参数配置 (Config Management)
**版本：** 6.0.0 (plus-ui)
**最后更新：** 2026-08-10
**对应规格：** [spec.md](./spec.md)

---

## 一、技术上下文

### 1.1 运行时环境

| 项目 | 说明 |
|------|------|
| 运行平台 | 浏览器端 SPA（Vue 3 单页应用） |
| 构建工具 | Vite 8.1.5 + Rolldown |
| 开发环境 | Node.js >= 20.19.0, pnpm >= 10.0.0 |
| 后端 API | RuoYi-Vue-Plus v6.0.0, 基础路径由 `VITE_APP_BASE_API` 环境变量指定 |
| 样式方案 | UnoCSS (Wind3)，替代 v5 的 Tailwind CSS |

### 1.2 关键依赖

| 依赖 | 版本 | 在本模块中的作用 |
|------|------|----------------|
| Vue 3 | 3.5.40 | Composition API + `<script setup name="Config">` 语法 |
| TypeScript | ^6.0.3 | 类型定义（ConfigVO / ConfigForm / ConfigQuery）与编译期检查 |
| Element Plus | 2.14.3 | el-card, el-form, el-table, el-dialog, el-tabs, el-input, el-radio-group, el-pagination |
| Axios | 1.18.1 | HTTP 请求（通过 `@/utils/request` 封装） |

### 1.3 项目内部依赖

| 模块 | 用途 |
|------|------|
| `@/api/system/config/index.ts` | 封装的 8 个 API 函数 |
| `@/api/system/config/types.ts` | 3 个 TypeScript 接口定义 |
| `@/hooks/async/useLoading` | 列表加载状态管理（loading ref + withLoading 包装器） |
| `@/hooks/dialog/useFormDialog` | 弹窗生命周期管理（openDialog / showDialog / closeDialog / resetForm） |
| `@/hooks/form/useSearchReset` | 搜索表单重置逻辑（重置 queryParams 并触发查询） |
| `@/hooks/form/useSearchToggle` | 搜索面板折叠/展开状态 |
| `@/utils/dict` | 字典数据获取（sys_yes_no） |
| `@/utils/request` | Axios 实例封装 + download 函数 |
| `@/plugins/modal` | ElMessageBox 二次确认 + ElMessage 消息提示封装 |
| `@/directives/hasPermi` | v-hasPermi 指令，驱动按钮级权限控制 |

---

## 二、宪法合规检查

| 宪法原则 | 状态 | 说明 |
|---------|------|------|
| 简单优于复杂 | ✅ | 单页面实现所有 CRUD，内联编辑和弹窗编辑两种修改路径清晰不混淆 |
| 约定优于配置 | ✅ | API 函数命名遵循 `list`/`get`/`add`/`update`/`del` 前缀约定，文件路径符合模块目录结构 |
| TypeScript 优先 | ✅ | 所有 API 函数参数/返回值、reactive 数据、ref 变量均有明确类型 |
| Composition API 优先 | ✅ | 全部使用 `<script setup>` 语法，4 个 composable hooks 复用通用逻辑 |
| 安全优于便利 | ✅ | 删除操作有二次确认，内联编辑有确认对话框，权限指令覆盖所有操作按钮 |
| 权限驱动 | ✅ | v-hasPermi 指令控制增删改查导出缓存刷新按钮，权限标识与后端一致 |
| 组件化设计 | ✅ | 搜索面板、表格面板按卡片分区；弹窗独立；hooks 抽离通用逻辑 |

---

## 三、文件清单

```
src/
├── api/
│   └── system/
│       └── config/
│           ├── index.ts          # 8 个 API 函数
│           └── types.ts          # ConfigVO / ConfigForm / ConfigQuery 类型定义
└── views/
    └── system/
        └── config/
            └── index.vue         # 参数配置页面（346 行，含模板 + 脚本 + 样式）
```

**总文件数：** 3 个源文件

---

## 四、架构分解

### 4.1 API 层

**文件：** `src/api/system/config/index.ts`

| 函数 | 方法 | URL | 说明 |
|------|------|-----|------|
| `listConfig(query)` | GET | `/system/config/list` | 分页查询参数列表 |
| `getConfig(configId)` | GET | `/system/config/{configId}` | 获取单个参数详情 |
| `getConfigKey(configKey)` | GET | `/system/config/configKey/{configKey}` | 根据键名查参数值 |
| `addConfig(data)` | POST | `/system/config` | 新增参数 |
| `updateConfig(data)` | PUT | `/system/config` | 修改参数 |
| `updateConfigByKey(key, value)` | PUT | `/system/config/updateByKey` | 根据键名修改参数值 |
| `delConfig(configId)` | DELETE | `/system/config/{configId}` | 删除参数 |
| `refreshCache()` | DELETE | `/system/config/refreshCache` | 刷新参数缓存 |

**类型文件：** `src/api/system/config/types.ts`
- `ConfigVO extends BaseEntity` —— 视图对象，含 `configId`, `configName`, `configKey`, `configValue`, `configType`, `remark`
- `ConfigForm` —— 表单对象，`configId` 为 `number | string | undefined`，其余同 ConfigVO
- `ConfigQuery extends PageQuery` —— 查询参数，含 `configName`, `configKey`, `configType`

### 4.2 视图层

**文件：** `src/views/system/config/index.vue`（346 行）

#### 4.2.1 组件结构

```
index.vue
├── 搜索面板（el-card + el-form，可折叠）
│   ├── 参数名称输入框（configName）
│   ├── 参数键名输入框（configKey）
│   ├── 搜索按钮
│   └── 重置按钮
├── 表格面板（el-card）
│   ├── 表头工具栏
│   │   ├── 新增按钮（v-hasPermi: system:config:add）
│   │   ├── 导出按钮（v-hasPermi: system:config:export）
│   │   ├── 刷新缓存按钮（v-hasPermi: system:config:remove）
│   │   └── 右侧工具栏（right-toolbar，控制搜索面板折叠）
│   ├── 左侧标签页（el-tabs, tab-position="left"）
│   │   ├── 全部（configType = ''）
│   │   ├── 系统内置（configType = 'Y'）
│   │   └── 自定义配置（configType = 'N'）
│   ├── 数据表格（el-table）
│   │   ├── 参数名称列
│   │   ├── 参数键名列
│   │   ├── 参数键值列（内联 el-input，blur/Enter 触发保存）
│   │   ├── 备注列（show-overflow-tooltip）
│   │   └── 操作列（编辑 + 删除）
│   └── 分页组件（pagination）
└── 新增/编辑弹窗（el-dialog, 500px 宽）
    ├── 参数名称（el-input）
    ├── 参数键名（el-input）
    ├── 参数键值（el-input type="textarea"）
    ├── 系统内置（el-radio-group，选项来自 sys_yes_no 字典）
    ├── 备注（el-input type="textarea"）
    ├── 确定按钮
    └── 取消按钮
```

#### 4.2.2 数据流与状态管理

```
┌─────────────────────────────────────────────────────┐
│  reactive<PageData<ConfigForm, ConfigQuery>>         │
│  ├── form: ConfigForm          # 弹窗表单数据        │
│  ├── queryParams: ConfigQuery  # 搜索查询参数        │
│  └── rules: ElFormRules        # 表单验证规则        │
├─────────────────────────────────────────────────────┤
│  ref 响应式变量                                       │
│  ├── configList: ConfigVO[]    # 表格数据            │
│  ├── total: number             # 总记录数            │
│  ├── activeTab: string         # 当前选中的标签页     │
│  ├── loading: boolean          # 表格加载状态        │
│  └── showSearch: boolean       # 搜索面板可见性      │
├─────────────────────────────────────────────────────┤
│  composable hooks                                     │
│  ├── useLoading(true)          # loading + withLoading│
│  ├── useSearchToggle()         # showSearch          │
│  ├── useFormDialog({form, ...})# dialog + 表单重置    │
│  └── useSearchReset({...})     # resetQuery          │
├─────────────────────────────────────────────────────┤
│  字典数据                                             │
│  └── sys_yes_no (useDict)      # Y-是 / N-否         │
└─────────────────────────────────────────────────────┘
```

**查询流程：**
1. 页面 onMounted → `getList()`
2. `getList()` → `withLoading(async () => { listConfig(queryParams) })` → 写入 configList / total
3. `handleQuery()` → 重置 pageNum=1 → `getList()`
4. `handleTabChange(tab)` → 设置 configType → 重置 pageNum=1 → `getList()`
5. `resetQuery()` → useSearchReset → 重置 queryParams → `handleQuery()`

**新增流程：**
1. `handleAdd()` → `openDialog('添加参数')` → 弹窗打开，表单为空
2. 用户填写 → `submitForm()` → 表单 validate → `addConfig(form)` → 成功提示 → 关闭弹窗 → `getList()`

**修改流程（弹窗）：**
1. `handleUpdate(row)` → `resetForm()` → `getConfig(configId)` → 回填 form → `showDialog('修改参数')`
2. 用户修改 → `submitForm()` → validate → `updateConfig(form)` → 成功提示 → 关闭 → `getList()`

**修改流程（内联编辑）：**
1. 用户在表格 configValue 列修改输入框 → blur 或 Enter
2. `handleInlineSave(row)` → 校验 configKey 非空 → `modal.confirm('确认要保存...')`
3. 用户确认 → `updateConfigByKey(row.configKey, row.configValue)` → 成功提示

**删除流程：**
1. `handleDelete(row)` → `modal.confirm('是否确认删除...')`
2. 用户确认 → `delConfig(configId)` → 成功提示 → `getList()`

**缓存刷新流程：**
1. `handleRefreshCache()` → `refreshCache()` → 成功提示

**导出流程：**
1. `handleExport()` → `requestDownload('system/config/export', queryParams, filename)`

### 4.3 表单验证规则

| 字段 | 规则 | 触发时机 |
|------|------|---------|
| configName | `required: true`，message: '参数名称不能为空' | blur |
| configKey | `required: true`，message: '参数键名不能为空' | blur |
| configValue | `required: true`，message: '参数键值不能为空' | blur |

验证由 `configFormRef.value?.validate()` 在 `submitForm` 中手动触发。

### 4.4 缓存刷新机制

缓存刷新是一个独立的后端操作：
- **触发时机：** 管理员手动点击"刷新缓存"按钮
- **前端行为：** 调用 `refreshCache()` → `DELETE /system/config/refreshCache`
- **影响范围：** 后端清空并重建 `sys_config` 相关的内存缓存，下次查询参数时从数据库重新加载
- **前端不感知：** 刷新缓存后前端不自动拉取列表，仅提示成功。管理员如果之前做了内联编辑未点刷新，缓存仍为旧值
- **权限：** 与删除操作共用 `system:config:remove`

---

## 五、依赖关系

| 模块 | 关系 | 说明 |
|------|------|------|
| 字典管理 | 弱依赖 | 使用 `sys_yes_no` 字典渲染系统内置 radio 选项 |

---

## 六、风险评估

| 风险 | 影响等级 | 应对措施 |
|------|---------|---------|
| 参数键名重复 | 中 | 由后端 `uk_config_key` 唯一索引校验并返回错误，前端展示后端错误消息 |
| 系统内置参数被删除 | 高 | 由后端逻辑校验 configType=Y 时拒绝删除，前端不额外拦截 |
| 内联编辑频繁请求 | 低 | 每次失焦/Enter 均有确认对话框，避免误操作导致的过多请求 |
| 缓存未刷新导致数据不一致 | 中 | 按钮名称明确标注"刷新缓存"，修改操作完成后由管理员手动触发 |

---

## 七、验收标准

1. ✅ 页面加载后正常展示分页参数列表，loading 状态正常
2. ✅ 搜索条件（参数名称、参数键名）能正确筛选数据
3. ✅ 左侧标签页（全部 / 系统内置 / 自定义配置）切换后列表正确刷新
4. ✅ 搜索面板可折叠/展开
5. ✅ 新增参数表单验证通过后提交成功，列表刷新
6. ✅ 编辑参数弹窗正确回填数据，修改提交成功
7. ✅ 表格内联编辑参数键值：修改后失焦/Enter 弹出确认框，确认后提交成功
8. ✅ 删除参数二次确认后删除成功，列表刷新
9. ✅ 导出按钮点击后触发文件下载，文件名含时间戳
10. ✅ 刷新缓存按钮点击后提示成功
11. ✅ 所有按钮受 v-hasPermi 权限控制，无权限时按钮不可见

---

**文档状态：** ✅ 完成
