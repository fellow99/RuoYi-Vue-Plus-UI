# 客户端管理技术方案 (plan.md)

**模块编号：** 019-client
**模块名称：** 客户端管理 (Client Management)
**版本：** 6.0.0
**最后更新：** 2026-08-10
**对应规格：** `specs/019-client/spec.md`

---

## 一、技术上下文

### 1.1 运行时依赖

本模块为 RuoYi-Vue-Plus-UI 前端项目的子模块，复用项目全局技术栈：

| 技术 | 版本 | 用途 |
|------|------|------|
| Vue | 3.5.40 | Composition API + `<script setup>` |
| TypeScript | 6.0.3 | 类型定义 |
| Element Plus | 2.14.3 | UI 组件库（el-table, el-form, el-dialog, el-select, el-switch 等） |
| Pinia | 4.0.2 | 字典 Store（useDict） |
| Sass | 1.102.0 | 样式预处理器 |
| UnoCSS | 66.7.5 | 原子化 CSS（Wind3 预设） |

### 1.2 模块文件清单

```
src/
├── views/system/client/
│   └── index.vue          (489 行) — 客户端管理主页面
├── api/system/client/
│   ├── index.ts            (81 行)  — API 函数定义
│   └── types.ts            (185 行) — TypeScript 类型定义
```

**说明：** 客户端管理模块结构简洁，仅包含一个主页面文件（`index.vue`）和一个 API/类型模块（`api/system/client/`）。没有子组件拆分，所有逻辑集中在 `index.vue` 中。与岗位管理等标准 CRUD 模块不同，客户端管理不包含左侧 TreePanel，为纯表格驱动的单栏布局。

---

## 二、宪法合规检查

| 原则 | 状态 | 说明 |
|------|------|------|
| 简单优于复杂 | ✅ | 单文件实现，无过度拆分。标准 CRUD 表格模式，489 行在合理范围。 |
| TypeScript 优先 | ✅ | ClientVO、ClientForm、ClientQuery 类型完整定义，`<script setup lang="ts">` |
| Composition API | ✅ | 全部使用 Composition API + `<script setup>` 语法 |
| 组件化设计 | ⚠️ | 单文件 489 行，超过 250 LOC 建议阈值。但模块复杂度低（标准 CRUD + 状态切换），保持单文件便于快速理解。 |
| 权限驱动 | ✅ | 4 个操作按钮 + 状态切换均通过 `v-hasPermi` 指令控制 |
| 依赖管理 | ✅ | 依赖精确版本锁定（pnpm-lock.yaml） |
| 安全优先 | ✅ | 输入校验、确认弹窗、权限控制、clientKey/Secret 编辑禁用、Token 自动注入 |

---

## 三、实现策略

### 3.1 页面布局：纯表格单栏模式

客户端管理采用单栏全宽布局，不使用 TreePanel。结构与通知公告（009-notice）、参数配置（008-config）等模块一致。

```
┌──────────────────────────────────────────────────────────┐
│  <div class="p-2 app-container">                         │
│                                                           │
│  ┌──────────────────────────────────────────────────────┐│
│  │  Search Panel (el-card)  — 搜索筛选条件               ││
│  │  ├─ clientKey 搜索框                                  ││
│  │  ├─ clientSecret 搜索框                               ││
│  │  ├─ status 下拉                                       ││
│  │  └─ 搜索 / 重置 按钮                                  ││
│  └──────────────────────────────────────────────────────┘│
│                                                           │
│  ┌──────────────────────────────────────────────────────┐│
│  │  Table Panel (el-card)                                ││
│  │  ├─ 工具栏 (新增/修改/删除/导出)                      ││
│  │  ├─ el-table (12 列数据 + 选择列 + 操作列)            ││
│  │  └─ Pagination                                        ││
│  └──────────────────────────────────────────────────────┘│
│                                                           │
│  ┌──────────────────────────────────────────────────────┐│
│  │  Dialog (el-dialog, width=760px)                      ││
│  │  └─ el-form (9 个字段，label-width=100px)            ││
│  └──────────────────────────────────────────────────────┘│
└──────────────────────────────────────────────────────────┘
```

### 3.2 搜索筛选面板

**实现位置：** `index.vue` 模板第 3-38 行

**筛选字段与表单绑定：**

| 表单字段 | v-model 绑定 | 组件类型 | 触发方式 |
|----------|-------------|----------|----------|
| clientKey | `queryParams.clientKey` | el-input | Enter 键 / 点击搜索 |
| clientSecret | `queryParams.clientSecret` | el-input | Enter 键 / 点击搜索 |
| status | `queryParams.status` | el-select | Change / 点击搜索 |

**搜索逻辑：**

```typescript
const handleQuery = () => {
  queryParams.value.pageNum = 1;
  getList();
};
```

**搜索面板折叠：** 通过 `useSearchToggle` composable 管理 `showSearch` 状态。面板标题为"筛选条件"，点击标题区域触发折叠/展开。

### 3.3 数据表格（el-table）

**实现位置：** `index.vue` 模板第 78-169 行

**表格列配置：**

| 序号 | 列类型 | 标签 | prop | 对齐 | 特殊渲染 |
|------|--------|------|------|------|----------|
| 1 | selection | — | — | center | 多选 checkbox |
| 2 | hidden | id | id | center | `v-if="false"` 隐藏，用于选中 ID 收集 |
| 3 | 文本 | 客户端id | clientId | center | — |
| 4 | 文本 | 客户端key | clientKey | center | — |
| 5 | 文本 | 客户端秘钥 | clientSecret | center | — |
| 6 | 多标签 | 授权类型 | grantTypeList | center | `<dict-tag>` 组件，options=`sys_grant_type`，class=`grant-type-tag` |
| 7 | 标签 | 设备类型 | deviceType | center | `<dict-tag>` 组件，options=`sys_device_type` |
| 8 | 标签列表 | 白名单路径 | accessPathList | center | 自定义渲染：Tag 列表或"全部路径"文本 |
| 9 | 标签列表 | 白名单IP | ipWhitelistList | center | 自定义渲染：Tag(type=success) 列表或"全部IP"文本 |
| 10 | 数字 | Token活跃超时时间 | activeTimeout | center | — |
| 11 | 数字 | Token固定超时时间 | timeout | center | — |
| 12 | 开关 | 状态 | status | center | `<el-switch>` 内联操作，`active-value="0"`，`inactive-value="1"` |
| 13 | 按钮 | 操作 | — | center | 修改(tooltip+Edit图标)、删除(tooltip+Delete图标) |

**白名单路径/IP 渲染逻辑（`getRuleList` 函数）：**

```typescript
const getRuleList = (ruleList?: string[], ruleValue?: string) => {
  if (Array.isArray(ruleList) && ruleList.length) {
    return ruleList;                                    // 优先使用后端拆分好的数组
  }
  if (!ruleValue) {
    return [];                                          // 空字符串 → 空数组 → 显示"全部路径/IP"
  }
  return ruleValue
    .split(/[\n,;]+/)                                  // 按换行、逗号、分号拆分
    .map(item => item.trim())                          // 去首尾空格
    .filter(Boolean);                                  // 过滤空字符串
};
```

**工具栏按钮状态逻辑：**

```typescript
const { ids, single, multiple, handleSelectionChange } = useTableSelection<ClientVO>(item => item.id);
// 注：使用 item.id（主键），而非 item.clientId（业务 ID）
// single = true → ids.length !== 1 → 修改按钮禁用
// multiple = true → ids.length === 0 → 删除按钮禁用
```

**数据获取：**

```typescript
const getList = async () => {
  await withLoading(async () => {
    const res = await listClient(queryParams.value);
    clientList.value = res.data?.rows;
    total.value = res.data?.total;
  });
};
```

使用 `useLoading` composable 管理表格 loading 状态，初始值为 `true`。

### 3.4 新增/编辑弹窗 (Dialog + Form)

**实现位置：** `index.vue` 模板第 180-274 行

**弹窗配置：**

| 属性 | 值 | 说明 |
|------|-----|------|
| v-model | `dialog.visible` | useFormDialog composable 管理 |
| title | `dialog.title` | "添加客户端管理" / "修改客户端管理" |
| width | 760px | 较宽的固定宽度（因含 textarea 和 multi-select） |
| append-to-body | true | 挂载到 body，避免层级和 overflow 问题 |

**表单字段与校验规则：**

```typescript
const initFormData: ClientForm = {
  id: undefined,
  clientId: undefined,
  clientKey: undefined,
  clientSecret: undefined,
  grantTypeList: undefined,
  deviceType: undefined,
  accessPath: undefined,
  accessPathList: undefined,
  ipWhitelist: undefined,
  ipWhitelistList: undefined,
  activeTimeout: undefined,
  timeout: undefined,
  status: '0'
};

const rules: ElFormRules = {
  id: [{ required: true, message: 'id不能为空', trigger: 'blur' }],
  clientId: [{ required: true, message: '客户端id不能为空', trigger: 'blur' }],
  clientKey: [{ required: true, message: '客户端key不能为空', trigger: 'blur' }],
  clientSecret: [{ required: true, message: '客户端秘钥不能为空', trigger: 'blur' }],
  grantTypeList: [{ required: true, message: '授权类型不能为空', trigger: 'change' }],
  deviceType: [{ required: true, message: '设备类型不能为空', trigger: 'change' }]
};
```

**关键字段交互细节：**

| 字段 | 组件 | 特殊逻辑 |
|------|------|----------|
| clientKey | el-input | `:disabled="form.id != null"` — 编辑时禁用，新增时可输入 |
| clientSecret | el-input | `:disabled="form.id != null"` — 编辑时禁用，新增时可输入 |
| grantTypeList | el-select (multiple) | 多选模式，数据源 `sys_grant_type`，校验 trigger=`change` |
| deviceType | el-select | 单选模式，数据源 `sys_device_type`，校验 trigger=`change` |
| accessPath | el-input (textarea, rows=4) | label 含 tooltip 帮助图标（QuestionFilled），placeholder="示例：/app/**" |
| ipWhitelist | el-input (textarea, rows=4) | label 含 tooltip 帮助图标，placeholder="示例：127.0.0.1\n192.168.*.*\n10.0.0.0/24" |
| activeTimeout | el-input | label 含 tooltip："指定时间无操作则过期（单位：秒），默认30分钟（1800秒）" |
| timeout | el-input | label 含 tooltip："指定时间必定过期（单位：秒），默认七天（604800秒）" |
| status | el-radio-group | 数据源 `sys_normal_disable`，默认 `'0'` |

**Tooltip label 实现模式（accessPath、ipWhitelist、activeTimeout、timeout）：**

```html
<el-form-item prop="accessPath" label-width="auto">
  <template #label>
    <span>
      <el-tooltip content="多个路径可按换行、逗号或分号分隔；为空表示允许访问所有接口路径" placement="top">
        <el-icon><question-filled /></el-icon>
      </el-tooltip>
      允许访问路径
    </span>
  </template>
  <el-input v-model="form.accessPath" type="textarea" :rows="4" placeholder="示例：/app/**" />
</el-form-item>
```

**提交逻辑（新增/编辑判断）：**

```typescript
const submitForm = () => {
  clientFormRef.value?.validate(async (valid: boolean) => {
    if (valid) {
      await withButtonLoading(async () => {
        if (form.value.id) {
          await updateClient(form.value);
        } else {
          await addClient(form.value);
        }
      });
      modal.msgSuccess('修改成功');
      closeDialog();
      await getList();
    }
  });
};
```

**编辑时的数据回填：**

```typescript
const handleUpdate = async (row?: Partial<ClientVO>) => {
  resetForm();                                        // 先重置表单
  const clientId = row?.id || ids.value[0];           // 获取要编辑的主键 ID
  const res = await getClient(clientId);              // 调用详情接口
  Object.assign(form.value, res.data);                // 回填数据
  showDialog('修改客户端管理');                        // 弹窗（注意：用 showDialog 而非 openDialog）
};
```

### 3.5 删除逻辑

**实现位置：** `index.vue` 第 427-433 行

```typescript
const handleDelete = async (row?: Partial<ClientVO>) => {
  const clientIds = row?.id || ids.value;             // 单条删除用 row.id，批量用 ids
  await modal.confirm('是否确认删除客户端管理编号为"' + clientIds + '"的数据项？');
  await delClient(clientIds);
  modal.msgSuccess('删除成功');
  await getList();
};
```

**删除按钮动态禁用：**
- 工具栏删除按钮：`multiple` 为 true（未选中任何记录）时禁用
- 行内删除按钮：始终可用（直接传 `scope.row`）

### 3.6 状态切换（el-switch）

**实现位置：** `index.vue` 第 447-456 行

```typescript
const handleStatusChange = async (row: Partial<ClientVO>) => {
  const text = row.status === '0' ? '启用' : '停用';
  try {
    await modal.confirm('确认要"' + text + '"吗?');
    await changeStatus(row.clientId, row.status);   // 注意：传 clientId（业务 ID），非主键 id
    modal.msgSuccess(text + '成功');
  } catch (err) {
    row.status = row.status === '0' ? '1' : '0';    // 失败时回滚状态
  }
};
```

**关键设计：** 
- el-switch 绑定 `active-value="0"` / `inactive-value="1"`，值类型为字符串
- 调用的 API 参数为 `clientId`（业务 ID），通过 `changeStatus(row.clientId, row.status)` 传递
- 使用 try/catch 处理用户取消确认（`modal.confirm` reject）时的状态回滚

### 3.7 导出

**实现位置：** `index.vue` 第 436-443 行

```typescript
const handleExport = () => {
  requestDownload(
    'system/client/export',
    { ...queryParams.value },
    `client_${new Date().getTime()}.xlsx`
  );
};
```

`requestDownload` 来自 `@/utils/request`，配置：
- Content-Type: `application/x-www-form-urlencoded`
- responseType: `blob`
- 自动创建 `<a>` 标签触发下载

### 3.8 使用到的 Composables（Hooks）

本模块通过 5 个 composables 实现关注点分离：

| Composable | 来源 | 用途 | 返回 |
|------------|------|------|------|
| `useLoading` | `@/hooks/async/useLoading` | 表格 loading 状态 + 按钮 loading 状态 | `{ loading, withLoading }` / `{ loading: buttonLoading, withLoading: withButtonLoading }` |
| `useFormDialog` | `@/hooks/dialog/useFormDialog` | 弹窗生命周期（打开/关闭/重置） | `{ dialog, resetForm, openDialog, showDialog, closeDialog }` |
| `useSearchReset` | `@/hooks/form/useSearchReset` | 搜索表单重置逻辑 | `{ resetQuery }` |
| `useSearchToggle` | `@/hooks/form/useSearchToggle` | 搜索面板折叠状态 | `{ showSearch }` |
| `useTableSelection` | `@/hooks/table/useTableSelection` | 表格多选状态 | `{ ids, single, multiple, handleSelectionChange }` |

**与岗位管理（005-post）的差异：**
- 客户端管理**不使用** `useTreeCollapsed` composable（无 TreePanel）
- 按钮 loading 独立于表格 loading，通过第二个 `useLoading()` 实例管理（`buttonLoading`）

`useFormDialog` 详细配置：

```typescript
const { dialog, resetForm, openDialog, showDialog, closeDialog } = useFormDialog({
  form,                    // Ref<ClientForm>
  formRef: clientFormRef,  // Ref<ElFormInstance>
  initialFormData: initFormData
});

// openDialog(title) → 新增模式：重置表单 → 弹窗
// showDialog(title) → 编辑模式：不重置 → 弹窗（数据已回填）
// closeDialog()    → 关闭弹窗
// resetForm()      → 手动重置表单到 initFormData
```

### 3.9 字典数据获取

```typescript
const { sys_normal_disable } = toRefs<any>(useDict('sys_normal_disable'));
const { sys_grant_type } = toRefs<any>(useDict('sys_grant_type'));
const { sys_device_type } = toRefs<any>(useDict('sys_device_type'));

// sys_normal_disable → [{ label: '正常', value: '0' }, { label: '停用', value: '1' }]
// sys_grant_type     → [{ label: '密码模式', value: 'password' }, { label: '社交登录', value: 'social' }, ...]
// sys_device_type    → [{ label: 'PC', value: 'pc' }, { label: '移动端', value: 'app' }, ...]
```

字典数据通过 Pinia `useDictStore` 缓存，首次加载后不重复请求。

本模块同时使用了**三种字典**，其中 `sys_grant_type` 和 `sys_device_type` 为客户端管理模块专用字典。

---

## 四、数据流

### 4.1 页面初始化

```
onMounted()
  └─ getList()
       └─ withLoading(true)
            └─ GET /system/client/list
                 └─ res.data.rows → clientList
                 └─ res.data.total → total
```

**注：** 字典数据（sys_normal_disable, sys_grant_type, sys_device_type）由 Pinia useDictStore 在应用初始化时或首次使用时异步加载，不在 onMounted 中显式调用。

### 4.2 搜索/筛选流程

```
用户操作                    代码流程
────────────────────────────────────────
点击搜索按钮           → handleQuery()
                           ├─ pageNum = 1
                           └─ getList()

点击重置按钮           → resetQuery()
                           ├─ 恢复 queryParams 默认值
                           ├─ 重置 queryFormRef 表单
                           └─ handleQuery()

回车键触发             → @keyup.enter="handleQuery"

点击筛选条件标题       → showSearch = !showSearch（折叠/展开）
```

### 4.3 CRUD 操作流程

```
新增：handleAdd()
  → openDialog('添加客户端管理')
      └─ 重置表单 → 弹窗显示（form.id = undefined，clientKey/Secret 可编辑）
          └─ submitForm()
              └─ validate() → valid → addClient(form) → closeDialog → getList()

编辑：handleUpdate(row)
  → resetForm()
  → getClient(row?.id || ids[0])               // 用主键 id 查询
  → Object.assign(form, res.data)              // form.id 有值 → clientKey/Secret 禁用
  → showDialog('修改客户端管理')
      └─ submitForm()
          └─ validate() → valid → updateClient(form) → closeDialog → getList()

删除：handleDelete(row?)
  → clientIds = row?.id || ids
  → modal.confirm()
  → delClient(clientIds)
  → getList()
  → modal.msgSuccess('删除成功')

状态切换：handleStatusChange(row)
  → text = row.status === '0' ? '启用' : '停用'
  → modal.confirm()
  → changeStatus(row.clientId, row.status)     // 用 clientId 业务 ID
  → modal.msgSuccess(text + '成功')
  → 失败（catch）→ row.status 回滚
```

### 4.4 权限数据流

```
用户登录
  → useUserStore.getInfo()
      → GET /system/user/getInfo → permissions[] (含 system:client:*)
          ↓
  v-hasPermi 指令
      → 读取 useUserStore().permissions
      → 匹配 'system:client:add' / 'system:client:edit' / 'system:client:remove' / 'system:client:export'
      → 控制按钮显隐
```

---

## 五、样式方案

**实现位置：** `index.vue` 第 463-489 行

客户端管理模块使用 **scoped SCSS** 编写自定义样式，不依赖全局 mixin（与岗位管理不同）。

```scss
<style lang="scss" scoped>
.system-client-page {
  // 授权类型标签容器：flex 布局，支持标签换行
  :deep(.grant-type-tag) {
    width: 100%;
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    row-gap: 4px;
  }

  // 授权类型标签边距归零（Element Plus el-tag 默认带 margin-left）
  :deep(.grant-type-tag .el-tag) {
    margin-left: 0 !important;
    margin-right: 0 !important;
  }

  // 白名单标签列表容器：flex + gap
  .rule-tag-list {
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    gap: 4px;
  }

  // 空规则提示文本（"全部路径"/"全部IP"）
  .rule-empty {
    color: var(--el-text-color-secondary);
  }
}
</style>
```

**页面使用的 UnoCSS 原子类（模板中）：**

| 原子类 | 作用 |
|--------|------|
| `p-2` | 页面内边距（padding: 0.5rem） |
| `app-container` | 主容器（全局定义） |
| `search-wrap` | 搜索区域包裹容器 |
| `search-panel` | 搜索面板卡片 |
| `table-panel` | 表格面板卡片 |
| `panel-heading` | 面板标题栏 |
| `search-panel-toggle` | 搜索面板折叠触发区 |
| `query-form` | 搜索表单样式 |
| `toolbar-shell` | 工具栏容器 |
| `table-heading` | 表格标题区域 |
| `toolbar-actions` | 工具栏按钮区域 |
| `data-table` | 数据表格样式 |
| `dialog-footer` | 弹窗底部按钮区域 |

**样式设计决策：**
- grantTypeList 列使用 `:deep()` 穿透 scoped 样式，因为 `<dict-tag>` 是全局组件
- 标签边距使用 `!important` 覆盖 Element Plus 默认的 `margin-left` 规则
- 颜色使用 Element Plus CSS 变量（`var(--el-text-color-secondary)`），保证主题切换兼容

---

## 六、潜在改进点

### 6.1 代码行数

当前 `index.vue` 为 489 行（含模板、脚本、样式），超过项目中提倡的 250 LOC 建议阈值。可考虑拆分：

- `ClientTable.vue` — 表格区域（模板 + getRuleList 逻辑）
- `ClientFormDialog.vue` — 新增/编辑弹窗（模板 + 表单逻辑）
- `index.vue` — 页面编排（布局 + 数据流协调）

**但当前不强制拆分**，因为模块复杂度低（标准 CRUD 无特殊业务逻辑），保持单文件便于快速理解。

### 6.2 类型严格度

部分代码使用了 `any` 类型（如 `toRefs<any>(useDict('sys_normal_disable'))`），是为兼容 Element Plus 组件 Props 的类型约束。建议后续在字典 composable 层面提供泛型支持。

### 6.3 clientKey/Secret 自动生成

当前 clientKey 和 clientSecret 由管理员手动输入。未来可考虑：
- 页面加载时前端自动生成 UUID 作为默认值
- 提供"随机生成"按钮，一键填充随机字符串
- 复制按钮：新增成功后提供一键复制 key/secret 的功能

### 6.4 秘钥可见性

当前 clientSecret 在列表中以明文显示。未来可考虑：
- 列表中默认脱敏显示（如 `abc***xyz`）
- 提供"查看"按钮或眼睛图标切换显示/隐藏
- 仅在新增成功后首次展示完整秘钥，后续不可查看

---

## 七、与 v5 版本的差异

客户端管理模块为 v6 全新模块，v5 中无对应实现。对比 v5 参考目录（`RuoYi-Vue-Plus-UI-v5/specs/019-client/`），该目录在 v5 中不存在。

---

**文档维护者：** RuoYi-Vue-Plus 开发团队
**对应规格文档：** `specs/019-client/spec.md`
**对应测试用例：** `specs/019-client/test-cases.md`
