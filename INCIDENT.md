# Incident Summary

**Title:**  Errors on task creation, slow task list refresh, and issues with duplicates and ordering in task list

**Date:**  2026 Feb 8 02:50-05:15 UTC

**Severity:**  High

## Impact

Multiple issues were reported.

### Issue 1
Users were sporadically unable to create tasks in the UI. They were shown only a generic error message.

Workaround: try creating the task again, after one or two additional attempts task creation would usually succeed.

Severity: High

### Issue 2
Users were seeing slow task list loading times.

Severity: Medium

### Issue 3
Users saw duplicated tasks and inconsistent ordering of tasks after refreshing the task list.

Severity: Medium

## Detection
We learned of these issues from customer reports.

## Timeline (UTC)
- 02:50 - Customers report various issues
  - issue 1: I click **Add** and sometimes it just errors. If I try again a few seconds later it works.
  - issue 2: My task list takes a long time to load. My coworker says it’s fine.
  - issue 3: After I refresh, some tasks show up twice. Also the order looks random sometimes.
- 03:00 - reproduced issue 1
- 03:20 - identified root cause of issue 1 and pushed mitigation
- 03:40 - reproduced issue 3
- 04:00 - identified root cause of issue 3
- 04:25 - pushed additional mitigation for issue 1
- 04:27 - pushed mitigation for issue 3
- 05:15 - reproduced and intentified root cause of issue 2 (no immediate mitigation applied)

## Root cause

### Issue 1
The task creation API expected requests to include a `X-Client-Timestamp` header with a properly formatted date string. If this header was not provided or its value was not a properly formatted date string, the request would return an HTTP 500 error.

Specifically, in TaskEndpoints>MapPost, the value of this header was not validated before parsing it as a date. If the value was empty (header was absent) or not a properly formatted date string, a parsing error was thrown.

In the UI (main.js), the variable `includeHeader` was used to determine whether to include the `X-Client-Timestamp` header in the request, and it was set with `Math.random() > 0.35`. Thus, 35% of the time the `X-Client-Timestamp` header was not included in the request.

### Issue 2
The task list API handler, TaskEndpoints>MapGet, retrieves all tasks from the database, then filters the list to tasks for the specified user, orders it by creation time descending, and cuts it down to the specified limit. The query to retrieve all tasks from the database becomes slow when there are a lot of tasks in the database. This also means that even users with fewer tasks will experience slow task list loading.

### Issue 3
When the UI (main.js) handles a refresh, it retrieves the list of tasks from the task list API, then it concatenates this list to the existing task list. This causes duplicated tasks to appear in the task list.

Additionally, although the task list API returns tasks sorted by creation time descending, the UI re-orders them by creation time ascending. So tasks are shown in the UI in ascending creation time order.

## Mitigation / resolution

### Issue 1
Two changes were pushed to mitigate the issue.

First change: in the UI (main.js), set `includeHeader` to 1 so the `X-Client-Timestamp` header is always included in the request.

Second change: in TaskEndpoints>MapPost, if the value of the `X-Client-Timestamp` header is empty, use the current time.

Further fix required: additional error handling should be added to TaskEndpoints>MapPost to handle cases where the header value is not a properly formatted date string. Automated tests for these cases should be added. See Ticket 1.

### Issue 2
The task list API handler, TaskEndpoints>MapGet, should query the database for only tasks for the specified user, ordered by creation time descending, and limited to specified limit. See Ticket 2.

No immediate mitigation was done, as alterations to the database query are risky.

### Issue 3
A change was pushed to the UI (main.js) to replace the existing task list with the retrieved tasks, rather than concatenate it. Additionally, the sorting was removed from the UI.

Further testing should be done to ensure there are no related issues. Automated UI tests would be useful, as this defect was only in the UI.

### Issue 3

## Verification

### Issue 1
Tested task creation in the UI and via the API multiple times.

### Issue 2
No verification as no immediate mitigation was done.

### Issue 3
Tested refreshing the task list in the UI multiple times.

## Follow-ups / action items
- Ticket 1: Handle error cases for X-Client-Timestamp header
- Enhancement: all tasks should be stored with times in UTC
- Ticket 2: Use a narrower database query when listing tasks
- Investigate options for automated UI testing
