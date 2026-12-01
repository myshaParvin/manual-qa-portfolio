# Sample Test Plan: Business Web Application

> Generalized portfolio sample. The application, users, and data below are fictional.

## Objective

Check that a user can complete a core business workflow, that submitted information is validated, and that the resulting summary is accurate and understandable.

## Scope

- Required and optional field validation
- Successful submission and confirmation
- Invalid and boundary input handling
- Summary values and filters
- Access restrictions for a user without the required permission

## Out of scope

- Production integrations and live customer records
- Load, penetration, and accessibility certification testing
- Validation of third-party services outside the test environment

## Test approach

Use a mix of positive, negative, boundary, exploratory, and regression checks. Prioritize failures that block task completion, expose data to an unauthorized user, or display an incorrect result.

## Entry criteria

- A stable test environment is available.
- Acceptance criteria and supported input rules are known.
- Fictional test accounts and data are ready.

## Exit criteria

- Planned high-priority scenarios have an execution status.
- Blocking and high-impact defects are reported with reproducible steps.
- Remaining risks and blocked checks are communicated.

## Risks and mitigations

| Risk | Example check |
| --- | --- |
| Invalid data is accepted | Try missing required values and malformed input |
| Calculated or summarized values are wrong | Compare displayed results with an independently calculated expected value |
| A user can access an action they should not use | Check the action with a restricted test account |
| A defect cannot be reproduced | Record exact steps, test data category, environment, and repeatability |
