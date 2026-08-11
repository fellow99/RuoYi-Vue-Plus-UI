# 017-gen (代码生成) - Test Cases

**Module No:** 017
**Module Name:** Code Generation (代码生成)
**Version:** 6.0.0 (plus-ui)
**Last Updated:** 2026-08-10

---

## Test Case Format

Each test case follows:

```
TC-XXX: [Title]
Priority: P0 / P1 / P2
Component: [component name]
Preconditions: [setup requirements]
Steps:
  1. [action]
  2. [action]
Expected: [expected outcome]
```

---

## 1. List Page (index.vue)

### TC-001: Page loads and displays table list
**Priority:** P0
**Component:** index.vue
**Preconditions:** Backend running, user logged in with `tool:gen:list` permission
**Steps:**
1. Navigate to `/tool/gen/index`
2. Wait for data to load
**Expected:** Table displays imported generation configs. Columns: checkbox, sequence no, data source, table name, table comment, entity, create time, update time, actions. Pagination visible if total > 0.

### TC-002: Search by data source
**Priority:** P0
**Component:** index.vue
**Preconditions:** Multiple data sources configured, tables imported in different data sources
**Steps:**
1. Open data source dropdown
2. Select a specific data source
3. Click "搜索" button
**Expected:** Table filters to show only records from the selected data source. Dropdown includes "全部" option to clear filter.

### TC-003: Search by table name (fuzzy)
**Priority:** P0
**Component:** index.vue
**Preconditions:** Multiple tables imported
**Steps:**
1. Type partial table name in "表名称" input
2. Press Enter or click "搜索"
**Expected:** Table filters to records whose tableName contains the typed string (case-insensitive on backend).

### TC-004: Search by table comment (fuzzy)
**Priority:** P1
**Component:** index.vue
**Preconditions:** Tables with various descriptions imported
**Steps:**
1. Type keyword in "表描述" input
2. Press Enter
**Expected:** Table filters to matching records.

### TC-005: Search by date range
**Priority:** P1
**Component:** index.vue
**Preconditions:** Tables created on different dates
**Steps:**
1. Click date range picker
2. Select start and end dates
3. Click "搜索"
**Expected:** Table filters to records created within the selected date range. API receives `beginTime` and `endTime` params.

### TC-006: Reset search filters
**Priority:** P1
**Component:** index.vue
**Preconditions:** Search filters applied
**Steps:**
1. Apply various search filters
2. Click "重置" button
**Expected:** All search fields reset to defaults (empty/All). Date range cleared. Table refreshes with full unfiltered list.

### TC-007: Toggle search panel collapse
**Priority:** P2
**Component:** index.vue
**Preconditions:** Page loaded
**Steps:**
1. Click the search panel header (筛选条件)
**Expected:** Search panel collapses/expands. Card gets `is-collapsed` class when collapsed.

### TC-008: Pagination navigation
**Priority:** P0
**Component:** index.vue
**Preconditions:** More than 10 records exist
**Steps:**
1. Click page 2
2. Change page size to 20
**Expected:** Table loads page 2 data. Page size change resets to page 1 with new size. URL/state reflects current page.

### TC-009: Multi-select rows
**Priority:** P0
**Component:** index.vue
**Preconditions:** Multiple records loaded
**Steps:**
1. Check first row checkbox
2. Check second row checkbox
**Expected:** Both rows selected. "Modify" button enabled (single becomes false). "Delete" button enabled (multiple becomes false). Toolbar buttons reflect selection state.

### TC-010: Select all via header checkbox
**Priority:** P1
**Component:** index.vue
**Preconditions:** Multiple records loaded
**Steps:**
1. Click header checkbox
**Expected:** All rows on current page selected. Click again to deselect all.

---

## 2. Import Table Dialog (importTable.vue)

### TC-020: Open import dialog
**Priority:** P0
**Component:** importTable.vue, index.vue
**Preconditions:** List page loaded
**Steps:**
1. Click "导入" button in toolbar
**Expected:** Dialog opens with title "导入表". Data source dropdown populated. DB table list loaded for current/default data source.

### TC-021: Load DB tables for selected data source
**Priority:** P0
**Component:** importTable.vue
**Preconditions:** Dialog open
**Steps:**
1. Select a different data source from dropdown
**Expected:** DB table list reloads showing tables from the selected data source. Table shows columns: checkbox, table name, table comment, create time, update time.

### TC-022: Search DB tables by name
**Priority:** P1
**Component:** importTable.vue
**Preconditions:** Dialog open, many tables in database
**Steps:**
1. Type table name in "表名称" input
2. Click "搜索"
**Expected:** DB table list filters to matching tables.

### TC-023: Search DB tables by comment
**Priority:** P2
**Component:** importTable.vue
**Preconditions:** Dialog open
**Steps:**
1. Type keyword in "表描述" input
2. Click "搜索"
**Expected:** DB table list filters to matching tables.

### TC-024: Reset DB table search
**Priority:** P1
**Component:** importTable.vue
**Preconditions:** Search filters applied
**Steps:**
1. Apply search filters
2. Click "重置"
**Expected:** Search form resets. DB table list reloads with full unfiltered results.

### TC-025: Select tables for import
**Priority:** P0
**Component:** importTable.vue
**Preconditions:** Dialog open, DB tables loaded
**Steps:**
1. Check first table checkbox
2. Check second table checkbox
**Expected:** Both tables selected. `tables` array contains their tableName values.

### TC-026: Import tables successfully
**Priority:** P0
**Component:** importTable.vue
**Preconditions:** Tables selected
**Steps:**
1. Click "确定" button
**Expected:** Loading indicator shown. API `POST /tool/gen/importTable` called with `{ tables: "table1,table2", dataName: "master" }`. Success message displayed. Dialog closes. Parent list refreshes. Newly imported tables appear.

### TC-027: Import with no table selected
**Priority:** P0
**Component:** importTable.vue
**Preconditions:** Dialog open, no tables selected
**Steps:**
1. Click "确定" button
**Expected:** Error message "请选择要导入的表" displayed. Dialog remains open.

### TC-028: Cancel import dialog
**Priority:** P1
**Component:** importTable.vue
**Preconditions:** Dialog open
**Steps:**
1. Click "取消" button or close icon
**Expected:** Dialog closes. No API calls made. Parent list unchanged.

### TC-029: Pagination in import dialog
**Priority:** P1
**Component:** importTable.vue
**Preconditions:** Database has >10 tables
**Steps:**
1. Navigate to page 2
**Expected:** Second page of DB tables loaded. Pagination controls functional.

---

## 3. Edit Page (editTable.vue)

### TC-030: Navigate to edit page
**Priority:** P0
**Component:** editTable.vue, index.vue
**Preconditions:** Tables exist in list
**Steps:**
1. Click "Edit" action on a row (or select row + click "修改" toolbar)
**Expected:** Navigates to `/tool/gen-edit/index/{tableId}?pageNum={n}`. Page shows three tabs: 基本信息, 字段信息, 生成信息.

### TC-031: Load table detail data
**Priority:** P0
**Component:** editTable.vue
**Preconditions:** Navigated to edit page
**Steps:**
1. Wait for page load
**Expected:** API `GET /tool/gen/{tableId}` called. Basic info form populated. Column info table populated with all columns. Generation info form populated. Dict options loaded for dropdown.

### TC-032: Tab switching
**Priority:** P0
**Component:** editTable.vue
**Preconditions:** Page loaded
**Steps:**
1. Click "基本信息" tab
2. Click "字段信息" tab
3. Click "生成信息" tab
**Expected:** Each tab displays its respective content. Active tab state persists.

### TC-033: Default active tab is 字段信息
**Priority:** P1
**Component:** editTable.vue
**Preconditions:** Page loaded
**Steps:**
1. Navigate to edit page
**Expected:** "字段信息" tab is active by default (activeName = 'columnInfo').

---

## 4. Basic Info Form (basicInfoForm.vue)

### TC-040: Fields populated from API data
**Priority:** P0
**Component:** basicInfoForm.vue
**Preconditions:** Edit page loaded
**Steps:**
1. Observe "基本信息" tab fields
**Expected:** Table name, table comment, entity class name, author, remark populated from API response via `info` prop.

### TC-041: Validate required fields
**Priority:** P0
**Component:** basicInfoForm.vue
**Preconditions:** Edit page loaded
**Steps:**
1. Clear "表描述" field
2. Click "提交"
**Expected:** Validation error "请输入表描述" shown. Form not submitted. `validate()` returns false.

### TC-042: Validate all required fields
**Priority:** P0
**Component:** basicInfoForm.vue
**Preconditions:** Edit page loaded
**Steps:**
1. Clear all fields (tableName, tableComment, className, functionAuthor)
2. Click "提交"
**Expected:** Validation errors for all four required fields. Submission blocked.

---

## 5. Generation Info Form (genInfoForm.vue)

### TC-050: Template category selection
**Priority:** P0
**Component:** genInfoForm.vue
**Preconditions:** Edit page loaded
**Steps:**
1. Change template category from "crud" to "tree"
**Expected:** Tree-specific fields (tree code, tree parent, tree name, root value, ancestor, tree sort) become visible below "其他信息" section.

### TC-051: Tree category shows/hides fields
**Priority:** P0
**Component:** genInfoForm.vue
**Preconditions:** Edit page loaded
**Steps:**
1. Select "tree" template category
2. Observe additional fields
3. Switch back to "crud"
**Expected:** Tree fields appear/disappear accordingly. Tree-specific validation rules apply only when tree is selected.

### TC-052: Frontend template selection (Vue/React)
**Priority:** P0
**Component:** genInfoForm.vue
**Preconditions:** Edit page loaded
**Steps:**
1. Select "Vue" radio
2. Select "React" radio
**Expected:** frontendType value changes. Validation passes for both values.

### TC-053: Frontend template validation
**Priority:** P1
**Component:** genInfoForm.vue
**Preconditions:** Edit page loaded
**Steps:**
1. Attempt to set frontendType to invalid value (via devtools or bypass)
**Expected:** Pattern validation `/^[A-Za-z0-9_-]+$/` rejects invalid characters.

### TC-054: Package path required validation
**Priority:** P0
**Component:** genInfoForm.vue
**Preconditions:** Edit page loaded
**Steps:**
1. Clear package path field
2. Click "提交"
**Expected:** Error "请输入生成包路径" displayed.

### TC-055: Module name required validation
**Priority:** P0
**Component:** genInfoForm.vue
**Preconditions:** Edit page loaded
**Steps:**
1. Clear module name field
2. Click "提交"
**Expected:** Error "请输入生成模块名" displayed.

### TC-056: Business name required validation
**Priority:** P0
**Component:** genInfoForm.vue
**Preconditions:** Edit page loaded
**Steps:**
1. Clear business name field
2. Click "提交"
**Expected:** Error "请输入生成业务名" displayed.

### TC-057: Function name required validation
**Priority:** P0
**Component:** genInfoForm.vue
**Preconditions:** Edit page loaded
**Steps:**
1. Clear function name field
2. Click "提交"
**Expected:** Error "请输入生成功能名" displayed.

### TC-058: Parent menu tree select
**Priority:** P1
**Component:** genInfoForm.vue
**Preconditions:** Edit page loaded, menu API available
**Steps:**
1. Click parent menu tree-select
2. Expand tree nodes
3. Select a menu
**Expected:** Menu tree loads from API. Selection reflects in parentMenuId. Clearable option works.

---

## 6. Enhance Options (genInfoForm.vue)

### TC-060: Export toggle
**Priority:** P1
**Component:** genInfoForm.vue
**Preconditions:** Edit page loaded
**Steps:**
1. Toggle "导出能力" switch off, then on
**Expected:** enableExport toggles between true/false. No additional fields appear/disappear.

### TC-061: Status toggle - show field selector
**Priority:** P0
**Component:** genInfoForm.vue
**Preconditions:** Edit page loaded
**Steps:**
1. Toggle "状态切换" switch ON
**Expected:** Status field selector appears with available column options. Each option shows "columnName：columnComment".

### TC-062: Status toggle - hide field selector
**Priority:** P0
**Component:** genInfoForm.vue
**Preconditions:** Status toggle ON, field selected
**Steps:**
1. Toggle "状态切换" switch OFF
**Expected:** Status field selector disappears. statusField cleared to empty string.

### TC-063: Status toggle - validate field required
**Priority:** P0
**Component:** genInfoForm.vue
**Preconditions:** Status toggle ON, no field selected
**Steps:**
1. Leave status field empty
2. Click "提交"
**Expected:** Error "请选择状态字段" displayed.

### TC-064: Unique validation toggle - show multi-select
**Priority:** P0
**Component:** genInfoForm.vue
**Preconditions:** Edit page loaded
**Steps:**
1. Toggle "组合唯一校验" switch ON
**Expected:** Multi-select field selector appears. Can select multiple columns.

### TC-065: Unique validation toggle - hide and clear
**Priority:** P0
**Component:** genInfoForm.vue
**Preconditions:** Unique toggle ON, fields selected
**Steps:**
1. Toggle "组合唯一校验" switch OFF
**Expected:** Field selector disappears. uniqueFields cleared to empty array.

### TC-066: Unique validation - validate fields required
**Priority:** P0
**Component:** genInfoForm.vue
**Preconditions:** Unique toggle ON, no fields selected
**Steps:**
1. Leave unique fields empty
2. Click "提交"
**Expected:** Error "请选择唯一字段" displayed.

### TC-067: Sort toggle - show field selector
**Priority:** P0
**Component:** genInfoForm.vue
**Preconditions:** Edit page loaded with numeric/date type columns
**Steps:**
1. Toggle "排序调整" switch ON
**Expected:** Sort field selector appears. Only columns with Java types Integer, Long, Double, BigDecimal, LocalDateTime are shown.

### TC-068: Sort toggle - hide and clear
**Priority:** P0
**Component:** genInfoForm.vue
**Preconditions:** Sort toggle ON, field selected
**Steps:**
1. Toggle "排序调整" switch OFF
**Expected:** Field selector disappears. sortField cleared.

### TC-069: Sort field - validate required
**Priority:** P0
**Component:** genInfoForm.vue
**Preconditions:** Sort toggle ON, no field selected
**Steps:**
1. Leave sort field empty
2. Click "提交"
**Expected:** Error "请选择排序字段" displayed.

### TC-070: Sort field - only sortable types shown
**Priority:** P1
**Component:** genInfoForm.vue
**Preconditions:** Edit page loaded with mixed column types
**Steps:**
1. Enable sort toggle
2. Observe sort field dropdown options
**Expected:** Only columns with javaType in [Integer, Long, Double, BigDecimal, LocalDateTime] appear. String, Boolean columns excluded.

---

## 7. Tree Table Options (genInfoForm.vue)

### TC-080: Tree code field selection
**Priority:** P1
**Component:** genInfoForm.vue
**Preconditions:** Template category set to "tree"
**Steps:**
1. Select a column for "树编码字段"
**Expected:** treeCode value set to selected columnName.

### TC-081: Tree parent code field selection
**Priority:** P1
**Component:** genInfoForm.vue
**Preconditions:** Template category set to "tree"
**Steps:**
1. Select a column for "树父编码字段"
**Expected:** treeParentCode value set.

### TC-082: Tree name field selection
**Priority:** P1
**Component:** genInfoForm.vue
**Preconditions:** Template category set to "tree"
**Steps:**
1. Select a column for "树名称字段"
**Expected:** treeName value set.

### TC-083: Root node value
**Priority:** P1
**Component:** genInfoForm.vue
**Preconditions:** Template category set to "tree"
**Steps:**
1. Clear root node value field
2. Click "提交"
**Expected:** Error "请输入根节点值" displayed. Default value is "0".

### TC-084: Ancestor field selection
**Priority:** P2
**Component:** genInfoForm.vue
**Preconditions:** Template category set to "tree"
**Steps:**
1. Select a column for "祖级字段"
2. Clear the selection
**Expected:** treeAncestorsField can be set or cleared (clearable). When set, ancestor chain is auto-maintained in generated code.

### TC-085: Tree sort field selection
**Priority:** P2
**Component:** genInfoForm.vue
**Preconditions:** Template category set to "tree"
**Steps:**
1. Select a sortable column for "树排序字段"
**Expected:** Only sortable types shown. Selection saved as treeOrderField.

---

## 8. Column Info Edit Table (editTable.vue)

### TC-090: Column list loaded
**Priority:** P0
**Component:** editTable.vue (字段信息 tab)
**Preconditions:** Edit page loaded
**Steps:**
1. Switch to "字段信息" tab
**Expected:** All columns from API displayed. seq, column name, comment, physical type, java type, java property, insert/edit/list/query checkboxes, query type, required, display type, dict type.

### TC-091: Edit column comment (inline)
**Priority:** P0
**Component:** editTable.vue
**Preconditions:** Column table loaded
**Steps:**
1. Click into a column comment input
2. Modify the text
3. Move to another field
**Expected:** columnComment updated in the data model. Value persists until save.

### TC-092: Change Java type
**Priority:** P0
**Component:** editTable.vue
**Preconditions:** Column table loaded
**Steps:**
1. Click Java type dropdown for a column
2. Select "BigDecimal"
**Expected:** javaType changes to "BigDecimal".

### TC-093: Edit Java property name
**Priority:** P0
**Component:** editTable.vue
**Preconditions:** Column table loaded
**Steps:**
1. Click into Java property input
2. Change value (e.g., "userId" to "userIdentifier")
**Expected:** javaField updated.

### TC-094: Toggle insert/edit/list/query checkboxes
**Priority:** P0
**Component:** editTable.vue
**Preconditions:** Column table loaded
**Steps:**
1. Uncheck "插入" for a column
2. Check "查询" for a column
**Expected:** Checkbox values toggle. isInsert="0", isQuery="1".

### TC-095: Change query type
**Priority:** P0
**Component:** editTable.vue
**Preconditions:** Query checkbox checked for a column
**Steps:**
1. Click query type dropdown
2. Select "LIKE"
**Expected:** queryType changes to "LIKE". All options: EQ, NE, GT, GE, LT, LE, LIKE, BETWEEN.

### TC-096: Toggle required checkbox
**Priority:** P0
**Component:** editTable.vue
**Preconditions:** Column table loaded
**Steps:**
1. Check "必填" for a column
**Expected:** isRequired becomes "1".

### TC-097: Change display type
**Priority:** P0
**Component:** editTable.vue
**Preconditions:** Column table loaded
**Steps:**
1. Click display type dropdown
2. Select "日期控件" (datetime)
**Expected:** htmlType changes to "datetime".

### TC-098: Dict type auto-clear on non-dict display type
**Priority:** P0
**Component:** editTable.vue
**Preconditions:** A column has htmlType="select" and dictType="sys_user_sex"
**Steps:**
1. Change display type from "下拉框" to "文本框" (input)
**Expected:** dictType auto-cleared to empty string. Dict type dropdown becomes disabled.

### TC-099: Dict type available for dict-compatible types
**Priority:** P0
**Component:** editTable.vue
**Preconditions:** Column table loaded
**Steps:**
1. Set htmlType to "下拉框" (select)
2. Click dict type dropdown
3. Select a dictionary
**Expected:** Dict type dropdown enabled. Options loaded from dict API. Selection saved.

### TC-100: Dict type disabled for non-dict types
**Priority:** P0
**Component:** editTable.vue
**Preconditions:** Column htmlType is "文本框" (input)
**Steps:**
1. Click dict type dropdown
**Expected:** Dropdown is disabled. Cannot select a dict type.

### TC-101: Dict auto-clear on save (normalize pass)
**Priority:** P0
**Component:** editTable.vue
**Preconditions:** All columns have dict-compatible htmlTypes, some with dicts set
**Steps:**
1. Change one column's htmlType from "select" to "input"
2. Click "提交"
**Expected:** `normalizeColumnDictType` clears that column's dictType before save. Other columns' dictTypes preserved.

### TC-102: Show all display type options
**Priority:** P1
**Component:** editTable.vue
**Preconditions:** Column table loaded
**Steps:**
1. Click display type dropdown
**Expected:** All 11 options shown: 文本框(input), 数字输入(inputNumber), 文本域(textarea), 下拉框(select), 单选框(radio), 复选框(checkbox), 开关(switch), 日期控件(datetime), 图片上传(imageUpload), 文件上传(fileUpload), 富文本控件(editor).

---

## 9. Code Preview (index.vue)

### TC-110: Open preview dialog
**Priority:** P0
**Component:** index.vue
**Preconditions:** Table exists in list
**Steps:**
1. Click "Preview" action button on a row
**Expected:** `GET /tool/gen/preview/{tableId}` called. Dialog opens with title "代码预览". Width 80%, top 5vh.

### TC-111: Preview tabs display
**Priority:** P0
**Component:** index.vue
**Preconditions:** Preview dialog open with data
**Steps:**
1. Observe tab labels
**Expected:** Tab labels extracted as filename segments between last "/" and ".ftl" in the key. Multiple tabs shown for different generated files.

### TC-112: Default active tab
**Priority:** P1
**Component:** index.vue
**Preconditions:** Preview dialog open
**Steps:**
1. Observe active tab
**Expected:** Tab for "domain.java" is active by default.

### TC-113: Switch preview tabs
**Priority:** P0
**Component:** index.vue
**Preconditions:** Preview dialog open with multiple files
**Steps:**
1. Click different tab labels
**Expected:** Code content changes to show the corresponding file. Each tab has its own copy button.

### TC-114: Code syntax highlighting
**Priority:** P0
**Component:** index.vue
**Preconditions:** Preview dialog open
**Steps:**
1. Observe code display
**Expected:** Code rendered with syntax highlighting via highlightjs component. Dark background (#282c34).

### TC-115: Copy code to clipboard
**Priority:** P0
**Component:** index.vue
**Preconditions:** Preview dialog open
**Steps:**
1. Click "复制" link on a tab
**Expected:** Code content copied to clipboard. Success message "复制成功" displayed. `v-copyText` directive handles copy + callback.

### TC-116: Close preview dialog
**Priority:** P1
**Component:** index.vue
**Preconditions:** Preview dialog open
**Steps:**
1. Click close button or click outside dialog
**Expected:** Dialog closes.

---

## 10. Code Download (index.vue)

### TC-120: Single row download
**Priority:** P0
**Component:** index.vue
**Preconditions:** Table exists in list
**Steps:**
1. Click "Generate Code" action button on a row
**Expected:** ZIP download triggered for `GET /tool/gen/batchGenCode?tableIdStr={tableId}`. File named "ruoyi.zip".

### TC-121: Batch download (toolbar)
**Priority:** P0
**Component:** index.vue
**Preconditions:** Multiple tables exist
**Steps:**
1. Select two or more rows via checkboxes
2. Click "生成" toolbar button
**Expected:** ZIP download triggered with comma-separated tableIds. All selected tables included.

### TC-122: Download with no selection (toolbar)
**Priority:** P0
**Component:** index.vue
**Preconditions:** No rows selected
**Steps:**
1. Click "生成" toolbar button without selecting rows
**Expected:** Error message "请选择要生成的数据" displayed. No download triggered.

---

## 11. Sync Database (index.vue)

### TC-130: Sync confirmation dialog
**Priority:** P0
**Component:** index.vue
**Preconditions:** Table exists in list
**Steps:**
1. Click "Sync" action button on a row
**Expected:** Confirmation dialog: `确认要强制同步"[tableName]"表结构吗？`. Two buttons: confirm and cancel.

### TC-131: Confirm sync
**Priority:** P0
**Component:** index.vue
**Preconditions:** Sync confirmation shown
**Steps:**
1. Click confirm in the dialog
**Expected:** `GET /tool/gen/synchDb/{tableId}` called. Success message "同步成功" displayed.

### TC-132: Cancel sync
**Priority:** P1
**Component:** index.vue
**Preconditions:** Sync confirmation shown
**Steps:**
1. Click cancel or close dialog
**Expected:** No API call made. No state change.

---

## 12. Delete Configuration (index.vue)

### TC-140: Single row delete confirmation
**Priority:** P0
**Component:** index.vue
**Preconditions:** Table exists in list
**Steps:**
1. Click "Delete" action button on a row
**Expected:** Confirmation dialog: `是否确认删除表编号为"[tableId]"的数据项？`.

### TC-141: Single row delete success
**Priority:** P0
**Component:** index.vue
**Preconditions:** Delete confirmation shown
**Steps:**
1. Click confirm
**Expected:** `DELETE /tool/gen/{tableId}` called. List refreshes. Success message "删除成功" displayed. Record removed.

### TC-142: Batch delete
**Priority:** P0
**Component:** index.vue
**Preconditions:** Multiple rows selected
**Steps:**
1. Select two rows via checkboxes
2. Click "删除" toolbar button
**Expected:** Confirmation dialog with comma-separated IDs. On confirm, `DELETE /tool/gen/{id1,id2}` called. Both records removed.

### TC-143: Delete cancel
**Priority:** P1
**Component:** index.vue
**Preconditions:** Delete confirmation shown
**Steps:**
1. Click cancel
**Expected:** No API call. Record remains in list.

### TC-144: Delete with no selection (toolbar)
**Priority:** P1
**Component:** index.vue
**Preconditions:** No rows selected
**Steps:**
1. Click "删除" toolbar button
**Expected:** Button is disabled (`:disabled="multiple"`). Cannot click.

---

## 13. Permission Control

### TC-150: Has all permissions - all buttons visible
**Priority:** P0
**Component:** index.vue
**Preconditions:** User has all tool:gen:* permissions
**Steps:**
1. Navigate to list page
**Expected:** All toolbar buttons visible: Generate, Import, Modify, Delete. All row actions visible: Preview, Edit, Delete, Sync, Generate Code.

### TC-151: Missing import permission
**Priority:** P1
**Component:** index.vue
**Preconditions:** User lacks `tool:gen:import`
**Steps:**
1. Navigate to list page
**Expected:** "导入" button hidden. All other buttons visible per permissions.

### TC-152: Missing generate permission
**Priority:** P1
**Component:** index.vue
**Preconditions:** User lacks `tool:gen:code`
**Steps:**
1. Navigate to list page
**Expected:** "生成" toolbar button hidden. Row "生成代码" action hidden.

### TC-153: Missing preview permission
**Priority:** P1
**Component:** index.vue
**Preconditions:** User lacks `tool:gen:preview`
**Steps:**
1. Navigate to list page
**Expected:** Row "预览" action hidden. Other row actions unaffected.

### TC-154: Missing edit permission
**Priority:** P1
**Component:** index.vue
**Preconditions:** User lacks `tool:gen:edit`
**Steps:**
1. Navigate to list page
**Expected:** "修改" toolbar button hidden. Row "编辑" and "同步" actions hidden.

### TC-155: Missing delete permission
**Priority:** P1
**Component:** index.vue
**Preconditions:** User lacks `tool:gen:remove`
**Steps:**
1. Navigate to list page
**Expected:** "删除" toolbar button hidden. Row "删除" action hidden.

---

## 14. Edge Cases and Error Handling

### TC-160: Empty list state
**Priority:** P1
**Component:** index.vue
**Preconditions:** No tables imported
**Steps:**
1. Navigate to list page
**Expected:** Empty table with no records. Pagination hidden (v-show="total > 0"). Message "共 0 条记录".

### TC-161: API error during list load
**Priority:** P1
**Component:** index.vue
**Preconditions:** Backend returns error
**Steps:**
1. Navigate to list page
**Expected:** Loading spinner shown briefly. Error handled by Axios interceptor. Table remains empty.

### TC-162: API error during import
**Priority:** P1
**Component:** importTable.vue
**Preconditions:** Backend import endpoint errors
**Steps:**
1. Select tables and confirm import
**Expected:** Error message from backend displayed. Dialog remains open for retry.

### TC-163: API error during save
**Priority:** P1
**Component:** editTable.vue
**Preconditions:** Validation passes, backend save errors
**Steps:**
1. Modify config and submit
**Expected:** Error message displayed. Page stays on edit view (does not navigate away).

### TC-164: Navigate back from edit with page state
**Priority:** P1
**Component:** index.vue, editTable.vue
**Preconditions:** On page 3 of list, navigate to edit, save
**Steps:**
1. From page 3, edit a table
2. Submit changes
3. Observe navigation back
**Expected:** Returns to page 3 of list. Search filters preserved. `t` timestamp and `pageNum` in URL query.

### TC-165: Large table with many columns
**Priority:** P2
**Component:** editTable.vue
**Preconditions:** Imported table with 50+ columns
**Steps:**
1. Navigate to edit page
2. Observe column table
**Expected:** Table uses max-height with scroll. All columns visible via horizontal scroll. Column table still functional.

### TC-166: No data sources configured
**Priority:** P2
**Component:** index.vue, importTable.vue
**Preconditions:** Backend returns empty data source list
**Steps:**
1. Navigate to list page
2. Click "导入" button
**Expected:** Data source dropdowns show empty state or single "master" option. Graceful handling.

### TC-167: Concurrent dialog states
**Priority:** P2
**Component:** index.vue
**Preconditions:** Preview dialog open
**Steps:**
1. With preview dialog open, click "导入" button
**Expected:** Import dialog opens on top. Both dialogs use append-to-body so z-index stacking works correctly.

---

## 15. Summary

| Category | Count |
|---|---|
| P0 (Critical) | 41 |
| P1 (High) | 20 |
| P2 (Medium) | 6 |
| **Total** | **67** |

---

**Document Version:** 1.0
**Created:** 2026-08-10
**Status:** Completed
