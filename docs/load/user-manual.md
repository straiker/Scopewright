# LOAD User Manual

## What LOAD is for

LOAD is built for API performance and load testing from a focused desktop application. It is intended to make it easier to configure tests, execute them locally, and inspect results in a practical way.

## Main areas of the application

### Dashboard
The dashboard gives you a central place to start new work, continue existing work, and access recent test activity.

### Test setup
The test setup flow is where you define what LOAD should execute.

Common configuration areas include:
- endpoint definitions
- HTTP method selection
- request URL
- headers
- request body where applicable
- load-related execution settings

### Endpoint management
LOAD supports building tests around one or more endpoints so you can organize and execute realistic API load scenarios.

### Running a test
When a run starts, LOAD executes the configured test and provides visibility into the active run state.

Typical run-time views include:
- current execution state
- progress indicators
- live test activity
- access to stop or review the run

### Results
The results area is used to inspect what happened during a run.

Typical result views include:
- summary metrics
- endpoint-level data
- success and failure distribution
- error details
- historical run review

### Run history
Run History stores prior executions so earlier test results can be revisited later.

This is useful for:
- checking regressions
- comparing behavior across runs
- reviewing failures after the fact
- keeping a record of previous performance checks

## Recommended workflow

1. Create or open a project
2. Add and configure endpoints
3. Define the load profile
4. Run the test
5. Review the results
6. Revisit older runs through Run History when needed
