---
title: "Week 8 Worklog"
date: 2026-11-08
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Week 8 Objectives:

* Run the security acceptance tests of v0.2.0 and help release it to prod.
* Record the final metrics of the recommendation models against the baseline.
* Add AWS WAF in front of CloudFront in prod, with a runbook.

### Tasks carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Tue | - Security acceptance S1–S6 for v0.2.0 on staging: user B calling `GET` or cancel on user A's order gets 404 with a generic message and A's order does not change, plus the other S cases | 03/11 | 03/11 | `docs/releases/v0.2.0.md` |
| Tue | - Move threat model items O1, O4, O5, O6, O8 to "Done" with the test names, after Hoàng confirmed them; add the S1–S6 results to the security report | 03/11 | 03/11 | Issue #325, PR #326 |
| Thu | - Write the S1–S6 results into the v0.2.0 checklist and fix the table after the team leader's review | 05/11 | 05/11 | Issue #339, PR #350 |
| Thu | - Final metrics of the models against the bestseller baseline (offline, 4 seeds) and the quality gate that stopped weak versions on dev and staging | 05/11 | 05/11 | Issue #353, PR #354 |
| Thu | - AWS WAF for CloudFront in prod (ADR-0006): stack `shop-prd-waf` in us-east-1, 5 rules, logs redact the `authorization` header and cookies; dev and staging have no WAF; threat model C2 updated | 05/11 | 05/11 | #351 |
| Thu | - Approve the `production` environment for the v0.2.0 prod deploy (a person other than the team leader must approve) | 05/11 | 05/11 | `docs/releases/v0.2.0.md` |
| Thu–Fri | - Change the WAF after review: the core rule set only counts until the first logs are checked, the general rate limit only counts `/api/`; new WAF runbook; the `recs-pipeline` runbook explains the false alarm on the first deploy; fix the log query and the WAF clean-up steps | 05/11 | 06/11 | Issue #371, PR #372 |

### Week 8 Achievements:

* v0.2.0 reached prod with ordering and recommendations; all my security cases S1–S6 passed and I approved the prod deploy.
* The models' final metrics are recorded against the baseline, and the quality gate is shown to work on real environments.
* The WAF for prod is merged with a runbook, ready to be created at the next prod release.

### Pending / next week:

* Acceptance tests for v1.0.0-rc.1 (product detail page and events).
* Decide how to handle risk C1 with the team leader.
* Check the WAF logs on prod after the rc.1 deploy.
