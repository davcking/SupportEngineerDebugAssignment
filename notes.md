## asumptions

I am assuming I have a sandbox environment to test in, and any changes to the data (task creation, seed data, etc) I made here were done in this sandbox

## Errors running tests

I was unable to run the tests

First I got this error:

    tests were not able to run
    > dotnet test
    Determining projects to restore...
    All projects are up-to-date for restore.
    SupportEngineerChallenge.Api -> C:\fhth\SupportEngineerDebugAssignment\src\SupportEngineerChallenge.Api\bin\Debug\net8.0\SupportEngineerChallenge.Api.dll
    C:\fhth\SupportEngineerDebugAssignment\tests\SupportEngineerChallenge.Tests\TaskApiTests.cs(9,29): error CS0246: The type or namespace name 'IClassFixture<>' could not be found (are you missing
    a using directive or an assembly reference?) [C:\fhth\SupportEngineerDebugAssignment\tests\SupportEngineerChallenge.Tests\SupportEngineerChallenge.Tests.csproj]
    C:\fhth\SupportEngineerDebugAssignment\tests\SupportEngineerChallenge.Tests\TaskApiTests.cs(18,6): error CS0246: The type or namespace name 'FactAttribute' could not be found (are you missing a
    using directive or an assembly reference?) [C:\fhth\SupportEngineerDebugAssignment\tests\SupportEngineerChallenge.Tests\SupportEngineerChallenge.Tests.csproj]
    C:\fhth\SupportEngineerDebugAssignment\tests\SupportEngineerChallenge.Tests\TaskApiTests.cs(18,6): error CS0246: The type or namespace name 'Fact' could not be found (are you missing a using di
    rective or an assembly reference?) [C:\fhth\SupportEngineerDebugAssignment\tests\SupportEngineerChallenge.Tests\SupportEngineerChallenge.Tests.csproj]
    C:\fhth\SupportEngineerDebugAssignment\tests\SupportEngineerChallenge.Tests\TaskApiTests.cs(32,6): error CS0246: The type or namespace name 'FactAttribute' could not be found (are you missing a
    using directive or an assembly reference?) [C:\fhth\SupportEngineerDebugAssignment\tests\SupportEngineerChallenge.Tests\SupportEngineerChallenge.Tests.csproj]
    C:\fhth\SupportEngineerDebugAssignment\tests\SupportEngineerChallenge.Tests\TaskApiTests.cs(32,6): error CS0246: The type or namespace name 'Fact' could not be found (are you missing a using di
    rective or an assembly reference?) [C:\fhth\SupportEngineerDebugAssignment\tests\SupportEngineerChallenge.Tests\SupportEngineerChallenge.Tests.csproj]

I resolved this by adding `using Xunit;` to TaskApiTests.cs.

Then I got:

    > dotnet test
    Determining projects to restore...
    All projects are up-to-date for restore.
    SupportEngineerChallenge.Api -> C:\fhth\SupportEngineerDebugAssignment\src\SupportEngineerChallenge.Api\bin\Debug\net8.0\SupportEngineerChallenge.Api.dll
    SupportEngineerChallenge.Tests -> C:\fhth\SupportEngineerDebugAssignment\tests\SupportEngineerChallenge.Tests\bin\Debug\net8.0\SupportEngineerChallenge.Tests.dll
    Test run for C:\fhth\SupportEngineerDebugAssignment\tests\SupportEngineerChallenge.Tests\bin\Debug\net8.0\SupportEngineerChallenge.Tests.dll (.NETCoreApp,Version=v8.0)
    Microsoft (R) Test Execution Command Line Tool Version 17.10.0 (x64)
    Copyright (c) Microsoft Corporation.  All rights reserved.

    Starting test execution, please wait...
    A total of 1 test files matched the specified pattern.
    Testhost process for source(s) 'C:\fhth\SupportEngineerDebugAssignment\tests\SupportEngineerChallenge.Tests\bin\Debug\net8.0\SupportEngineerChallenge.Tests.dll' exited with error: Error:
    An assembly specified in the application dependencies manifest (SupportEngineerChallenge.Tests.deps.json) was not found:
        package: 'FluentAssertions', version: '6.12.0'
        path: 'lib/net6.0/FluentAssertions.dll'
    . Please check the diagnostic logs for more information.

    Test Run Aborted.

I tried for some time to address the dependencies issue here but was unable to get it working.

## Report 1 — Create task 500s
> “I click **Add** and sometimes it just errors. If I try again a few seconds later it works.”

I can repro this sporadically

UI shows "Add failed: 500 Internal Server Error"

console log:

    info: Microsoft.AspNetCore.Routing.EndpointMiddleware[1]
      Executed endpoint 'HTTP: POST /api/tasks/'
    fail: Microsoft.AspNetCore.Server.Kestrel[13]
      Connection id "0HNJ6NII6I880", Request id "0HNJ6NII6I880:00000008": An unhandled exception was thrown by the application.
      System.FormatException: String '' was not recognized as a valid DateTime.
         at System.DateTimeParse.Parse(ReadOnlySpan`1 s, DateTimeFormatInfo dtfi, DateTimeStyles styles)
         at System.DateTime.Parse(String s)
         at SupportEngineerChallenge.Api.Endpoints.TaskEndpoints.<>c.<<MapTaskEndpoints>b__0_1>d.MoveNext() in C:\fhth\SupportEngineerDebugAssignment\src\SupportEngineerChallenge.Api\Endpoints\TaskEndpoints.cs:line 29
      --- End of stack trace from previous location ---
         at Microsoft.AspNetCore.Http.RequestDelegateFactory.ExecuteTaskResult[T](Task`1 task, HttpContext httpContext)
         at Microsoft.AspNetCore.Http.RequestDelegateFactory.<>c__DisplayClass102_2.<<HandleRequestBodyAndCompileRequestDelegateForJson>b__2>d.MoveNext()
      --- End of stack trace from previous location ---
         at Microsoft.AspNetCore.Routing.EndpointMiddleware.<Invoke>g__AwaitRequestTask|7_0(Endpoint endpoint, Task requestTask, ILogger logger)
         at Swashbuckle.AspNetCore.SwaggerUI.SwaggerUIMiddleware.Invoke(HttpContext httpContext)
         at Swashbuckle.AspNetCore.Swagger.SwaggerMiddleware.Invoke(HttpContext httpContext, ISwaggerProvider swaggerProvider)

TaskEndpoints MapPost is parsing a DateTime from the value in the requests's X-Client-Timestamp header and fails if it is not a valid date-time format, including empty

in main.js addTask - includeHeader is used to determine if request should include this header. it is set with `Math.random() > 0.35`

mitigation - set includeHeader to 1 - always true

additional mitigation - with UI only mitigation, API requests in swagger to create tasks aren't working - also added check in TaskEndpoints to use current time if time from the header is empty

proper fix - API should validate header exists and is valid format, use current time if missing, add tests

currently the only task creation test includes the header - there should be a test without this header

additional note - when I created tasks in the UI their created-at time used my local time zone, but the data seeder seemed to be using UTC. In my additional mitigation I had TaskEndpoints use the local time zone too, to match what the UI does. But this should be standardized to store all tasks with times in UTC. I would raise this as an enhancement rather than a defect.

validation - tested task creation via UI and API (swagger) multiple times

## Report 2 — Slow lists
> “My task list takes a long time to load. My coworker says it’s fine.”

so far can't repro this - loading tasks for any user (UI and API) takes about 1s

checking db, all users were seeded with 12,000 tasks, and I've added 10 for user-001 so far

main.js refresh always sends GET /api/tasks request with limit=50

TaskEndpoints MapGet seems to retrieve all tasks from the db then filter to the specified user, sort by created time descending, and limit to the specified limit clamped to 1-200

update appsettings.json to seed 500,000 tasks per user, delete db and restart app, cut off seeding so user-005 has only 6000 tasks

now it takes 5-6s to load tasks (via UI and API) for each user, including user-005 who has only 6000 tasks

fix - TaskEndpoints MapGet should narrow the db query to only relevant tasks

I will not attempt a quick mitigation for this as it will involve altering the db query which is high risk

automated performance tests would be usefull - run the GET /api/tasks API and measure response time

## Report 3 — Duplicates / ordering weirdness
> “After I refresh, some tasks show up twice. Also the order looks random sometimes.”

I can repro this easily. every time I click Refresh the list of tasks gets longer and duplicates are added. tasks remain in ascending order by created time with 1s granularity

GET /api/tasks returns results in descending created-at order, UI displays ascending created-at order

main.js refresh concatenates the freshly retrieved tasks to the existing list in the UI. it also sorts them

mitigation - replace task list instead of concatenate, also remove ordering in UI (results from API are ordered)

no additional fix needed, but further testing of the UI is necessary

automated UI testing would be a good idea - this defect is only the UI

validation - tested refresh in UI multiple times