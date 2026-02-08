# Runbook — SupportEngineerChallenge

## Service overview
- **Service:** SupportEngineerChallenge.Api
- **Purpose:** Minimal task tracker (create + list tasks)
- **Data store:** SQLite (`app.db` in the API working directory)

## Common commands

**Run locally**
```bash
cd src/SupportEngineerChallenge.Api
dotnet run
```

**Run tests**
```bash
dotnet test
```

## Key endpoints
- `GET /api/tasks?userId={id}&limit={n}`
- `POST /api/tasks`

## Swagger

Access Swagger to test API requests by visiting `http:<hostname>:<port>/swagger` in a browser

## Troubleshooting checklist

### “Create task fails with 500”
- Test task creation via the UI and the API
- Check API logs in console.
- Verify request payload and headers.
- Look for unhandled exceptions in `POST /api/tasks`.
- Look for date parsing errors such as `String '' was not recognized as a valid DateTime`

### “Tasks list is slow”
- Confirm dataset size (seed can be large).
- Test with large seed
- Inspect how the list endpoint fetches and filters data.
- Review query patterns and database usage.
  - Check for unnecessarily broad database queries

### “Duplicates / wrong order after refresh”
- Test the refresh button in the UI multiple times
- Compare API response vs UI rendering.
  - Compare the ordering of tasks in each
- Check the UI state update logic during refresh.
- Verify how the list is merged and ordered.

## Verification steps
- Create tasks multiple times from UI and via Swagger.
- Refresh tasks repeatedly; confirm no duplicates and ordering is correct.
- Validate list endpoint returns only requested user's tasks.
- Seed a very large amount of data and test task list load/refresh.

## Rollback / mitigation ideas
- Roll back to last known good version.
- Temporarily disable problematic client behavior (feature flag / UI change).
  - Check for and remove random elements from UI logic
  - Check for and remove unnecessary/redundant logic from UI
- Add guardrails (e.g. input validation, error handling) to prevent unhandled exceptions.
  - Check whether expected values are present, fall back to a default value if they are missing