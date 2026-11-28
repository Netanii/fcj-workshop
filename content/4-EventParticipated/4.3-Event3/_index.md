---
title: "Event 3"
date: 2026-11-28
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

# Talk on AWS Security Agent: design review and AI-assisted penetration testing

- **Date:** 24/10/2026
- **Location:** AWS Vietnam office, Bitexco tower, Ho Chi Minh City
- **Role:** Attendee
- **Speaker:** Nguyen Tuan Thinh

![At the talk](security-agent-2026-10-24-checkin.jpg?width=360px)

### Main content

The talk introduced **AWS Security Agent**, an AWS service that helps teams check security across the development lifecycle:

- **Design security review:** the agent reads design documents and checks them against the security requirements an organization defines once, before code is written.
- **Code security review:** it can review pull requests in a connected GitHub repository.
- **Penetration testing on demand:** AI agents learn the application from its documentation, source code and test credentials, then run attack chains against the deployed web application (covering the OWASP Top 10) and report findings with the attack path and how to fix it.
- **Safety rules:** a test can only start after proving ownership of the target, requests to URLs outside the target are blocked, out-of-scope URLs can be listed, and test credentials are kept in AWS Secrets Manager or provided by a Lambda function. It is meant to support, not replace, a professional penetration test.
- The speaker shared resources: the getting started guide, how to run a penetration test and a design review, the documentation and the pricing page.

![Resources slide](security-agent-2026-10-24-slide.jpg)

### What I learned

- This talk was the closest to my major and my part of the project. Until then I had checked our shop with a threat model, IDOR tests and an OWASP ZAP baseline scan; the talk showed how an agent can use the application's context to find issues a scanner misses.
- **Design review before code** matches how we work with a threat model: catching a design problem early is cheaper than fixing it after deployment.
- **Scope and ownership come first.** Proving ownership and blocking other URLs is the same rule I follow when testing: only test systems you own or are allowed to test.
