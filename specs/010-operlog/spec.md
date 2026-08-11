# 010-operlog -- Feature Specification

**Module:** 010 | **Name:** Operation Log (操作日志) | **Category:** Monitor  
**Version:** 6.0.0 | **Type:** Query-only read module  
**Source:** `src/views/monitor/operlog/`, `src/api/monitor/operlog/`

---

## 1. Overview

The Operation Log module provides system administrators with a read-only audit trail of every user action recorded by the backend. Administrators can search, filter, view detailed request/response payloads, export to Excel, and purge old logs. No create or edit operations exist: logs are written exclusively by backend AOP interceptors.

### 1.1 Core Capabilities

| Capability | Description |
|---|---|
| Paginated list | Browse all operation logs with server-side pagination (default 10/page) |
| Rich search | Filter by IP address, module title, operator name, client key, device type, browser, OS, business type, status, and date range |
| Column sorting | Sort by operator name, operation time, and cost time (server-side) |
| Detail dialog | View full log details including formatted JSON for request params and response body |
| Bulk delete | Select multiple logs and delete them after confirmation |
| Clean all | Purge the entire log table after secondary confirmation |
| Export | Download current query results as an `.xlsx` file |

### 1.2 What This Module Does NOT Do

- Does NOT create or edit log entries (backend-only write)
- Does NOT support inline editing in the table
- Does NOT provide real-time streaming of logs
- Does NOT offer analytics dashboards or aggregation charts

---

## 2. User Scenarios

### Scenario 1 -- Load and Browse Logs (P1)

**Actor:** System administrator  
**Goal:** See all recorded operation logs on one page.

**Why P1:** The list is the entry point. Without it, every other feature is unreachable.

**Acceptance:**
1. **Given** the user navigates to Monitor > Operation Log, **when** the page mounts, **then** the table loads with the most recent 10 logs sorted by operation time descending.
2. **Given** more than 10 logs exist, **when** the user clicks page 2 on the paginator, **then** the next 10 logs appear.
3. **Given** the data is loading, **when** the backend responds, **then** the table shows a loading spinner and the toolbar shows the total record count.

---

### Scenario 2 -- Multi-Filter Search (P1)

**Actor:** System administrator  
**Goal:** Narrow down logs using one or more filter criteria simultaneously.

**Why P1:** Without search, the audit trail is a needle-in-a-haystack problem.

**Acceptance:**
1. **Given** the search panel is open, **when** the user types "用户管理" in the module title field and clicks Search, **then** only logs whose `title` contains "用户管理" appear.
2. **Given** the user selects business type "新增" from the dropdown, **when** they click Search, **then** only logs with `businessType = 1` appear.
3. **Given** the user selects status "失败" from the dropdown, **when** they click Search, **then** only failed logs (`status = 1`) appear.
4. **Given** the user picks a date range 2025-01-01 through 2025-01-31, **when** they click Search, **then** only logs whose `operTime` falls within that range appear.
5. **Given** the user fills IP, title, operator, client key, device type, browser, OS, type, status, AND date range simultaneously, **when** they click Search, **then** only logs matching ALL criteria appear (AND logic).
6. **Given** the user presses Enter in any text input, **when** the input is focused, **then** the search triggers (same as clicking Search).

---

### Scenario 3 -- Reset Search Filters (P2)

**Actor:** System administrator  
**Goal:** Clear all search filters and return to the unfiltered list.

**Acceptance:**
1. **Given** the user has applied several filters, **when** they click Reset, **then** all form fields clear, the date range resets, the sort order reverts to default (`operTime` descending), and the full list reloads on page 1.

---

### Scenario 4 -- View Operation Detail (P2)

**Actor:** System administrator  
**Goal:** Inspect a specific log entry's full request and response data.

**Acceptance:**
1. **Given** the log list is displayed, **when** the user clicks the eye icon (View) on any row, **then** a dialog opens titled "操作日志详细" showing the log's full detail.
2. **Given** the detail dialog is open, **when** the log has a JSON `operParam`, **then** the request parameters display as formatted, syntax-highlighted JSON in a scrollable area (max 300px height).
3. **Given** the detail dialog is open, **when** the log has a JSON `jsonResult`, **then** the response body displays as formatted JSON in a scrollable area.
4. **Given** the `operParam` or `jsonResult` string is not valid JSON, **when** the dialog renders, **then** the raw string displays without crashing.
5. **Given** `status = 1` (failure), **when** the dialog is open, **then** the error message (`errorMsg`) is visible in red text.
6. **Given** `status = 0` (success), **when** the dialog is open, **then** the error message field is not shown.
7. **Given** the dialog is open, **when** the user clicks the close button, clicks the modal backdrop, or presses Escape, **then** the dialog closes and the held data is released.

---

### Scenario 5 -- Delete Selected Logs (P3)

**Actor:** System administrator  
**Goal:** Remove specific log entries no longer needed.

**Acceptance:**
1. **Given** no rows are checked, **when** the user looks at the Delete button, **then** it is disabled.
2. **Given** the user checks one or more checkboxes, **when** they click Delete, **then** a confirmation dialog appears asking "是否确认删除日志编号为'1,2,3'的数据项?".
3. **Given** the confirmation dialog is shown, **when** the user clicks Cancel, **then** nothing is deleted.
4. **Given** the confirmation dialog is shown, **when** the user clicks Confirm, **then** the checked logs are deleted, the list reloads, and a success toast appears.
5. **Given** the Delete button is only rendered, **when** the user lacks permission `monitor:operlog:remove`, **then** it is hidden entirely.

---

### Scenario 6 -- Clean All Logs (P3)

**Actor:** System administrator  
**Goal:** Purge all operation logs at once.

**Acceptance:**
1. **Given** the user clicks the Clean button, **when** asked "是否确认清空所有操作日志数据项?", **then** clicking Cancel aborts with no change.
2. **Given** the user confirms the clean dialog, **when** the API returns success, **then** the list reloads to show zero records and a success toast appears.
3. **Given** the Clean button is rendered, **when** the user lacks `monitor:operlog:remove` permission, **then** it is hidden.

---

### Scenario 7 -- Export Logs (P3)

**Actor:** System administrator  
**Goal:** Download operation logs as an Excel spreadsheet for offline audit or archival.

**Acceptance:**
1. **Given** the user has applied optional search filters, **when** they click the Export button, **then** the browser downloads an `.xlsx` file named `operlog_{timestamp}.xlsx` containing only the logs matching the current filters (not just the visible page).
2. **Given** the Export button is rendered, **when** the user lacks `monitor:operlog:export` permission, **then** it is hidden.

---

### Scenario 8 -- Toggle Search Panel (P3)

**Actor:** System administrator  
**Goal:** Show or hide the search filters to maximize table space.

**Acceptance:**
1. **Given** the search panel is open, **when** the user clicks the panel header or the toolbar toggle, **then** the search panel collapses.
2. **Given** the search panel is collapsed, **when** the user clicks the toggle again, **then** the panel expands, preserving previously entered filter values.

---

## 3. Business Type Enumeration

Operation logs are categorized by `businessType` (整数), drawn from dictionary `sys_oper_type`:

| Value | Label (zh) | Label (en) | Description |
|-------|-----------|------------|-------------|
| 0 | 其他 | Other | Miscellaneous operations |
| 1 | 新增 | Insert | Create operations |
| 2 | 修改 | Update | Modify operations |
| 3 | 删除 | Delete | Delete operations |
| 4 | 授权 | Grant | Authorization grants |
| 5 | 导出 | Export | Data export actions |
| 6 | 导入 | Import | Data import actions |
| 7 | 强退 | Force Logout | Forced user logout |
| 8 | 生成代码 | Code Gen | Code generation actions |
| 9 | 清空数据 | Clean | Data purge actions |

Status uses dictionary `sys_common_status`: 0 = 正常 (Normal), 1 = 失败 (Failure).

Device type uses dictionary `sys_device_type` (values backend-defined).

---

## 4. Functional Requirements

### FR: List & Table

- **FR-001:** The page MUST load the log list automatically on mount.
- **FR-002:** The table MUST support server-side pagination with configurable page size (default 10).
- **FR-003:** The table MUST display these columns: checkbox, log ID (`operId`), module title (`title`), business type (`businessType`) as a dict-tag, operator name (`operName`), department (`deptName`), client key (`clientKey`), device type (`deviceType`) as a dict-tag, browser (`browser`), OS (`os`), IP address (`operIp`), status (`status`) as a dict-tag, operation time (`operTime` formatted), cost time (`costTime` with "毫秒" suffix), and an actions column.
- **FR-004:** The table MUST default-sort by `operTime` descending.
- **FR-005:** Columns `operName`, `operTime`, and `costTime` MUST support server-side sort toggling (ascending/descending).
- **FR-006:** Text column content that overflows MUST show an ellipsis tooltip (`show-overflow-tooltip`).
- **FR-007:** The table MUST show a loading spinner while data is fetching.

### FR: Search Filters

- **FR-008:** The search form MUST contain the following filter inputs: 操作地址 (`operIp`), 系统模块 (`title`), 操作人员 (`operName`), 客户端 (`clientKey`), 设备类型 (`deviceType`, select from dict), 浏览器 (`browser`), 操作系统 (`os`), 类型 (`businessType`, select from dict), 状态 (`status`, select from dict), 操作时间 (date range picker).
- **FR-009:** All text inputs MUST support clearing and Enter-key search.
- **FR-010:** The date range picker MUST emit `YYYY-MM-DD HH:mm:ss` formatted values with start-of-day and end-of-day defaults.
- **FR-011:** Clicking Search MUST reset the page number to 1 before querying.
- **FR-012:** Clicking Reset MUST clear all form fields, reset the date range, reset sort order to default, and reload the list.

### FR: Detail Dialog

- **FR-013:** The detail dialog MUST display, in a bordered description list: operation status (as colored tag), login info (operator / dept / client / device type / browser / OS / IP / location), request info (method + URL), operation module (title + business type label), method signature, request parameters (formatted JSON), response body (formatted JSON), cost time (ms), operation time (formatted), and error message (only when status is failure).
- **FR-014:** Request parameters and response body MUST be rendered as syntax-highlighted JSON. Invalid JSON MUST fall back to raw string display without crashing.
- **FR-015:** The JSON display containers MUST have a max height of 300px with vertical scroll.
- **FR-016:** The dialog width MUST be 700px, closable by backdrop click.

### FR: Delete & Clean

- **FR-017:** The Delete button MUST be disabled when no rows are selected.
- **FR-018:** Both Delete and Clean MUST show a confirmation dialog before executing.
- **FR-019:** After successful delete or clean, the list MUST reload and a success message MUST display.

### FR: Export

- **FR-020:** The Export button MUST trigger a file download with the current query parameters, producing a timestamped `.xlsx` file.

### FR: Access Control

- **FR-021:** The View (detail) button MUST be hidden when the user lacks `monitor:operlog:query`.
- **FR-022:** The Delete and Clean buttons MUST be hidden when the user lacks `monitor:operlog:remove`.
- **FR-023:** The Export button MUST be hidden when the user lacks `monitor:operlog:export`.

---

## 5. Key Entity

**OperLog (操作日志):** An immutable audit record created by backend AOP. Key fields:

| Field | Type | Description |
|-------|------|-------------|
| operId | number/string | Primary key (auto-increment) |
| title | string | Module / feature title |
| businessType | number | Business type code (0-9) |
| operName | string | Operator display name |
| deptName | string | Department name |
| clientKey | string | Client identifier |
| deviceType | string | Device type code |
| browser | string | Browser name/version |
| os | string | Operating system |
| operIp | string | Client IP address |
| operLocation | string | Geo-location from IP |
| requestMethod | string | HTTP method (GET/POST/PUT/DELETE) |
| operUrl | string | Request URL path |
| method | string | Full Java method signature |
| operParam | string | Request parameters (JSON string) |
| jsonResult | string | Response body (JSON string) |
| status | number | 0 = Normal, 1 = Failure |
| errorMsg | string | Error stack/message (only when failed) |
| operTime | string | Operation timestamp |
| costTime | number | Execution duration in milliseconds |
| tenantId | string | Multi-tenant identifier |

---

## 6. Success Criteria

| ID | Criterion | Target |
|----|-----------|--------|
| SC-001 | Log list initial load | < 3 seconds for up to 1,000 records |
| SC-002 | Combined multi-filter query | < 5 seconds |
| SC-003 | Detail dialog render (incl. JSON parse) | < 1 second |
| SC-004 | Bulk delete of 100 logs | < 5 seconds |
| SC-005 | Export 1,000 log records | < 10 seconds |
| SC-006 | Clean all logs | < 3 seconds for up to 10,000 records |

---

## 7. Edge Cases & Constraints

- **Large JSON payloads:** `operParam` or `jsonResult` may exceed typical browser JSON parsing limits. The detail dialog handles parse failures gracefully by displaying the raw string.
- **Empty result set:** When no logs match filters, the table shows an empty state (no rows, total = 0). The paginator hides.
- **Concurrent delete:** If two admins delete the same log simultaneously, the second request receives a 404-like response. The frontend reloads the list regardless.
- **Search panel collapse state:** The collapse toggle preserves filter values during collapse/expand cycles but does not persist across page reloads.
- **Permission granularity:** `monitor:operlog:query` controls the detail view action only; `monitor:operlog:list` is implied by page access (routing guard). `monitor:operlog:remove` covers both delete and clean.
