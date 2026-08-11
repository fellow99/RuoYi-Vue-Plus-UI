# 010-operlog -- Test Cases

**Module:** 010 | **Name:** Operation Log (操作日志) | **Spec:** [spec.md](./spec.md)  
**Version:** 6.0.0 | **Type:** Manual test cases (可手工执行，也可作为 E2E 自动化脚本参考)

---

## TC-001: Page loads with default list

**Priority:** P0 | **Category:** Smoke

| Step | Action | Expected Result |
|------|--------|-----------------|
| 1 | Navigate to `/monitor/operlog` | Page renders without errors |
| 2 | Wait for data load | Table shows up to 10 rows; loading spinner disappears |
| 3 | Observe toolbar | Shows total record count; "共 N 条记录" visible |
| 4 | Observe sort icon | `operTime` column has descending sort indicator (default) |

---

## TC-002: Pagination navigates pages

**Priority:** P0 | **Category:** Functional

**Precondition:** At least 11 log records exist.

| Step | Action | Expected Result |
|------|--------|-----------------|
| 1 | Load the page | Page 1, 10 records shown |
| 2 | Click page 2 on paginator | Table shows records 11-20; page 2 highlighted |
| 3 | Click page 1 | Returns to first 10 records |

---

## TC-003: Search by module title (title filter)

**Priority:** P1 | **Category:** Functional

| Step | Action | Expected Result |
|------|--------|-----------------|
| 1 | Enter "用户" in 系统模块 input | |
| 2 | Click 搜索 | Table shows only logs where `title` contains "用户" |
| 3 | Observe URL / network | API request includes `title=用户` |

---

## TC-004: Search by operator name (operName filter)

**Priority:** P1 | **Category:** Functional

| Step | Action | Expected Result |
|------|--------|-----------------|
| 1 | Enter "admin" in 操作人员 input | |
| 2 | Click 搜索 | Table shows only logs where `operName` contains "admin" |

---

## TC-005: Search by IP address (operIp filter)

**Priority:** P1 | **Category:** Functional

| Step | Action | Expected Result |
|------|--------|-----------------|
| 1 | Enter "192.168" in 操作地址 input | |
| 2 | Click 搜索 | Table shows only logs where `operIp` contains "192.168" |

---

## TC-006: Filter by business type dropdown

**Priority:** P1 | **Category:** Functional

| Step | Action | Expected Result |
|------|--------|-----------------|
| 1 | Open 类型 dropdown | All 10 business types (其他, 新增, 修改, ...) appear |
| 2 | Select "新增" | |
| 3 | Click 搜索 | Table shows only logs with `businessType = 1`; type column displays "新增" tag |

---

## TC-007: Filter by status dropdown

**Priority:** P1 | **Category:** Functional

| Step | Action | Expected Result |
|------|--------|-----------------|
| 1 | Open 状态 dropdown | Options: 正常, 失败 |
| 2 | Select "失败" | |
| 3 | Click 搜索 | Table shows only failed logs; status column displays red "失败" tag |
| 4 | Open a failed log detail | Error message field is visible in detail dialog |

---

## TC-008: Filter by date range

**Priority:** P1 | **Category:** Functional

| Step | Action | Expected Result |
|------|--------|-----------------|
| 1 | Open date range picker | Calendar picker opens |
| 2 | Select start: 2025-01-01, end: 2025-01-31 | Both dates selected |
| 3 | Click 搜索 | Table shows only logs with `operTime` between 2025-01-01 00:00:00 and 2025-01-31 23:59:59 |

---

## TC-009: Combined multi-filter search (AND logic)

**Priority:** P1 | **Category:** Functional

| Step | Action | Expected Result |
|------|--------|-----------------|
| 1 | Set title = "用户管理", businessType = "新增", status = "正常" | |
| 2 | Click 搜索 | Table shows only logs matching ALL three conditions simultaneously |

---

## TC-010: Enter key triggers search

**Priority:** P2 | **Category:** Functional

| Step | Action | Expected Result |
|------|--------|-----------------|
| 1 | Enter "admin" in 操作人员 input | |
| 2 | Press Enter | Search triggers (same as clicking 搜索); page resets to 1 |

Repeat for: title input, operIp input, clientKey input, browser input, os input.

---

## TC-011: Reset button clears all filters

**Priority:** P2 | **Category:** Functional

| Step | Action | Expected Result |
|------|--------|-----------------|
| 1 | Apply multiple filters (title, type, status, date range) | Table shows filtered results |
| 2 | Click 重置 | All form fields clear; date range clears; sort resets to `operTime` descending; full list reloads on page 1 |

---

## TC-012: Client key, device type, browser, OS filters

**Priority:** P2 | **Category:** Functional (v6 new fields)

| Step | Action | Expected Result |
|------|--------|-----------------|
| 1 | Enter "pc" in 客户端 input, click 搜索 | Filters by `clientKey` containing "pc" |
| 2 | Reset; select a device type from dropdown, click 搜索 | Filters by `deviceType` |
| 3 | Reset; enter "Chrome" in 浏览器 input, click 搜索 | Filters by `browser` containing "Chrome" |
| 4 | Reset; enter "Windows" in 操作系统 input, click 搜索 | Filters by `os` containing "Windows" |

---

## TC-013: Column sort -- operTime descending (default)

**Priority:** P2 | **Category:** Functional

| Step | Action | Expected Result |
|------|--------|-----------------|
| 1 | Load page | `operTime` column header shows descending arrow; most recent log is first row |

---

## TC-014: Column sort -- operTime ascending

**Priority:** P2 | **Category:** Functional

| Step | Action | Expected Result |
|------|--------|-----------------|
| 1 | Click `operTime` column header | Sort toggles to ascending; oldest log is first row |
| 2 | Click again | Sort toggles back to descending |
| 3 | Verify API params | `orderByColumn=operTime` and `isAsc` flips between `ascending`/`descending` |

---

## TC-015: Column sort -- operName

**Priority:** P2 | **Category:** Functional

| Step | Action | Expected Result |
|------|--------|-----------------|
| 1 | Click 操作人员 column header | Sort cycles: descending → ascending → descending |
| 2 | Observe table | Rows reorder alphabetically by operator name |

---

## TC-016: Column sort -- costTime

**Priority:** P2 | **Category:** Functional

| Step | Action | Expected Result |
|------|--------|-----------------|
| 1 | Click 消耗时间 column header | Sort cycles; table reorders by cost time |
| 2 | Verify value displayed | Each row shows "X毫秒" |

---

## TC-017: View operation detail dialog -- success log

**Priority:** P2 | **Category:** Functional

| Step | Action | Expected Result |
|------|--------|-----------------|
| 1 | Click the eye (View) icon on any log with status "正常" | Dialog opens, title "操作日志详细", width 700px |
| 2 | Observe 操作状态 | Green "正常" tag displayed |
| 3 | Observe 登录信息 | Shows: `operName / deptName / clientKey / deviceType / browser / OS / operIp / operLocation` |
| 4 | Observe 请求信息 | Shows: `POST /system/user` (or similar) |
| 5 | Observe 操作模块 | Shows: `title / businessType label` |
| 6 | Observe 请求参数 | Formatted JSON tree displayed; scrollable at max 300px height |
| 7 | Observe 返回参数 | Formatted JSON tree displayed; scrollable at max 300px height |
| 8 | Observe 消耗时间 | Shows: `X ms` |
| 9 | Observe 操作时间 | Shows formatted datetime |
| 10 | Observe 异常信息 | NOT visible when status = 0 |

---

## TC-018: View operation detail dialog -- failure log

**Priority:** P2 | **Category:** Functional

| Step | Action | Expected Result |
|------|--------|-----------------|
| 1 | Click View on a log with status "失败" | Dialog opens |
| 2 | Observe 操作状态 | Red "失败" tag displayed |
| 3 | Observe 异常信息 field | Visible; error message in red text |

---

## TC-019: Detail dialog -- malformed JSON fallback

**Priority:** P3 | **Category:** Edge Case

| Step | Action | Expected Result |
|------|--------|-----------------|
| 1 | Create a scenario (via backend) where `operParam` is "not valid json { broken" | |
| 2 | Open this log's detail dialog | `operParam` displays as raw string without crash; page remains interactive |

---

## TC-020: Detail dialog -- close behavior

**Priority:** P3 | **Category:** Functional

| Step | Action | Expected Result |
|------|--------|-----------------|
| 1 | Open detail dialog | Dialog is visible |
| 2 | Click the X close button | Dialog closes |
| 3 | Reopen; click the modal backdrop | Dialog closes |
| 4 | Reopen; press Escape key | Dialog closes |
| 5 | Verify after close | Page behind dialog is fully interactive; no stale data leaked |

---

## TC-021: Delete -- button disabled when no selection

**Priority:** P2 | **Category:** Functional

| Step | Action | Expected Result |
|------|--------|-----------------|
| 1 | Load page with data | Delete button is present but disabled (grayed out) |
| 2 | Attempt to click | No action; button unresponsive |

---

## TC-022: Delete -- single log with confirmation

**Priority:** P2 | **Category:** Functional

| Step | Action | Expected Result |
|------|--------|-----------------|
| 1 | Check one row's checkbox | Delete button becomes enabled |
| 2 | Click 删除 | Confirmation dialog appears with log ID in message |
| 3 | Click Cancel on confirmation | Dialog closes; log remains in table |
| 4 | Click 删除 again; click Confirm | Log is deleted; list reloads; success toast "删除成功" appears |

---

## TC-023: Delete -- multiple logs (batch)

**Priority:** P2 | **Category:** Functional

| Step | Action | Expected Result |
|------|--------|-----------------|
| 1 | Check 3 rows | Delete button enabled |
| 2 | Click 删除 | Confirmation message includes all 3 IDs separated by commas |
| 3 | Confirm | All 3 logs removed; list reloads; success toast |

---

## TC-024: Clean -- all logs with double confirmation

**Priority:** P2 | **Category:** Functional

| Step | Action | Expected Result |
|------|--------|-----------------|
| 1 | Load page with several logs | |
| 2 | Click 清空 | Confirmation dialog: "是否确认清空所有操作日志数据项?" |
| 3 | Click Cancel | No change; logs remain |
| 4 | Click 清空 again; click Confirm | All logs deleted; list reloads with 0 records; success toast "清空成功" |

---

## TC-025: Export -- downloads .xlsx file

**Priority:** P2 | **Category:** Functional

| Step | Action | Expected Result |
|------|--------|-----------------|
| 1 | Apply optional filters (e.g., date range, status) | |
| 2 | Click 导出 | Browser downloads a file named `operlog_{timestamp}.xlsx` |
| 3 | Open downloaded file | Contains log records matching the applied filters (not just current page) |
| 4 | Verify file format | Valid .xlsx, columns match table columns |

---

## TC-026: Export -- no filters (all data)

**Priority:** P3 | **Category:** Functional

| Step | Action | Expected Result |
|------|--------|-----------------|
| 1 | Reset all filters | Full list shown |
| 2 | Click 导出 | Downloads .xlsx containing ALL logs in the system |

---

## TC-027: Permission -- view button hidden without query perm

**Priority:** P2 | **Category:** Security

| Step | Action | Expected Result |
|------|--------|-----------------|
| 1 | Login as user WITHOUT `monitor:operlog:query` permission | |
| 2 | Navigate to operlog page | Table loads; action column has NO eye icon |
| 3 | Check DOM | The View button element is not present in the DOM |

---

## TC-028: Permission -- delete and clean hidden without remove perm

**Priority:** P2 | **Category:** Security

| Step | Action | Expected Result |
|------|--------|-----------------|
| 1 | Login as user WITHOUT `monitor:operlog:remove` | |
| 2 | Navigate to operlog page | Delete and Clean buttons are not present in the toolbar |

---

## TC-029: Permission -- export hidden without export perm

**Priority:** P2 | **Category:** Security

| Step | Action | Expected Result |
|------|--------|-----------------|
| 1 | Login as user WITHOUT `monitor:operlog:export` | |
| 2 | Navigate to operlog page | Export button is not present in the toolbar |

---

## TC-030: Search panel toggle -- collapse / expand

**Priority:** P3 | **Category:** Functional

| Step | Action | Expected Result |
|------|--------|-----------------|
| 1 | Click search panel header or toolbar toggle | Search panel collapses; table takes full width |
| 2 | Click toggle again | Search panel expands; previously entered filter values are preserved |
| 3 | Collapse; apply sort/reset | Sort and reset still work while panel is collapsed |

---

## TC-031: Empty state -- no records

**Priority:** P3 | **Category:** Edge Case

| Step | Action | Expected Result |
|------|--------|-----------------|
| 1 | Clean all logs (TC-024) | Table shows empty state |
| 2 | Observe paginator | Paginator is hidden (`v-show="total > 0"`) |
| 3 | Observe toolbar | Shows "共 0 条记录" |

---

## TC-032: Table column overflow tooltip

**Priority:** P3 | **Category:** UI

| Step | Action | Expected Result |
|------|--------|-----------------|
| 1 | Find a log with a very long `title`, `operName`, `deptName`, or `clientKey` | |
| 2 | Hover over the truncated cell | Tooltip appears showing full text |
| 3 | Verify columns with `:show-overflow-tooltip="true"` | Works for: title, operName, deptName, clientKey, deviceType, browser, os, operIp, costTime |

---

## TC-033: Refresh -- reloads current page

**Priority:** P3 | **Category:** Functional

| Step | Action | Expected Result |
|------|--------|-----------------|
| 1 | Navigate to page 3 | Table shows page 3 records |
| 2 | Click refresh icon in toolbar | Table reloads; stays on page 3 |
| 3 | Verify | Unchanged records; loading spinner briefly visible |

---

## TC-034: Concurrency -- delete already-deleted log

**Priority:** P3 | **Category:** Edge Case

| Step | Action | Expected Result |
|------|--------|-----------------|
| 1 | Open two browser tabs on the same operlog page | |
| 2 | In Tab A, delete log ID 100 | Success |
| 3 | In Tab B, select log ID 100 and click Delete | API returns 404; list reloads; log 100 gone from Tab B |

---

## Test Data Requirements

| Requirement | Detail |
|------------|--------|
| Minimum records | 50+ records with varied `businessType`, `status`, `operName`, date range |
| Failure logs | At least 3 records with `status = 1` and non-empty `errorMsg` |
| JSON payloads | Mix of valid JSON, empty string, and malformed JSON in `operParam` / `jsonResult` |
| Multi-tenant | At least 2 different `tenantId` values if tenant feature is enabled |
| Device diversity | Records with different `deviceType`, `browser`, `os` values |

---

## Summary

| Total test cases | 34 |
|------------------|-----|
| P0 (Smoke) | 2 |
| P1 (Core functional) | 8 |
| P2 (Full functional) | 17 |
| P3 (Edge / UI) | 7 |
