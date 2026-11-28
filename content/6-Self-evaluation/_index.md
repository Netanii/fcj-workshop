---
title: "Self-Assessment"
date: 2026-11-28
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

During my internship in the **First Cloud AI Journey Workforce Bootcamp** at **Amazon Web Services Vietnam** from **14/09/2026** to **14/12/2026**, I worked in a team of three on [shop-ai](https://github.com/hhieuann/shop-ai), a serverless computer-parts shop on AWS with its own product recommendations. As the Information Security student of the team, my part was the data, the recommendation models and their nightly pipeline, the events module, and security.

What I did, with evidence in the worklog and on GitHub:

* **Recommendations:** association rules for "Frequently bought together", item-based collaborative filtering for "For you", and a bestseller baseline; a nightly job on Lambda and EventBridge Scheduler that writes versioned results and only switches to a new version when it is not worse than the baseline.
* **Data and privacy:** the events module stores views, add-to-cart and purchases with the user ID replaced by an HMAC hash, and deletes them after 90 days.
* **Security:** the threat model, IDOR tests, a ZAP baseline scan, a recommendation poisoning experiment, AWS WAF for CloudFront in prod, and risk L9 (sign out every device after a password reset) with an alarm.
* **Releases:** cross acceptance tests for v0.1.0, v0.2.0, v1.0.0-rc.1, v1.0.0 and v1.0.1, reviews of release pull requests, and approving prod deploys.
* **Report:** workshop chapter 5.5 with screenshots from my own sandbox stack, and the hand-drawn main architecture diagram used for the team submission.

Through this work I improved my skills in AWS (Lambda, DynamoDB, Cognito, WAF, CloudWatch, CDK), Python and TypeScript, testing, and working in a team with issues, pull requests and code review.

To reflect on my internship objectively, I evaluate myself on the following criteria:

| No. | Criteria | Description | Good | Fair | Average |
| --- | --- | --- | --- | --- | --- |
| 1 | **Professional knowledge & skills** | Understanding of the field, applying knowledge in practice, proficiency with tools, work quality | ✅ | ☐ | ☐ |
| 2 | **Ability to learn** | Ability to absorb new knowledge and learn quickly | ✅ | ☐ | ☐ |
| 3 | **Proactiveness** | Taking initiative, seeking out tasks without waiting for instructions | ☐ | ✅ | ☐ |
| 4 | **Sense of responsibility** | Completing tasks on time and ensuring quality | ✅ | ☐ | ☐ |
| 5 | **Discipline** | Adhering to schedules, rules, and work processes | ✅ | ☐ | ☐ |
| 6 | **Progressive mindset** | Willingness to receive feedback and improve oneself | ✅ | ☐ | ☐ |
| 7 | **Communication** | Presenting ideas and reporting work clearly | ☐ | ✅ | ☐ |
| 8 | **Teamwork** | Working effectively with colleagues and participating in teams | ✅ | ☐ | ☐ |
| 9 | **Professional conduct** | Respecting colleagues, partners, and the work environment | ✅ | ☐ | ☐ |
| 10 | **Problem-solving skills** | Identifying problems, proposing solutions, and showing creativity | ✅ | ☐ | ☐ |
| 11 | **Contribution to project/team** | Work effectiveness, innovative ideas, recognition from the team | ✅ | ☐ | ☐ |
| 12 | **Overall** | General evaluation of the entire internship period | ✅ | ☐ | ☐ |

### Needs Improvement

* **Proactiveness:** I mostly took the tasks the team leader assigned and reviewed teammates' work when asked. I want to suggest tasks and improvements myself earlier.
* **Time management:** some work was finished close to the deadline, for example the screenshots for chapter 5.5. I want to plan buffer time for steps that depend on AWS deployments.
* **Communication:** my progress updates were sometimes long or late. I want to report shorter and more often, and ask for help sooner when I am blocked.
