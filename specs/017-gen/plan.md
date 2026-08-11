# 017-gen (代码生成) - Implementation Plan

**Module No:** 017
**Module Name:** Code Generation (代码生成)
**Version:** 6.0.0 (plus-ui)
**Last Updated:** 2026-08-10

---

## 1. Implementation Goals

The code generation module frontend is fully implemented. This document describes its architecture, component hierarchy, data flow patterns, and technical decisions.

Implementation status: **COMPLETE**

---

## 2. Technology Stack

### 2.1 Core
- **Vue 3** (Composition API with `<script setup>`)
- **TypeScript** (strict types across all components and API layers)
- **Element Plus** (UI component library)
- **Vue Router** (SPA routing with query param preservation)
- **Vite** (build tool)

### 2.2 Libraries
- **highlightjs**: Code syntax highlighting in preview dialog
- **Axios**: HTTP client via `@/utils/request`

### 2.3 Internal Utilities
- `@/plugins/download`: ZIP file download
- `@/plugins/modal`: Message/confirm dialogs
- `@/plugins/tab`: Tab page management with router navigation
- `@/hooks/async/useLoading`: Async loading state wrapper
- `@/hooks/dialog/useDialogState`: Dialog visibility management
- `@/hooks/form/useDateRangeQuery`: Date range to API params mapping
- `@/hooks/form/useSearchReset`: Search form reset with extras
- `@/hooks/form/useSearchToggle`: Search panel toggle state
- `@/hooks/table/useTableSelection`: Multi-select with ids/single/multiple
- `@/utils/propTypes`: Runtime prop type validation
- `@/utils/ruoyi` (handleTree): Flat-to-tree data conversion

---

## 3. Architecture

### 3.1 Module Structure

```
src/
├── api/tool/gen/
│   ├── index.ts              # API functions with typed return values
│   └── types.ts              # TypeScript interfaces (TableVO, DbColumnVO, etc.)
├── views/tool/gen/
│   ├── index.vue             # Main list page with search, table, preview dialog
│   ├── importTable.vue       # Import table dialog (exposed show method)
│   ├── editTable.vue         # Edit config page with tabs
│   ├── basicInfoForm.vue     # Basic table info form (tab: 基本信息)
│   └── genInfoForm.vue       # Generation info + enhance options form (tab: 生成信息)
```

### 3.2 Component Hierarchy

```
index.vue
├── <el-card class="search-panel">
│   └── <el-form> search filters (dataName, tableName, tableComment, dateRange)
├── <el-card class="table-panel">
│   ├── Toolbar buttons (Generate, Import, Modify, Delete)
│   ├── <el-table> data rows with selection
│   └── <pagination>
├── <el-dialog> code preview
│   └── <el-tabs> + <highlightjs> per file
└── <importTable ref="importRef">

editTable.vue (separate route)
├── <el-tabs>
│   ├── tab "基本信息" -> <basicInfoForm ref="basicInfo">
│   ├── tab "字段信息" -> <el-table> inline editable columns
│   └── tab "生成信息" -> <genInfoForm ref="genInfo" :info :columns>
└── Submit / Cancel buttons
```

### 3.3 Pattern: Exposed Child Methods for Validation

Both `basicInfoForm.vue` and `genInfoForm.vue` expose `validate(): Promise<boolean>` via `defineExpose`. The parent `editTable.vue` calls both and proceeds only when both pass:

```typescript
const basicOk = (await basicInfo.value?.validate()) ?? false;
const genOk = (await genInfo.value?.validate()) ?? false;
if (!basicOk || !genOk) { /* show error */ return; }
```

### 3.4 Pattern: Parent-Child Communication (importTable)

`importTable.vue` exposes `show(dataName: string)` and emits `ok` event on successful import:

```typescript
// Parent
importRef.value?.show(queryParams.value.dataName);

// Child
defineExpose({ show });
emit('ok');
```

---

## 4. Data Flow

### 4.1 List Page Initialization

```
onMounted()
  ├── getDataNameList() -> populates dataNameList ref
  └── getList() -> withLoading wrapper
       └── listTable(applyDateRange(queryParams))
            └── Updates tableList, total
```

Route query handling: If `t` param differs from `uniqueId`, resets date range and form fields (handles navigation back from edit page).

### 4.2 Search Flow

```
handleQuery()
  -> sets pageNum = 1
  -> getList()
  -> listTable(applyDateRange(queryParams))
```

Date range conversion: `applyDateRange` maps `dateRange[0]` to `params.beginTime` and `dateRange[1]` to `params.endTime`.

### 4.3 Import Flow

```
openImportTable()
  -> importRef.show(queryParams.dataName)
     -> getDataNames() -> sets dataNameList
     -> getList() -> listDbTable(queryParams)
     -> User selects tables
     -> handleImportTable()
        -> importTable({ tables, dataName })
        -> emit('ok')
        -> Parent: handleQuery() refreshes list
```

### 4.4 Edit Flow

```
handleEditTable(row)
  -> router.push('/tool/gen-edit/index/' + tableId, { query: { pageNum } })

editTable.vue onMounted
  -> getGenTable(tableId)
     -> columns = detail.rows (with dictType normalization)
     -> info = { ...detail.info, with defaults }
  -> getDictOptionselect()
     -> dictOptions

submitForm()
  -> basicInfo.validate() && genInfo.validate()
  -> Normalize all column dictTypes
  -> Assemble genTable { ...info, columns, params }
  -> updateGenTable(genTable)
  -> tab.closeOpenPage({ path: '/tool/gen', query: { t, pageNum } })
```

### 4.5 Preview Flow

```
handlePreview(row)
  -> previewTable(tableId)
  -> preview.data = res.data (Record<string, string>)
  -> openPreviewDialog()
  -> preview.activeName = 'domain.java'
```

### 4.6 Generate/Download Flow

```
handleGenTable(row?)
  -> Collect tableIds from row or selectedRows
  -> Validate non-empty
  -> download.zip('/tool/gen/batchGenCode?tableIdStr=' + ids, 'ruoyi.zip')
```

### 4.7 Sync Flow

```
handleSynchDb(row)
  -> modal.confirm('确认要强制同步"[tableName]"表结构吗？')
  -> synchDb(tableId)
  -> modal.msgSuccess('同步成功')
```

---

## 5. Key Technical Decisions

### 5.1 TypeScript Composable Pattern

The v6.0 codebase uses custom composable hooks instead of inline ref/watch logic:

| Hook | Replaces |
|---|---|
| `useLoading` / `withLoading` | Manual `loading.value = true/false` in try/finally |
| `useDialogState` | Manual `dialog.visible = true/false` |
| `useDateRangeQuery` | Manual date-to-params mapping |
| `useSearchReset` | Manual reset logic with form ref |
| `useSearchToggle` | Manual `showSearch` toggle |
| `useTableSelection` | Manual `ids`, `single`, `multiple` computed refs |

Benefits: Consistent patterns, reduced boilerplate, testable isolated logic.

### 5.2 highlightjs vs pre/code Tags

v6 uses the `<highlightjs>` component for code preview instead of raw `<pre><code>` blocks. This provides proper syntax highlighting for Java, XML, TypeScript, and Vue templates.

### 5.3 Dict Type Auto-Clear

When a column's htmlType changes to a non-dict-compatible type, the dictType is automatically cleared via `normalizeColumnDictType()`:

```typescript
const DICT_HTML_TYPES = ['select', 'radio', 'checkbox', 'switch'];
const supportsDictHtmlType = (htmlType?: string) => DICT_HTML_TYPES.includes(htmlType ?? '');
```

This prevents invalid dict bindings from being saved.

### 5.4 Enhance Option Watchers

Three watchers on the genInfoForm clear dependent fields when their toggle is disabled:

```typescript
watch(() => infoForm.value.enableStatus, val => { if (!val) infoForm.value.statusField = ''; });
watch(() => infoForm.value.enableUnique, val => { if (!val) infoForm.value.uniqueFields = []; });
watch(() => infoForm.value.enableSort, val => { if (!val) infoForm.value.sortField = ''; });
```

### 5.5 Sortable Columns Filter

Only numeric and date types are eligible for sort field:

```typescript
const sortableColumns = computed(() =>
  availableColumns.value.filter(column =>
    ['Integer', 'Long', 'Double', 'BigDecimal', 'LocalDateTime'].includes(column.javaType)
  )
);
```

### 5.6 Tab Navigation with State Preservation

When returning from edit page to list page, the router carries:
- `t`: timestamp to force reactivity
- `pageNum`: previous page number

The index page checks `route.query.t != uniqueId` to detect navigation-back and restore state.

---

## 6. CSS / Styling

### 6.1 Page Shell Mixin

The list page imports `@/assets/styles/components/page-shell` and applies the `table-crud-page` mixin, providing consistent card-based layout with search panel, table panel, and toolbar styling.

### 6.2 Code Preview

Dark background (`#282c34`) on code tab panes, white color for the copy link. This mimics IDE-like code viewing.

### 6.3 Search Panel Collapse

The search card has an `is-collapsed` class toggle via `showSearch` ref, with panel-heading click handler for toggle.

---

## 7. Route Configuration

```typescript
// List page
{
  path: '/tool/gen/index',
  component: () => import('@/views/tool/gen/index.vue'),
  meta: { title: '代码生成', permission: 'tool:gen:list' }
}

// Edit page
{
  path: '/tool/gen-edit/index/:tableId',
  component: () => import('@/views/tool/gen/editTable.vue'),
  meta: { title: '修改生成配置', permission: 'tool:gen:edit' }
}
```

---

## 8. Testing Strategy

### 8.1 Unit Test Areas
- Composable hooks (`useLoading`, `useTableSelection`, `useDateRangeQuery`)
- `normalizeColumnDictType` logic
- `sortableColumns` computed filter
- Form validation rules

### 8.2 Integration Test Scenarios
- List page: search, pagination, multi-select, batch operations
- Import dialog: data source switch, DB table list, multi-select import
- Edit page: tab switching, form validation, column inline edit, dict type auto-clear
- Preview: tab switching, code rendering, copy function
- Download: single and batch ZIP download
- Sync: confirmation dialog, success message

### 8.3 E2E Test Flows
1. Login -> Navigate to Code Generation -> Search tables -> Import a table -> Edit config -> Preview -> Generate download
2. Edit column Java type and display type -> Verify dict auto-clear -> Save -> Re-open -> Verify persistence
3. Configure tree table -> Set all tree fields -> Save -> Verify tree template generation

---

## 9. Risk Assessment

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| API schema drift between frontend types and backend response | Medium | High | TypeScript interfaces anchored to backend DTOs; update types.ts when backend changes |
| highlightjs bundle size | Low | Low | Already tree-shaken; only Java/XML/TS/Vue languages loaded |
| Large table column count (>50) slowing edit page | Medium | Medium | Table uses max-height with scroll; virtual scroll could be added |
| Multi-data-source NPE if datasource list empty | Low | Medium | Guard with empty/loading states in select dropdowns |

---

## 10. Time Estimate (Reference)

| Phase | Hours | Notes |
|---|---|---|
| API layer (types + endpoints) | 2h | TypeScript interfaces, request functions |
| List page | 4h | Search, table, pagination, toolbar, preview dialog |
| Import dialog | 3h | DB table list, multi-select, parent communication |
| Edit page + tabs | 6h | Tab structure, basic info form, column table, gen info form |
| Enhance options | 3h | Toggles, conditional fields, watchers, validation |
| Testing + polish | 4h | Integration tests, edge cases, styling |
| **Total** | **22h** | ~3 working days |

---

**Document Version:** 1.0
**Created:** 2026-08-10
**Status:** Completed
