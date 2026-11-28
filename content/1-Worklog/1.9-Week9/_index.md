---
title: "Week 9 Worklog"
date: 2026-11-15
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Week 9 Objectives:

* Run my acceptance cases for v1.0.0-rc.1 on staging.
* Settle risk C1 (calling API Gateway directly, bypassing the WAF).
* Check the WAF on prod after the rc.1 deploy.

### Tasks carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | - Risk C1 settled with the team leader: accepted and recorded as a known limitation for rc.1, because closing the `execute-api` URL needs a custom domain with ACM, which the team does not have; updated `threat-model.md` | 09/11 | 09/11 | PR #407, `docs/security/threat-model.md` |
| Tue | - rc.1 acceptance on staging, cases W1–W3 and E1: the new product detail page on desktop and on a 440 px phone, the spec panel (scroll, table of contents, Esc returns focus), a missing product shows the right message and the API returns 404; the `events` table has `VIEW` and `ADD_TO_CART` with a 64-character `userIdHash`, no email or real `userId`, TTL 90 days | 10/11 | 10/11 | `docs/releases/v1.0.0-rc.1.md` |
| Tue | - Report that `/favicon.ico` returns 403 (no favicon in the build; S3 only lets CloudFront read, so a missing file is 403 instead of 404) | 10/11 | 10/11 | Issue #431 |
| Wed | - Review and approve the release PR `release/v1.0.0` → `main` for rc.1, together with Hoàng | 11/11 | 11/11 | PR #430 |
| Fri | - Check the WAF on prod with the runbook: placed and cancelled an order and sent a test request with `<script>` in the query; the team leader ran the Logs Insights query: the test request was COUNTED, 0 BLOCK, and the 49 other counted requests all carried the test payload in `Referer` (not false positives) | 13/11 | 13/11 | `docs/runbooks/waf.md` |

### Week 9 Achievements:

* All my rc.1 cases passed; the events from the website are stored correctly and anonymously on staging.
* Risk C1 has a clear decision and is written down as a known limitation.
* The prod WAF works without false positives, so the core rule set can move from counting to blocking.

### Pending / next week:

* Update the WAF runbook with the prod check and the blocking mode.
* Risk L9: sign out every device after a password reset.
