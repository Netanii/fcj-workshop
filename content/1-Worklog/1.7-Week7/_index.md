---
title: "Week 7 Worklog"
date: 2026-11-01
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Week 7 Objectives:

* Put the nightly recommendation job into AWS: Lambda, schedule, alarm and runbook.
* Security testing for v0.2.0: IDOR checks, a ZAP baseline scan, and a poisoning experiment on the recommendations.
* Write the first draft of the security report.

### Tasks carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | - Nightly job infrastructure in CDK: Lambda, EventBridge Scheduler at 02:00, least-privilege access as in ADR-0017 (5 actions on `recs`, Scan 4 columns of `products`, Scan `events`), a prod alarm when there is no successful run for 26 hours, and the `recs-pipeline` runbook | 26/10 | 26/10 | Issue #274, PR #275 |
| Mon | - E2E tests for the events API: events are stored, `PURCHASE` and a `userId` sent by the client are rejected; threat model E1, E3, E4 moved to "Done" | 26/10 | 26/10 | Issue #276, PR #277 |
| Tue | - Make the nightly job print a single JSON line so CloudWatch Logs Insights can split the fields | 27/10 | 27/10 | Issue #293, PR #294 |
| Tue | - IDOR review of the orders API: integration tests where another user knows the right `orderId` (view and cancel return 404), plus E2E tests for a forged cursor, 401 and `no-store` | 27/10 | 27/10 | Issue #295, PR #296 |
| Tue | - Poisoning experiment for threat model E2: compared adding up repeated events with keeping the largest weight per user and product; spam that repeats one action dropped from 38–43% to 0–2% of the recommendations | 27/10 | 27/10 | Issue #287, PR #290 |
| Tue | - OWASP ZAP baseline scan on dev: 0 FAIL, 12 WARN, 56 PASS; wrote the missing security headers and how to fix them into threat model L4, C3, then corrected L4 after the team leader's review (no server version leak; SRI and COEP accepted as not applicable; CSP must allow Cognito and Google Fonts) | 27/10 | 27/10 | Issues #297, #300, PRs #298, #301 |
| Tue | - Agree with the team leader on how to split the security work: I take the WAF and risk C1 (calling API Gateway directly); write the data note for the v0.2.0 release (dev and staging mix 365 days of synthetic data, prod uses only real events) | 27/10 | 27/10 | `docs/releases/v0.2.0.md` |
| Sat | - First draft of the security report: threat model, IDOR results, ZAP results, the poisoning experiment and the risks still open | 31/10 | 31/10 | Issue #309, PR #310 |

### Week 7 Achievements:

* The nightly job runs in AWS every night at 02:00 with only the permissions it needs, an alarm in prod and a runbook.
* The events API is covered by E2E tests, and the orders API is checked against IDOR.
* The poisoning experiment showed that keeping the largest weight per user and product makes repeated spam almost useless, so the pipeline keeps that rule.
* The security report has a first draft that collects all results so far.

### Pending / next week:

* Security acceptance tests S1–S6 for v0.2.0 on staging.
* Final model metrics against the baseline.
* AWS WAF for CloudFront in prod.
