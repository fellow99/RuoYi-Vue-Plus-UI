# 010-operlog -- Implementation Plan

**Module:** 010 | **Name:** Operation Log (操作日志) | **Spec:** [spec.md](./spec.md)  
**Branch:** `[010-operlog]` | **Date:** 2026-08-10 | **Version:** 6.0.0

---

## 1. Summary

The Operation Log module is a read-only query module. All log records are created exclusively by backend AOP interceptors; the frontend provides search, inspection, export, and bulk-delete capabilities. The implementation already exists in v6.0.0. This plan documents the architecture, patterns, and component relationships as they stand.

**Tech approach:**

- Vue 3 Composition API (`<script setup lang="ts">`)
- Element Plus component library (`el-table`, `el-dialog`, `el-descriptions`, `el-date-picker`)
- `vue-json-pretty` for syntax-highlighted JSON display
- Composable hooks for loading, search, sort, selection, and date-range concerns
- Dictionary-driven dropdowns and tag rendering
- `modal` plugin for confirmation dialogs
- `requestDownload` utility for Excel export via `application/octet-stream` blob

---

## 2. Technical Context

| Dimension | Detail |
|-----------|--------|
| Language / Version | TypeScript 5.x, Vue 3.4+ |
| UI Library | Element Plus 2.x |
| JSON Display | `vue-json-pretty` (VueJsonPretty component) |
| HTTP Client | Axios (wrapped in `@/utils/request`) |
| State Management | Local `reactive` / `ref` (no Pinia store) |
| Routing | Vue Router, path `/monitor/operlog` |
| Backend API | `GET /monitor/operlog/list`, `DELETE /monitor/operlog/:id`, `DELETE /monitor/operlog/clean`, `POST /monitor/operlog/export` |
| Permissions | `monitor:operlog:list`, `monitor:operlog:query`, `monitor:operlog:remove`, `monitor:operlog:export` |
| Scope | 1 main page (`index.vue`), 1 dialog component (`operInfoDialog.vue`), 1 API module (`index.ts` + `types.ts`) |

---

## 3. File Structure

```
src/
├── views/monitor/operlog/
│   ├── index.vue              # Main list page (template + script + scoped style)
│   └── operInfoDialog.vue     # Detail dialog component
├── api/monitor/operlog/
│   ├── index.ts               # API functions: list(), delOperlog(), cleanOperlog()
│   └── types.ts               # TypeScript interfaces: OperLogQuery, OperLogVO, OperLogForm

specs/010-operlog/
├── spec.md                    # Feature specification (this repo)
├── plan.md                    # Implementation plan (this file)
└── test-cases.md              # Test cases
```

---

## 4. Query-Only Pattern

This module follows a **query-only CRUD pattern**: no add, no edit. The pattern consists of:

### 4.1 Reactive State

```typescript
// src/views/monitor/operlog/index.vue (lines 208-289)
const data = reactive<PageData<OperLogForm, OperLogQuery>>({
  form: { /* all OperLogForm fields with defaults */ },
  queryParams: {
    pageNum: 1,
    pageSize: 10,
    operIp: '',
    title: '',
    operName: '',
    // ... additional v6 fields: userId, deptId, clientKey, deviceType, browser, os
    businessType: '',
    status: '',
    orderByColumn: 'operTime',
    isAsc: 'descending'
  },
  rules: {}
});
```

`PageData` is a generic wrapper providing `form`, `queryParams`, and `rules` slots. For query-only modules, `form` and `rules` exist for type consistency but `form` is only used when passing row data to the detail dialog.

### 4.2 Server-Side Sort

```typescript
// Lines 299-304
const { defaultSort, handleSortChange, resetSort } = useTableSortQuery<OperLogQuery>({
  queryParams,
  tableRef: operLogTableRef,
  defaultSort: { prop: 'operTime', order: 'descending' },
  onSortChange: getList
});
```

The composable `useTableSortQuery` watches the table's `sort-change` event, maps column `prop` to `orderByColumn`, maps `order` to `isAsc`, and calls `getList`.

### 4.3 Date Range to Query Mapping

```typescript
// Lines 231, 294
const { dateRange, applyDateRange, resetDateRange } = useDateRangeQuery();

const getList = async () => {
  await withLoading(async () => {
    const res = await list(applyDateRange(queryParams.value));
    // ...
  });
};
```

`useDateRangeQuery` provides `applyDateRange()` which splits the `dateRange` array into `params.beginTime` and `params.endTime` before the API call, and `resetDateRange()` which clears the picker and the params.

### 4.4 Table Selection

```typescript
// Lines 285-289
const { ids, multiple, handleSelectionChange } = useTableSelection<OperLogVO>(
  item => item.operId
);
```

`useTableSelection` extracts the id key from selected rows. `ids` is a computed array; `multiple` is a computed boolean driving the Delete button's `:disabled` binding.

### 4.5 Search & Reset

```typescript
// Lines 314-324
const { resetQuery } = useSearchReset({
  queryFormRef,
  queryParams,
  pageNumKey: 'pageNum',
  resetExtras: () => { resetDateRange(); },
  afterReset: () => { resetSort(); }
});
```

`handleQuery` resets `pageNum` to 1 before calling `getList`. `resetQuery` clears all form inputs, resets date range through `resetExtras`, re-applies default sort through `afterReset`, then reloads.

### 4.6 Status Loading

```typescript
// Line 228
const { loading, withLoading } = useLoading(true);
```

`withLoading` wraps an async function, setting `loading = true` before execution and `loading = false` after (on success or error). The initial `true` triggers loading on mount.

---

## 5. JSON Detail Display Component

### 5.1 Component: `operInfoDialog.vue`

**Key design decisions:**

- **`v-model="open"`** on `el-dialog`: reactive open/close with `@closed` handler that nullifies `info` to free memory.
- **`el-descriptions`** with `:column="1"` and `border`: all fields in a single-column bordered layout.
- **Status tag**: `el-tag type="success"` for status 0, `type="danger"` for status 1.
- **Login info**: a single concatenated string `operName / deptName / clientKey / deviceType / browser / OS / operIp / operLocation` separated by slashes, with `-` fallback for missing values.
- **Error message**: conditionally rendered (`v-if="info.status === 1"`) in red text (`class="text-danger"`).

### 5.2 JSON Parsing: `formatToJsonObject`

```typescript
// operInfoDialog.vue lines 93-99
function formatToJsonObject(data: string) {
  try {
    return JSON.parse(data);
  } catch (error) {
    return data;  // fallback: raw string, no crash
  }
}
```

Wrapped in `try/catch` because `operParam` and `jsonResult` from the backend are JSON strings but may be malformed or empty. VueJsonPretty receives either a parsed object (rendered as formatted JSON tree) or the raw string (rendered as plain text).

### 5.3 VueJsonPretty Integration

```html
<VueJsonPretty :data="formatToJsonObject(info.operParam)" />
```

- Import: `import VueJsonPretty from 'vue-json-pretty';`
- CSS: `import 'vue-json-pretty/lib/styles.css';`
- Container: `<div class="max-h-300px overflow-y-auto">` for scrollable JSON

### 5.4 Exposed API

```typescript
defineExpose({ openDialog, closeDialog });
```

The parent calls `operInfoDialogRef.value.openDialog(row as OperLogForm)` to pass a row and open the dialog.

---

## 6. Business Type Enum & Dictionaries

Three dictionaries are loaded via `useDict()`:

| Dict Key | Usage | Rendered By |
|----------|-------|-------------|
| `sys_oper_type` | Business type filter dropdown + table column + detail dialog | `dict-tag` component / `selectDictLabel()` |
| `sys_common_status` | Status filter dropdown + table column | `dict-tag` component |
| `sys_device_type` | Device type filter dropdown + table column + detail dialog | `dict-tag` component / `selectDictLabel()` |

`useDict()` is a composable that returns reactive `ref`s populated from the backend dict cache. The values are unwrapped with `toRefs<any>(useDict(...))` at module level.

`selectDictLabel(options, value)` looks up the label string for a given dict value; used in `typeFormat()` and `deviceTypeFormat()`.

---

## 7. Export Mechanism

```typescript
// index.vue lines 353-361
const handleExport = () => {
  requestDownload(
    'monitor/operlog/export',
    { ...queryParams.value },
    `operlog_${new Date().getTime()}.xlsx`
  );
};
```

**Flow:**

1. `requestDownload(url, params, filename)` is imported from `@/utils/request`.
2. It sends a POST request with the current query params, expecting a binary blob response.
3. The utility creates an invisible `<a>` element, sets `href` to a blob URL from the response, sets `download` to the filename, and programmatically clicks it.
4. HTTP `Content-Disposition: attachment; filename=...` from the backend is ignored in favor of the frontend-defined filename for consistency.
5. The timestamp in the filename prevents cache collisions.

---

## 8. Date Range Picker

```html
<el-date-picker
  v-model="dateRange"
  value-format="YYYY-MM-DD HH:mm:ss"
  type="daterange"
  range-separator="-"
  start-placeholder="开始日期"
  end-placeholder="结束日期"
  :default-time="[new Date(2000, 1, 1, 0, 0, 0), new Date(2000, 1, 1, 23, 59, 59)]"
/>
```

- `value-format="YYYY-MM-DD HH:mm:ss"`: the `v-model` array contains two ISO-like strings with time components (required by the backend for range queries).
- `default-time`: ensures the start date defaults to `00:00:00` and the end date to `23:59:59` when the user only picks dates without times.
- The `useDateRangeQuery` composable maps the two-element array into `beginTime` / `endTime` query params.

---

## 9. Permission Wiring

The `v-hasPermi` directive gates all action buttons:

| Permission | Controls |
|------------|----------|
| `monitor:operlog:query` | View (detail) button |
| `monitor:operlog:remove` | Delete button + Clean button |
| `monitor:operlog:export` | Export button |
| `monitor:operlog:list` | Page-level access (router guard) |

The directive removes the DOM element entirely when the user lacks the permission (not just disabled).

---

## 10. Styling

### 10.1 Page Shell Mixin

```scss
@use '@/assets/styles/components/page-shell' as pageShell;
@include pageShell.table-crud-page;
```

The `table-crud-page` mixin applies the standard page layout: `.app-container` base, `.search-wrap` with collapsible card, `.table-panel` with toolbar shell, and responsive spacing.

### 10.2 Detail Dialog Custom Styles

```scss
:deep(.el-descriptions__label) { min-width: 100px; }
:deep(.el-descriptions__content) { max-width: 300px; }
```

Label column is fixed-width to prevent layout shift; content column wraps at 300px.

---

## 11. Dependencies

| Dependency | Version | Purpose |
|-----------|---------|---------|
| vue | ^3.4 | Framework |
| element-plus | ^2.x | UI components |
| vue-json-pretty | ^2.x | JSON tree display |
| axios | ^1.x | HTTP client |
| @/utils/request | internal | Axios wrapper with interceptors |
| @/utils/ruoyi | internal | `parseTime()`, `selectDictLabel()` |
| @/utils/dict | internal | `useDict()` composable |
| @/plugins/modal | internal | `modal.confirm()`, `modal.msgSuccess()` |
| @/hooks/async/useLoading | internal | Loading state composable |
| @/hooks/form/useDateRangeQuery | internal | Date range to query mapping |
| @/hooks/form/useSearchReset | internal | Search form reset logic |
| @/hooks/form/useSearchToggle | internal | Search panel collapse toggle |
| @/hooks/table/useTableSelection | internal | Multi-select with id extraction |
| @/hooks/table/useTableSortQuery | internal | Server-side sort integration |

---

## 12. Risk & Mitigation

| Risk | Severity | Mitigation |
|------|----------|------------|
| Backend API version drift (new fields in v6) | Medium | Types in `types.ts` are the single source of truth; regenerated from backend OpenAPI when available |
| Large JSON payloads exceeding browser memory | Low | `max-h-300px` + `overflow-y-auto` limits render area; `try/catch` prevents parse crashes |
| Export timeout for 100K+ records | Medium | Export sends current query params to backend; backend handles pagination internally for export |
| Permission directive not synced after login state change | Low | `v-hasPermi` is re-evaluated on component re-render (default Vue reactivity) |
