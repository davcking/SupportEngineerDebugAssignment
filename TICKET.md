# Ticket 1

**Title:**  Handle error cases for X-Client-Timestamp header

**Priority:** P2 (High)

**Owner:**  David King

## Description
When a request to the task creation API (`POST /api/tasks`) does not include a `X-Client-Timestamp` header, or this header's value is not a properly formatted date string, the request returns an HTTP 500 error.

TaskEndpoints>MapPost should validate the header value is present and is a properly formatted date string, otherwise use the current time.

Tests for these cases are needed.

## Acceptance criteria
- task creation API handles missing or improperly formatted `X-Client-Timestamp` header by using the current time
- automated tests for missing and imporperly formatted `X-Client-Timestamp` header

# Ticket 2

**Title:**  Use a narrower database query when listing tasks

**Priority:** P3 (Medium)

**Owner:**  David King

## Description
The handler for the task list API (`GET /api/tasks`), TaskEndpoints>MapGet, retrieves all tasks from the database, then filters the list to tasks for the specified user, orders it by creation time descending, and cuts it down to the specified limit. This is slow.

It should use a narrower database query that applies these filters, ordering, and limit, rather than retrieve all tasks from the database.

We should also have automated performance tests for the task list API, which measures the response time of API requests.

## Acceptance criteria
- Task list API handler queries the database for only the relevant tasks
- Add automated performance tests for Task list API