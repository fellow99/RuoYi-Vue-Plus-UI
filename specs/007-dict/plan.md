# 字典管理技术方案 (plan.md)

**模块编号：** 007-dict
**模块名称：** 字典管理 (Dict Management)
**版本：** 6.0.0
**最后更新：** 2026-08-10
**对应规格：** `specs/007-dict/spec.md`

---

## 一、技术上下文

### 1.1 运行时依赖

本模块为 RuoYi-Vue-Plus-UI 前端项目的子模块，复用项目全局技术栈：

| 技术 | 版本 | 用途 |
|------|------|------|
| Vue | 3.5.40 | Composition API + `<script setup>` |
| TypeScript | 6.0.3 | 类型定义、接口约束 |
| Element Plus | 2.14.3 | UI 组件库（el-card, el-table, el-form, el-dialog, el-tag 等） |
| Pinia | 4.0.2 | 字典 Store（useDictStore）全局状态 |
| Sass | 1.102.0 | 样式预处理器 |
| UnoCSS | 66.7.5 | 原子化 CSS（Wind3 预设） |

### 1.2 模块文件清单

```
src/
├── views/system/dict/
│   └── index.vue                 (803 行)  — 字典管理主页面（Master-Detail 双面板）
├── api/system/dict/
│   ├── type/
│   │   ├── index.ts              (63 行)   — 字典类型 API 函数定义
│   │   └── types.ts              (18 行)   — DictTypeVO / DictTypeForm / DictTypeQuery
│   └── data/
│       ├── index.ts              (54 行)   — 字典数据 API 函数定义
│       └── types.ts              (26 行)   — DictDataVO / DictDataForm / DictDataQuery
├── components/DictTag/
│   └── index.vue                 (103 行)  — 全局字典标签渲染组件
├── store/modules/
│   └── dict.ts                   (65 行)   — Pinia dict store (Map 缓存)
└── types/
    └── global.d.ts               — DictDataOption / BaseEntity / PageQuery / PageData
```

### 1.3 本项目与 v5 参考对比

本模块（v6.0.0）在 v5 基础上进行了重构：

| 维度 | v5 参考 | v6 实现 |
|------|---------|---------|
| 布局 | 双 `el-card` 在 `el-row` 中 | 同，更精细的 CSS 类名规范 |
| 搜索面板 | 直接显隐切换 | 动画折叠（max-height + opacity transition） |
| 选中联动 | 表格行点击 → 右侧刷新 | 同，新增 `ensureCurrentType` 兜底（选中行被删除后自动选首条） |
| 按钮状态 | 手动计算 disabled | 同，`typeSingle`/`typeMultiple`/`hasCurrentDict` |
| 缓存清除 | 数据改删后调用 `removeDict` | 同，刷新缓存调用 `cleanDict` |
| 类型管理 | `useFormDialog` composable | 本模块**未使用** composable，手动管理弹窗和表单状态 |
| 样式方案 | Sass mixin | 内联 scoped SCSS（无全局 mixin 依赖） |

---

## 二、宪法合规检查

| 原则 | 状态 | 说明 |
|------|------|------|
| 简单优于复杂 | ✅ | 单文件 Master-Detail，无子组件拆分。逻辑内聚清晰。 |
| TypeScript 优先 | ✅ | DictTypeVO/Form/Query、DictDataVO/Form/Query 类型完整定义 |
| Composition API | ✅ | 全部使用 `<script setup lang="ts">` |
| 组件化设计 | ⚠️ | 单文件 803 行，超过 250 LOC 建议阈值。可考虑拆分为 TypePanel / DataPanel 子组件。 |
| 权限驱动 | ✅ | 5 类操作按钮均通过 `v-hasPermi` 指令控制 |
| 依赖管理 | ✅ | 依赖精确版本锁定（pnpm-lock.yaml） |
| 安全优先 | ✅ | 输入校验、确认弹窗、权限控制、Token 自动注入 |

---

## 三、实现策略

### 3.1 页面布局：Master-Detail 双面板

字典管理采用若依项目独特的 **左右对半双面板** 布局，而非树-表格双栏布局：

```
┌─────────────────────────────────────────────────────────────┐
│  <el-row :gutter="16">                                       │
│                                                              │
│  ┌──────────────────────┐  ┌──────────────────────┐         │
│  │  Dict Type Panel     │  │  Dict Data Panel     │         │
│  │  (el-col :lg="12")   │  │  (el-col :lg="12")   │         │
│  │                      │  │                      │         │
│  │  标题: "字典管理"     │  │  标题: "字典数据"     │         │
│  │  ├─ Search Panel     │  │  ├─ Subtitle:        │         │
│  │  │  dictName         │  │  │   dictName/Type   │         │
│  │  │  dictType         │  │  ├─ Search Panel     │         │
│  │  │  搜索/重置         │  │  │   dictLabel       │         │
│  │  ├─ Toolbar          │  │  │   搜索/重置         │         │
│  │  │  新增/修改/删除     │  │  ├─ Toolbar          │         │
│  │  │  导出/刷新缓存     │  │  │   新增/修改/删除     │         │
│  │  ├─ el-table (5列)   │  │  │   导出             │         │
│  │  └─ Pagination       │  │  ├─ el-table (6列)   │         │
│  │                      │  │  └─ Pagination       │         │
│  └──────────────────────┘  └──────────────────────┘         │
│                                                              │
│  弹窗: 字典类型 Dialog (500px)   弹窗: 字典数据 Dialog (500px) │
└─────────────────────────────────────────────────────────────┘
```

**响应式断点：**
- `:lg="12"`（≥ 1200px）：两个面板各占 12/24 列宽，并排显示
- `:xs="24"`（< 768px）：每个面板占满 24 列宽，垂直堆叠

### 3.2 状态管理架构

本模块无 composable 依赖，所有状态通过 `reactive` / `ref` / `computed` 手动管理：

```
┌─ 类型面板状态 ──────────────────────────┐
│ typeList: DictTypeVO[]        (表格数据)  │
│ typeLoading: boolean          (加载状态)  │
│ typeTotal: number             (总记录数)  │
│ typeIds: Array                (选中ID)    │
│ typeSingle / typeMultiple     (按钮禁用)  │
│ showTypeSearch: boolean       (搜索折叠)  │
│ typeQueryParams: DictTypeQuery(查询参数)  │
│ typeForm: DictTypeForm        (表单数据)  │
│ typeRules: ElFormRules        (表单校验)  │
│ typeDialog: DialogOption      (弹窗状态)  │
├──────────────────────────────────────────┤
│              ★ 选中联动                  │
├─ 数据面板状态 ──────────────────────────┤
│ currentDict: DictTypeVO|null  (当前类型)  │
│ hasCurrentDict: computed      (是否选中)  │
│ currentDictLabel: computed    (副标题)    │
│ dataList: DictDataVO[]        (表格数据)  │
│ dataLoading: boolean          (加载状态)  │
│ dataTotal: number             (总记录数)  │
│ dataIds: Array                (选中ID)    │
│ dataSingle / dataMultiple     (按钮禁用)  │
│ showDataSearch: boolean       (搜索折叠)  │
│ dataQueryParams: DictDataQuery(查询参数)  │
│ dataForm: DictDataForm        (表单数据)  │
│ dataRules: ElFormRules        (表单校验)  │
│ dataDialog: DialogOption      (弹窗状态)  │
└──────────────────────────────────────────┘
```

### 3.3 Master-Detail 选中联动机制

这是本模块最核心的实现细节。选中联动通过以下函数链实现：

```typescript
// 1. 入口：表格行点击
const handleTypeRowClick = (row: Partial<DictTypeVO>) => {
  setCurrentType(row as DictTypeVO);
};

// 2. 设置当前类型 → 更新 dataQueryParams.dictType → 拉取数据
const setCurrentType = (row: DictTypeVO) => {
  currentDict.value = row;
  dataQueryParams.value.dictType = row.dictType;
  dataQueryParams.value.pageNum = 1;
  dataQueryParams.value.dictLabel = '';     // 清空数据搜索条件
  getDataList();
  nextTick(() => typeTableRef.value?.setCurrentRow(row)); // 高亮行
};

// 3. 兜底：类型列表刷新后，确保选中行仍然存在
const ensureCurrentType = () => {
  if (!typeList.value.length) {
    currentDict.value = null;               // 列表为空 → 清空
    dataQueryParams.value.dictType = '';
    dataList.value = [];
    dataTotal.value = 0;
    return;
  }
  // 当前选中类型是否还在列表中？
  const current = currentDict.value && typeList.value.find(
    item => item.dictId === currentDict.value?.dictId
  );
  // 不在 → 选第一条；在 → 保持选中
  const nextRow = current || typeList.value[0];
  setCurrentType(nextRow);
};
```

**调用时机：**
- `onMounted()` → `getTypeList()` → listType API + `ensureCurrentType()`（首次加载）
- 类型增删改后 → `getTypeList()` → listType API + `ensureCurrentType()`（列表刷新后兜底）
- 用户点击类型行 → `handleTypeRowClick()` → `setCurrentType()`（手动切换）

### 3.4 字典类型面板

#### 3.4.1 搜索筛选

**实现位置：** 模板第 27-48 行

| 表单字段 | v-model | 组件 | 触发方式 |
|----------|---------|------|----------|
| dictName | `typeQueryParams.dictName` | el-input | Enter 键 / 点击搜索 |
| dictType | `typeQueryParams.dictType` | el-input | Enter 键 / 点击搜索 |

```typescript
const handleTypeQuery = () => {
  typeQueryParams.value.pageNum = 1;
  getTypeList();
};

const handleTypeResetQuery = () => {
  typeQueryFormRef.value?.resetFields();
  handleTypeQuery();
};
```

#### 3.4.2 数据表格

**实现位置：** 模板第 95-159 行

| 列 | prop | 宽度 | 特殊渲染 |
|----|------|------|----------|
| selection | — | 55 | 多选 |
| 字典编号 | dictId | — | `v-if="false"` 隐藏 |
| 字典名称 | dictName | 120 | 纯文本 |
| 字典类型 | dictType | 160 | `<span class="link-type" @click.stop>` → 可点击触发选中 |
| 备注 | remark | 160 | 纯文本 |
| 创建时间 | createTime | 180 | `parseTime()` 格式化 |
| 操作 | — | 120 | 修改/删除（el-tooltip + link 按钮） |

**表格行点击行为：** `@row-click="handleTypeRowClick"` 将点击行的数据传递给 `setCurrentType()`，同时 `@click.stop` 阻止操作列自身的事件冒泡。

**按钮禁用状态：**

```typescript
const handleTypeSelectionChange = (selection: DictTypeVO[]) => {
  typeIds.value = selection.map(item => item.dictId);
  typeSingle.value = selection.length != 1;    // 未选中1条 → 修改禁用
  typeMultiple.value = !selection.length;       // 未选中任何 → 删除禁用
};
```

#### 3.4.3 新增/编辑弹窗

**实现位置：** 模板第 333-359 行

**弹窗配置：**

| 属性 | 值 |
|------|-----|
| v-model | `typeDialog.visible` |
| title | `"添加字典类型"` / `"修改字典类型"` |
| width | 500px |
| append-to-body | true |

**表单校验规则：**

```typescript
const typeRules: ElFormRules = {
  dictName: [{ required: true, message: '字典名称不能为空', trigger: 'blur' }],
  dictType: [{ required: true, message: '字典类型不能为空', trigger: 'blur' }]
};
```

**提交逻辑：**

```typescript
const submitTypeForm = () => {
  typeFormRef.value?.validate(async (valid: boolean) => {
    if (valid) {
      // dictId 存在 → updateType；否则 → addType
      typeForm.value.dictId ? await updateType(typeForm.value) : await addType(typeForm.value);
      modal.msgSuccess('操作成功');
      typeDialog.visible = false;
      getTypeList();  // 刷新列表 → 触发 ensureCurrentType
    }
  });
};
```

**编辑时的数据回填：**

```typescript
const handleTypeUpdate = async (row?: Partial<DictTypeVO>) => {
  resetTypeForm();                              // 先重置
  const dictId = row?.dictId || typeIds.value[0];
  const res = await getType(dictId);             // 调用详情接口
  Object.assign(typeForm.value, res.data);       // 回填
  typeDialog.visible = true;
  typeDialog.title = '修改字典类型';
};
```

**取消时表单重置：**

```typescript
const cancelType = () => {
  resetTypeForm();                               // form ← { ...typeInitFormData }
  typeDialog.visible = false;
};
```

#### 3.4.4 删除逻辑

```typescript
const handleTypeDelete = async (row?: Partial<DictTypeVO>) => {
  const dictIds = row?.dictId || typeIds.value;
  await modal.confirm('是否确认删除字典编号为"' + dictIds + '"的数据项？');
  await delType(dictIds);
  getTypeList();           // 刷新 → ensureCurrentType 兜底选中
  modal.msgSuccess('删除成功');
};
```

#### 3.4.5 导出

```typescript
const handleTypeExport = () => {
  requestDownload(
    'system/dict/type/export',
    { ...typeQueryParams.value },
    `dict_${new Date().getTime()}.xlsx`
  );
};
```

### 3.5 字典数据面板

#### 3.5.1 搜索筛选

**实现位置：** 模板第 186-203 行

| 表单字段 | v-model | 组件 | 特殊 |
|----------|---------|------|------|
| dictLabel | `dataQueryParams.dictLabel` | el-input | 未选中类型时 disabled |

搜索按钮同样在未选中类型时 disabled。重置时额外清空 `dataQueryParams.dictLabel`：

```typescript
const handleDataResetQuery = () => {
  dataQueryFormRef.value?.resetFields();
  dataQueryParams.value.dictLabel = '';
  handleDataQuery();
};
```

#### 3.5.2 数据表格

**实现位置：** 模板第 249-318 行

| 列 | prop | 宽度 | 特殊渲染 |
|----|------|------|----------|
| selection | — | 55 | 多选 |
| 字典编码 | dictCode | — | `v-if="false"` 隐藏 |
| 字典标签 | dictLabel | 100 | 条件渲染：`listClass=''` 或 `'default'` 且无 `cssClass` → 纯文本；否则 → `<el-tag :type="listClass" :class="cssClass">` |
| 字典键值 | dictValue | 100 | 纯文本 |
| 字典排序 | dictSort | 80 | 纯文本 |
| 备注 | remark | 100 | 纯文本 |
| 创建时间 | createTime | 180 | `parseTime()` 格式化 |
| 操作 | — | 120 | 修改/删除 |

**关键：标签条件渲染逻辑**

```html
<!-- 无样式 → 纯文本 -->
<span v-if="listClass === '' || listClass === 'default' && (cssClass === '' || cssClass == null)">
  {{ scope.row.dictLabel }}
</span>
<!-- 有样式 → el-tag -->
<el-tag
  v-else
  :type="listClass === 'primary' || listClass === 'default' ? 'primary' : listClass"
  :class="scope.row.cssClass"
>
  {{ scope.row.dictLabel }}
</el-tag>
```

注意这里的 `el-tag` type 直接使用了 `listClass` 的值（default/primary/success/info/warning/danger），与 Element Plus 的 type prop 一一对应。

#### 3.5.3 新增/编辑弹窗

**实现位置：** 模板第 362-399 行

**弹窗配置：** 同类型面板，500px 宽。

**表单字段与组件：**

| 字段 | 组件 | 必填 | 默认值 | 说明 |
|------|------|------|--------|------|
| dictType | el-input (disabled) | — | currentDict.dictType | 只读，由选中类型自动填入 |
| dictLabel | el-input | 是 | '' | 标签文本 |
| dictValue | el-input | 是 | '' | 键值 |
| cssClass | el-input | 否 | '' | 自定义样式类名 |
| listClass | el-select | 否 | 'primary' | 下拉选项含 label+value 显示 |
| dictSort | el-input-number | 是 | 0 | `:min="0"` `controls-position="right"` |
| remark | el-input (textarea) | 否 | '' | 备注 |

**listClass 选项：**

```typescript
const listClassOptions = [
  { value: 'default', label: '默认' },
  { value: 'primary', label: '主要' },
  { value: 'success', label: '成功' },
  { value: 'info',   label: '信息' },
  { value: 'warning', label: '警告' },
  { value: 'danger',  label: '危险' }
];
```

**关键：修改/新增后清除本地缓存**

```typescript
const submitDataForm = () => {
  dataFormRef.value?.validate(async (valid: boolean) => {
    if (valid) {
      dataForm.value.dictCode ? await updateData(dataForm.value) : await addData(dataForm.value);
      useDictStore().removeDict(dataQueryParams.value.dictType); // ★ 清除该类型缓存
      modal.msgSuccess('操作成功');
      dataDialog.visible = false;
      await getDataList();
    }
  });
};
```

删除同样清除缓存：

```typescript
const handleDataDelete = async (row?: Partial<DictDataVO>) => {
  if (!currentDict.value) {
    modal.msgWarning('请先选择字典');
    return;
  }
  const dictCodes = row?.dictCode || dataIds.value;
  await modal.confirm('是否确认删除字典编码为"' + dictCodes + '"的数据项？');
  await delData(dictCodes);
  await getDataList();
  modal.msgSuccess('删除成功');
  useDictStore().removeDict(dataQueryParams.value.dictType); // ★ 清除该类型缓存
};
```

### 3.6 缓存刷新

**实现位置：** 第 620-624 行

```typescript
const handleRefreshCache = async () => {
  await refreshCache();                            // DELETE /system/dict/type/refreshCache
  modal.msgSuccess('刷新成功');
  useDictStore().cleanDict();                      // 清除前端所有字典缓存
};
```

`cleanDict()` 调用 `dict.value.clear()` 清空 Map，使系统中所有使用 `useDict('xxx')` 的地方在下次渲染时重新请求后端。

### 3.7 DictTag 组件与 Pinia Store

#### Pinia Dict Store（`src/store/modules/dict.ts`）

```typescript
export const useDictStore = defineStore('dict', () => {
  const dict = ref<Map<string, DictDataOption[]>>(new Map());

  const getDict = (_key: string): DictDataOption[] | null => {
    if (!_key) return null;
    return dict.value.get(_key) || null;
  };

  const setDict = (_key: string, _value: DictDataOption[]): boolean => {
    if (!_key) return false;
    dict.value.set(_key, _value);
    return true;
  };

  const removeDict = (_key: string): boolean => {
    if (!_key) return false;
    return dict.value.delete(_key);
  };

  const cleanDict = (): void => {
    dict.value.clear();
  };

  return { dict, getDict, setDict, removeDict, cleanDict };
});
```

**缓存生命周期：**
1. 某个组件调用 `useDict('sys_user_sex')` → store.getDict 未命中 → 调用 `getDicts('sys_user_sex')` API → store.setDict
2. 字典管理页修改/删除数据 → store.removeDict(dictType) → 该类型缓存失效
3. 刷新缓存 → store.cleanDict() → 所有缓存失效

#### DictTag 组件（`src/components/DictTag/index.vue`）

```typescript
interface Props {
  options: Array<DictDataOption>;                   // 字典选项列表
  value: number | string | Array<number | string>;  // 要匹配的 value
  showValue?: boolean;                              // 未匹配时是否回退显示原始值
  separator?: string;                               // 多值分隔符，默认 ','
}
```

组件内部逻辑：
1. 将 `value` 归一化为字符串数组（分隔符拆分 / 数组转换）
2. 遍历 `options`，对每个 option 检查 `value` 是否匹配
3. 若 `elTagType === 'default'` 或空 且 `elTagClass` 为空 → 渲染纯文本 `<span>`
4. 否则 → 渲染 `<el-tag :type="elTagType" :class="elTagClass">`
5. 未匹配的值（若 `showValue=true`）→ 以纯文本拼接回退显示

---

## 四、数据流

### 4.1 页面初始化

```
onMounted()
  └─ getTypeList()
       ├─ GET /system/dict/type/list (pageNum=1, pageSize=10)
       ├─ typeList = res.data.rows
       ├─ typeTotal = res.data.total
       └─ ensureCurrentType()
            ├─ typeList 为空? → 清空 currentDict, dataList
            └─ typeList 不为空?
                 ├─ currentDict 仍在列表中? → 保持
                 └─ 不在? → 选第一条
                      └─ setCurrentType(row)
                           ├─ dataQueryParams.dictType = row.dictType
                           ├─ pageNum=1, dictLabel=''
                           ├─ getDataList() → GET /system/dict/data/list
                           └─ setCurrentRow(row) (高亮)
```

### 4.2 选中类型切换

```
用户点击类型行
  → handleTypeRowClick(row)
       └─ setCurrentType(row)
            ├─ currentDict = row
            ├─ dataQueryParams.dictType = row.dictType
            ├─ pageNum=1, dictLabel=''
            └─ getDataList()
```

### 4.3 类型 CRUD → 联动

```
新增/编辑/删除类型
  → submitTypeForm / handleTypeDelete
       └─ getTypeList()
            ├─ GET /system/dict/type/list
            └─ ensureCurrentType()
                 └─ 兜底选中或清空
```

### 4.4 数据 CRUD → 缓存清除

```
新增/编辑/删除数据
  → submitDataForm / handleDataDelete
       ├─ addData / updateData / delData
       ├─ useDictStore().removeDict(dataQueryParams.value.dictType)  ★ 清除缓存
       └─ getDataList()
```

### 4.5 缓存刷新

```
点击"刷新缓存"
  → handleRefreshCache()
       ├─ DELETE /system/dict/type/refreshCache (后端清除 Redis)
       ├─ useDictStore().cleanDict()                (前端清除 Map)
       └─ msgSuccess('刷新成功')
```

---

## 五、样式方案

**实现位置：** `index.vue` 第 736-803 行

内联 `<style lang="scss" scoped>`，无全局 mixin 依赖：

| 选择器 | 作用 |
|--------|------|
| `.dict-grid` | 双栏容器，`row-gap: 16px` |
| `.dict-card` | 卡片高度撑满（`height: 100%`） |
| `.dict-card__header` | 表头 flex 布局，gap 12px |
| `.dict-title-toggle` | 标题点击折叠 switch，`padding: 0 !important` |
| `.dict-title-toggle.is-collapsed::after` | 折叠时旋转箭头（45deg） |
| `.dict-card__subtitle` | 字典数据面板副标题（12px, 灰色） |
| `.dict-search` | 搜索区域折叠容器 |
| `.dict-search.is-collapsed` | 折叠时 max-height: 0, opacity: 0, pointer-events: none |
| `.dict-search` transition | max-height 0.32s cubic-bezier, opacity 0.24s ease |
| `.dict-actions` | 工具栏按钮区域，margin-bottom 12px |
| `.dict-actions :deep(.el-button)` | 按钮高度 32px, padding 0 14px, border-radius 10px |
| `.dict-table-wrap` | 表格容器，overflow-x auto |

---

## 六、潜在改进点

### 6.1 代码规模

当前 `index.vue` 为 803 行（含模板、脚本、样式），远超 250 LOC 建议阈值。主因是同一文件中维护了两套完整的状态（类型面板 + 数据面板）。可考虑拆分：

- `DictTypePanel.vue` — 类型表格 + 搜索 + 弹窗（约 350 行）
- `DictDataPanel.vue` — 数据表格 + 搜索 + 弹窗（约 350 行）
- `index.vue` — 布局编排 + 选中联动协调（约 100 行）

但当前不强制拆分。模块无特殊业务逻辑（标准 CRUD），单文件便于快速理解。

### 6.2 弹窗表单状态复用

当前类型面板和数据面板各自维护独立的弹窗/表单状态（typeDialog + typeForm vs dataDialog + dataForm），存在大量相似模式。可抽取 composable（如 `useCrudDialog`）来减少代码重复。

### 6.3 类型扩展性

`ListClassOption` 的 6 个值（default/primary/success/info/warning/danger）硬编码在组件中，与 Element Plus Tag type 耦合。若 Element Plus 新增 type 值或业务需要自定义样式，需要修改多处代码。

---

**文档维护者：** RuoYi-Vue-Plus 开发团队
**对应规格文档：** `specs/007-dict/spec.md`
**对应测试用例：** `specs/007-dict/test-cases.md`
