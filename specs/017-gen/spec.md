# 017-gen (代码生成) - Feature Specification

**Module No:** 017
**Module Name:** Code Generation (代码生成 / Code Generator)
**Category:** System Tools
**Version:** 6.0.0 (plus-ui)
**Last Updated:** 2026-08-10

---

## 1. Feature Overview

The Code Generation module is the core productivity tool of plus-ui. It automatically generates complete CRUD code from database table structures. The module supports multiple data sources, two template categories (single-table CRUD and tree table), and dual frontend framework targets (Vue / React). It produces backend Java code, frontend Vue/TS (or React) code, and SQL scripts, eliminating repetitive boilerplate work.

### 1.1 Core Capabilities

| Capability | Description |
|---|---|
| **Multi-data-source** | Select from any configured datasource; import table structures across different databases |
| **Table import** | Import database table metadata into the gen_table/gen_table_column configuration store |
| **Code config** | Configure package path, module name, business name, function name, author, and frontend template |
| **Column config** | Edit per-column Java type, HTML display type, query mode, dictionary binding, insert/edit/list/query flags |
| **Template selection** | CRUD single-table or Tree table; Vue or React frontend template |
| **Enhance options** | Export capability toggle, status field toggle, combined unique validation, sort adjustment |
| **Code preview** | Online preview of all generated code files with syntax highlighting |
| **Code download** | Download generated code as a ZIP archive (single or batch) |
| **Sync database** | Synchronize database table structure changes back into the generation config |
| **Delete config** | Remove imported generation configs (single or batch) |

### 1.2 Differences from RuoYi-Vue and v5.x

| Feature | RuoYi-Vue (v3) | v5.x plus-ui | v6.0 plus-ui |
|---|---|---|---|
| ORM | MyBatis | MyBatis-Plus | MyBatis-Plus |
| Multi-data-source | No | Yes | Yes |
| Data objects | DO/DTO | BO/VO | BO/VO |
| Frontend template | Vue2 only | Vue3 only | Vue + React |
| Enhance options | None | None | Export, Status, Unique, Sort |
| Tree enhancements | Tree code/parent/name | Tree code/parent/name | + root value, ancestors field, tree sort field |
| Frontend language | JavaScript | TypeScript | TypeScript |
| Composable hooks | None | None | useLoading, useDateRangeQuery, useSearchToggle, useSearchReset, useTableSelection, useDialogState |
| Code preview | pre/code tags | pre/code tags | highlightjs component |

### 1.3 Business Rules

1. **Table name uniqueness**: Within the same data source, a table name cannot be imported more than once.
2. **Data source isolation**: Table structures from different data sources are managed independently.
3. **Template matching**: Code structure is generated according to the selected template type (crud/tree) and frontend type (vue/react).
4. **Field preservation**: When syncing from database, user-configured query types and dictionary types are preserved.
5. **Column dict auto-clear**: If htmlType is changed to a non-dict-compatible type (anything other than select/radio/checkbox/switch), the dictType is automatically cleared.
6. **Enhance toggle resets**: Disabling Status, Unique, or Sort toggles clears their associated field selections.
7. **Tree conditionals**: Tree-specific fields (treeCode, treeParentCode, treeName, treeRootValue, treeAncestorsField, treeOrderField) only appear when tplCategory is "tree".
8. **Frontend type validation**: frontendType only accepts alphanumeric characters, underscores, and hyphens.

---

## 2. Detailed Functional Design

### 2.1 Code Generation List (index.vue)

**Route:** `/tool/gen/index`
**Permission:** `tool:gen:list`

Search filters (collapsible panel):
- Data source name (`dataName`) - el-select with filterable, clearable, "All" option
- Table name (`tableName`) - el-input, fuzzy match, Enter triggers search
- Table comment (`tableComment`) - el-input, fuzzy match, Enter triggers search
- Create time range - el-date-picker daterange, value-format YYYY-MM-DD

Table columns:
| Column | Field | Notes |
|---|---|---|
| Checkbox | selection | Multi-select |
| Sequence No | index | Computed: (pageNum-1)*pageSize + $index + 1 |
| Data Source | dataName | Overflow tooltip |
| Table Name | tableName | Overflow tooltip |
| Table Comment | tableComment | Overflow tooltip |
| Entity | className | Overflow tooltip |
| Create Time | createTime | Width 160 |
| Update Time | updateTime | Width 160 |
| Actions | - | Width 330: Preview, Edit, Delete, Sync, Generate |

Toolbar buttons:
| Button | Icon | Permission | Disabled when |
|---|---|---|---|
| Generate | Download | `tool:gen:code` | - |
| Import | Upload | `tool:gen:import` | - |
| Modify | Edit | `tool:gen:edit` | single (no single row selected) |
| Delete | Delete | `tool:gen:remove` | multiple (no rows selected) |

Row actions:
| Action | Icon | Permission |
|---|---|---|
| Preview | View | `tool:gen:preview` |
| Edit | Edit | `tool:gen:edit` |
| Delete | Delete | `tool:gen:remove` |
| Sync | Refresh | `tool:gen:edit` |
| Generate Code | Download | `tool:gen:code` |

### 2.2 Import Table Dialog (importTable.vue)

**Component exposed method:** `show(dataName: string)`
**Width:** 1100px, top 5vh

Search filters:
- Data source name (`dataName`) - el-select filterable
- Table name (`tableName`) - el-input
- Table comment (`tableComment`) - el-input

Table columns (height 260px):
| Column | Field | Notes |
|---|---|---|
| Checkbox | selection | Multi-select |
| Table Name | tableName | Overflow tooltip |
| Table Comment | tableComment | Overflow tooltip |
| Create Time | createTime | - |
| Update Time | updateTime | - |

Behavior:
1. `show(dataName)` called by parent: fetches dataNameList, sets current dataName, queries DB table list, opens dialog
2. Row click toggles selection via `tableRef.toggleRowSelection`
3. On confirm: validates selection, calls `importTable({ tables, dataName })`, emits `ok` event on success
4. Pagination component included

### 2.3 Edit Table Config Page (editTable.vue)

**Route:** `/tool/gen-edit/index/:tableId`
**Permission:** `tool:gen:edit`

Three tabs:
1. **Basic Info** (basicInfoForm.vue)
2. **Column Info** (inline edit table)
3. **Generation Info** (genInfoForm.vue)

On mount:
- Loads table detail via `getGenTable(tableId)`
- Loads dict options via `getDictOptionselect()`
- Normalizes column dict types (clears dictType for non-dict htmlTypes)

Submit:
- Validates both basicInfo and genInfo forms
- Normalizes all column dictTypes
- Assembles `genTable` object with columns and params (tree codes, parentMenuId, enhance options)
- Calls `updateGenTable(genTable)`
- On success, closes the tab and navigates back to list with preserved pageNum

### 2.4 Basic Info Form (basicInfoForm.vue)

Fields:
| Field | Control | Required | Validation |
|---|---|---|---|
| Table Name | el-input | Yes | `{ required: true, message: '请输入表名称' }` |
| Table Comment | el-input | Yes | `{ required: true, message: '请输入表描述' }` |
| Entity Class Name | el-input | Yes | `{ required: true, message: '请输入实体类名称' }` |
| Author | el-input | Yes | `{ required: true, message: '请输入作者' }` |
| Remark | el-input textarea (3 rows) | No | - |

Exposes `validate(): Promise<boolean>` for parent validation.

### 2.5 Generation Info Form (genInfoForm.vue)

Core fields:
| Field | Control | Required | Notes |
|---|---|---|---|
| Template Category | el-select | Yes | crud (single table) / tree (tree table) |
| Package Path | el-input | Yes | e.g. org.dromara.system |
| Module Name | el-input | Yes | e.g. system |
| Business Name | el-input | Yes | e.g. user |
| Function Name | el-input | Yes | e.g. 用户 |
| Parent Menu | el-tree-select | No | Tree from menu API, check-strictly, filterable |
| Frontend Template | el-radio-group | Yes | Vue / React, validated with `/^[A-Za-z0-9_-]+$/` |

Enhance options:
| Toggle | Field When On | Description |
|---|---|---|
| Export capability (`enableExport`) | (none) | Disables export API and button in generated code |
| Status toggle (`enableStatus`) | `statusField` (select from available columns) | Generates changeStatus endpoint and list status switch column |
| Combined unique validation (`enableUnique`) | `uniqueFields` (multi-select from available columns) | Generates combined unique validation for insert and update |
| Sort adjustment (`enableSort`) | `sortField` (select from sortable columns: Integer/Long/Double/BigDecimal/LocalDateTime) | Generates updateSort endpoint and inline sort input on list |

Tree-specific fields (visible when tplCategory === 'tree'):
| Field | Control | Notes |
|---|---|---|
| Tree Code Field | el-select (from available columns) | e.g. dept_id |
| Tree Parent Code Field | el-select (from available columns) | e.g. parent_id |
| Tree Name Field | el-select (from available columns) | e.g. dept_name |
| Root Node Value | el-input | Default "0" |
| Ancestor Field | el-select (from available columns) | Automatically maintains ancestor chain |
| Tree Sort Field | el-select (from sortable columns) | Default sort order for tree list |

Watch behavior:
- Disabling `enableStatus` clears `statusField`
- Disabling `enableUnique` clears `uniqueFields`
- Disabling `enableSort` clears `sortField`

Exposes `validate(): Promise<boolean>` for parent validation.

### 2.6 Column Info Edit Table

Inline-editable table embedded in editTable.vue tab "columnInfo".

Columns:
| Column | Control | Values / Notes |
|---|---|---|
| Sequence | Type index | Read-only |
| Column Name | Text | Read-only, prop columnName |
| Column Comment | el-input | Editable |
| Physical Type | Text | Read-only, prop columnType |
| Java Type | el-select | Long, String, Integer, Double, BigDecimal, LocalDateTime, Boolean |
| Java Property | el-input | Editable |
| Insert | el-checkbox | true-value="1", false-value="0" |
| Edit | el-checkbox | true-value="1", false-value="0" |
| List | el-checkbox | true-value="1", false-value="0" |
| Query | el-checkbox | true-value="1", false-value="0" |
| Query Type | el-select | EQ, NE, GT, GE, LT, LE, LIKE, BETWEEN |
| Required | el-checkbox | true-value="1", false-value="0" |
| Display Type | el-select | input, inputNumber, textarea, select, radio, checkbox, switch, datetime, imageUpload, fileUpload, editor |
| Dict Type | el-select (filterable, clearable) | Disabled when htmlType is not select/radio/checkbox/switch; populated from dict API |

`handleHtmlTypeChange(row)`: clears dictType if new htmlType is not dict-compatible.

### 2.7 Code Preview Dialog

**Trigger:** Row "Preview" button
**Width:** 80%, top 5vh
**Title:** 代码预览

Content:
- el-tabs with one tab per generated file
- Tab label: filename extracted between last "/" and ".ftl"
- Each tab: copy link (v-copyText directive) + highlightjs component for syntax highlighting
- Default active tab: "domain.java"
- Dark background (#282c34) with white copy link

API: `GET /tool/gen/preview/{tableId}` returns `Record<string, string>` (filename -> code content)

### 2.8 Code Download

**Single download:** Row "Generate Code" button
**Batch download:** Toolbar "Generate" button (uses selected rows)

Logic:
1. Collect tableIds from row or selectedRows
2. Validate non-empty selection
3. Call `download.zip('/tool/gen/batchGenCode?tableIdStr=' + ids, 'ruoyi.zip')`

### 2.9 Sync Database

**Trigger:** Row "Sync" button
**Permission:** `tool:gen:edit`

Logic:
1. Confirmation dialog: `确认要强制同步"[tableName]"表结构吗？`
2. Call `synchDb(tableId)`
3. Success message, no list refresh (caller expected to handle)

### 2.10 Delete Configuration

**Trigger:** Row "Delete" button or toolbar "Delete" button
**Permission:** `tool:gen:remove`

Logic:
1. Confirm dialog with tableIds
2. Call `delTable(tableIds)`
3. Refresh list
4. Success message

### 2.11 Data Source Selector

The data source dropdown appears in:
- List page search filter
- Import table dialog

API: `GET /tool/gen/getDataNames` returns `string[]`
Loading: Called on mount in list page; called in `show()` method in import dialog

---

## 3. User Stories

### US-01: Developer imports DB tables for code generation
**As a** developer
**I want to** select tables from a database and import their structures into the code generator
**So that** I can configure and generate CRUD code for them

Acceptance criteria:
- Can select a data source from the dropdown
- Can search tables by name or comment
- Can multi-select tables
- Imported tables appear in the generation list with auto-initialized config

### US-02: Developer configures generation options
**As a** developer
**I want to** customize package path, module name, business name, and enhance options
**So that** the generated code fits my project structure

Acceptance criteria:
- Can select CRUD or Tree template
- Can select Vue or React frontend template
- Can configure export, status toggle, unique validation, sort adjustment
- For tree tables, can configure tree code, parent code, name, root value, ancestor, and sort fields
- All configuration is validated before submission

### US-03: Developer previews and downloads generated code
**As a** developer
**I want to** preview generated code online and download it as a ZIP file
**So that** I can verify correctness before integrating into my project

Acceptance criteria:
- Preview shows all generated files in tabbed interface with syntax highlighting
- Can copy individual file content
- Can download single or batch ZIP archive
- Default active tab is domain.java

### US-04: Developer syncs DB changes into generation config
**As a** developer
**I want to** synchronize database table structure changes
**So that** my generation config reflects the latest schema

Acceptance criteria:
- Sync reads latest table structure from database
- Preserves user-configured query types and dictionary types
- Confirmation dialog prevents accidental sync

### US-05: Developer edits per-column settings
**As a** developer
**I want to** fine-tune each column's Java type, HTML display type, query mode, and field flags
**So that** the generated forms and tables match my UI requirements

Acceptance criteria:
- Can change Java type for each column
- Can set display type (input, select, datetime, editor, etc.)
- Can bind dictionary types to select/radio/checkbox/switch columns
- Dictionary type auto-clears when display type changes to non-dict-compatible
- Can toggle insert/edit/list/query flags per column

---

## 4. Acceptance Scenarios

### Scenario 1: Import a single table successfully
**Given** the system has a configured data source "master"
**When** the user opens the Import dialog, selects "master", searches for "test_order", selects it, and clicks Confirm
**Then** the table is imported, the dialog closes, and the list refreshes showing "test_order" with auto-initialized className "TestOrder"

### Scenario 2: Generate and download code
**Given** a table "sys_user" is already imported and configured
**When** the user clicks the "Generate Code" action button on the row
**Then** a ZIP file named "ruoyi.zip" downloads containing Java entity, mapper, service, controller, XML, and Vue/TS files

### Scenario 3: Preview code with syntax highlighting
**Given** a configured table exists
**When** the user clicks "Preview"
**Then** a dialog opens with tabs for each generated file, code is syntax-highlighted on a dark background, and the copy button copies code to clipboard

### Scenario 4: Sync after DB column addition
**Given** the "sys_user" table had a new column "phone" added in the database
**When** the user clicks "Sync" and confirms
**Then** the new column "phone" appears in the column info table with its type auto-detected, and existing column configs (query types, dict types) are preserved

### Scenario 5: Configure tree table generation
**Given** a "sys_dept" table is imported
**When** the user edits config, sets tplCategory to "tree", selects treeCode "dept_id", treeParentCode "parent_id", treeName "dept_name", and sets frontendType to "vue"
**Then** the generated code includes tree-specific query methods and the Vue page renders as a tree component

### Scenario 6: Enable status toggle with field selection
**Given** an edit page with columns loaded
**When** the user enables "Status Toggle" and selects "status" as the status field
**Then** validation requires statusField to be non-empty, and on save, the params include enableStatus=true and statusField="status"

---

## 5. Technical Implementation Notes

### 5.1 Component Architecture

```
index.vue (list page)
├── importTable.vue (import dialog, exposed via ref)
├── editTable.vue (edit page, separate route)
│   ├── basicInfoForm.vue (basic info tab)
│   └── genInfoForm.vue (generation info tab)
```

### 5.2 Composable Hooks Used

| Hook | Purpose | Source |
|---|---|---|
| `useLoading` | Loading state with `withLoading` wrapper | `@/hooks/async/useLoading` |
| `useDialogState` | Dialog visibility + title state | `@/hooks/dialog/useDialogState` |
| `useDateRangeQuery` | Date range to beginTime/endTime mapping | `@/hooks/form/useDateRangeQuery` |
| `useSearchReset` | Search form reset with extras | `@/hooks/form/useSearchReset` |
| `useSearchToggle` | Search panel show/hide state | `@/hooks/form/useSearchToggle` |
| `useTableSelection` | Table row selection with ids/single/multiple | `@/hooks/table/useTableSelection` |

### 5.3 Key Libraries

- **highlightjs**: Code syntax highlighting in preview dialog
- **Element Plus**: UI component library (el-table, el-form, el-dialog, el-tabs, etc.)
- **Vue Router**: Page navigation with query params preservation
- **download plugin** (`@/plugins/download`): ZIP file download utility
- **modal plugin** (`@/plugins/modal`): Message and confirmation dialogs
- **tab plugin** (`@/plugins/tab`): Tab page close with router navigation

### 5.4 API Endpoints

| Method | Endpoint | Permission | Description |
|---|---|---|---|
| GET | `/tool/gen/list` | `tool:gen:list` | Paginated list of imported tables |
| GET | `/tool/gen/{tableId}` | `tool:gen:query` | Table detail with columns |
| GET | `/tool/gen/db/list` | `tool:gen:list` | Paginated list of database tables |
| POST | `/tool/gen/importTable` | `tool:gen:import` | Import tables by name |
| PUT | `/tool/gen` | `tool:gen:edit` | Update generation config |
| DELETE | `/tool/gen/{tableIds}` | `tool:gen:remove` | Delete config(s) |
| GET | `/tool/gen/preview/{tableId}` | `tool:gen:preview` | Preview generated code |
| GET | `/tool/gen/batchGenCode` | `tool:gen:code` | Batch download ZIP |
| GET | `/tool/gen/synchDb/{tableId}` | `tool:gen:edit` | Sync DB structure |

### 5.5 Permission Identifiers

| Identifier | Controls |
|---|---|
| `tool:gen:list` | Page access, list query |
| `tool:gen:query` | Detail query |
| `tool:gen:import` | Import button, import API |
| `tool:gen:edit` | Edit button, modify API, sync button |
| `tool:gen:remove` | Delete button, delete API |
| `tool:gen:preview` | Preview button, preview API |
| `tool:gen:code` | Generate button, download API |

---

## 6. Data Flow

### 6.1 Import Flow
```
User selects data source -> Queries DB tables -> Selects tables ->
POST /tool/gen/importTable -> Backend reads metadata -> Saves gen_table + gen_table_column
```

### 6.2 Edit Flow
```
User clicks Edit -> GET /tool/gen/{tableId} -> Populates forms + column table ->
User modifies -> Validates forms + normalizes columns ->
PUT /tool/gen -> Backend updates config -> Navigates back to list
```

### 6.3 Generate Flow
```
User clicks Generate -> Collects tableIds -> GET /tool/gen/batchGenCode?tableIdStr={ids} ->
Backend renders Velocity templates -> Returns ZIP -> Browser downloads
```

### 6.4 Sync Flow
```
User confirms sync -> GET /tool/gen/synchDb/{tableId} ->
Backend reads current DB schema -> Diffs with config -> Updates gen_table_column (preserving user configs)
```

---

## 7. Dependencies and Constraints

### 7.1 External Dependencies
- Backend: RuoYi-Vue-Plus (Spring Boot + MyBatis-Plus + Velocity + Anyline)
- UI: Element Plus 2.x
- Build: Vite + TypeScript

### 7.2 Database Tables (Backend)
- `gen_table`: Code generation table config
- `gen_table_column`: Code generation column config

### 7.3 Route Configuration
- `/tool/gen/index` -> `src/views/tool/gen/index.vue`
- `/tool/gen-edit/index/:tableId` -> `src/views/tool/gen/editTable.vue`

---

## 8. Version History

| Version | Date | Changes |
|---|---|---|
| 6.0.0 | 2026-08-10 | Refactored with TypeScript composables; added frontendType (Vue/React); added enhance options (export, status, unique, sort); added tree enhancements (root value, ancestors, sort field); replaced pre/code with highlightjs component; switched from proxy to modal/download plugins |

---

**Document Version:** 1.0
**Created:** 2026-08-10
**Status:** Completed
