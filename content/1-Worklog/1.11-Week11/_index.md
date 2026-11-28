---
title: "Week 11 Worklog"
date: 2026-11-28
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Week 11 Objectives:

* Finish the screenshots for chapter 5.5.
* Redraw the main architecture diagram by hand with the mentor's feedback.
* Run my acceptance cases for v1.0.1, review the release PRs and approve the prod deploy.
* Copy the team sections to this report site.

### Tasks carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon–Tue | - Deploy my own sandbox stack `shop-sbx-nhan` to follow chapter 5.5 step by step: built the web, bootstrapped CDK, created the HMAC key in SSM, used the shop to create events, ran the nightly job and checked `recs`; took 13 screenshots with the account ID, email and user ID masked | 23/11 | 24/11 | Chapter 5.5 |
| Thu–Sat | - Redraw the main architecture diagram in draw.io from the team leader's version: 34 arrows in 4 line types, flows numbered 1–13 with a separate flow list, the AI recommendation area highlighted, labels with a bold name and a light note, and a legend; then 3 fixes from the team leader (stock is reserved in `ordering`, the S3 label, an arrow to Parameter Store) | 26/11 | 28/11 | [AWS Architecture Icons](https://aws.amazon.com/architecture/icons/) |
| Fri | - v1.0.1 acceptance on staging, cases M1, M2, T2, T4: turning on two-factor authentication with an authenticator app (wrong code message, no auto-submit, "On" label), sign-in asks for the code only while it is on, signing out in one tab sends the other tab home, guest carts from two tabs are merged after sign-in. Found that my phone clock was off, so codes from the app were rejected; a code made from the same key with the computer's clock was accepted | 27/11 | 27/11 | `docs/releases/v1.0.1.md`, [RFC 6238 (TOTP)](https://datatracker.ietf.org/doc/html/rfc6238) |
| Fri | - Review the acceptance results PR: all 9 rows had `||`, which made 6 cells in a 5-column table so GitHub hid the whole result column; approved after the fix | 27/11 | 27/11 | PR #574 |
| Fri | - Review and approve the release PR `release/v1.0.1` → `main` (checked that only docs changed after the acceptance), approve the `production` environment for tag `v1.0.1`, and approve the PR that brings the release back to `develop` | 27/11 | 27/11 | PRs #575, #577 |
| Fri | - Re-run case T4 at Hoàng's request with DevTools "Keep log" on, to help with issue #573 | 27/11 | 27/11 | Issue #573 |
| Sat | - Copy the team sections (Proposal, Blogs, Workshop and the interactive diagrams) from the team leader's site and fix the diagram links; complete this worklog for weeks 6–12 | 28/11 | 28/11 | [fcj-workshop](https://github.com/Netanii/fcj-workshop) |

### Week 11 Achievements:

* Chapter 5.5 has all 13 screenshots, taken on a real AWS stack.
* The main architecture diagram follows the mentor's feedback and is used for the team submission.
* v1.0.1 reached prod: all 9 acceptance cases passed, and I reviewed the release PRs and approved the prod deploy.
* This site now has the same team sections as my teammates' sites.

### Pending / next week:

* Submit the report and the Workshop link before 30/11.
* Fix issue #571 ("Frequently bought together" shows unrelated items) for the next release.
