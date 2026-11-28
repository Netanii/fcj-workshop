---
title: "Week 10 Worklog"
date: 2026-11-22
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Week 10 Objectives:

* Close risk L9: sign out every device after a password reset.
* Write workshop chapter 5.5 (recommendations and data security).
* Run my acceptance cases for v1.0.0.

### Tasks carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | - Update the WAF runbook with the prod check results and the blocking mode | 16/11 | 16/11 | Issue #459, PR #460 |
| Mon | - Risk L9: a Cognito Post confirmation trigger calls `AdminUserGlobalSignOut` after a password reset, so old sessions on other devices are revoked | 16/11 | 16/11 | Issue #461, PR #464 |
| Tue | - Test trigger failures on dev with the team leader: an IAM error returns `UserLambdaValidationException`, a throttle returns `UnexpectedLambdaException`, and Cognito changes the password before the trigger runs | 17/11 | 17/11 | Issue #475 |
| Tue | - Hide the trigger's error detail from the browser (fixed code `SESSION_REVOKE_FAILED`) and add a prod alarm on Errors + Throttles with metric math, because a throttled function has 0 Errors | 17/11 | 17/11 | Issue #475, PR #476 |
| Tue | - Workshop chapter 5.5 (self-built recommendations and data security): generate data and evaluate the models locally, run the pipeline on AWS, anonymize user data, the poisoning experiment and the cost | 17/11 | 17/11 | Issue #480, PR #486 |
| Thu | - Fix chapter 5.5 after review; record in the threat model (L14) the limits of changing username and email through Cognito | 19/11 | 19/11 | PRs #504, #506 |
| Sun | - v1.0.0 acceptance on staging, cases N1, N4, N5, N7: an order with 3 items and the right total moves from `PENDING` to `CONFIRMED`; changing the password signs out everywhere (the old refresh token is revoked); an invalid username is rejected and a valid one shows in the header at once; an unknown path shows the 404 page | 22/11 | 22/11 | `docs/releases/v1.0.0.md` |

### Week 10 Achievements:

* Risk L9 is closed: a password reset signs out every device, the error does not leak details, and prod has an alarm.
* Workshop chapter 5.5 is merged after review.
* All my v1.0.0 cases passed on staging.

### Pending / next week:

* Take the screenshots for chapter 5.5 on my own sandbox stack.
* Acceptance tests for v1.0.1.
