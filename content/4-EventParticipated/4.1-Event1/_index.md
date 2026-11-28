---
title: "Event 1"
date: 2026-11-28
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---

# FCAJ Buildrathon 2026 Kickoff and the talkshow "The Thinking Behind Building The Bot"

- **Date:** 26/09/2026
- **Location:** AWS Vietnam office, Bitexco tower, Ho Chi Minh City
- **Role:** Attendee
- **Partner:** CMC Global

![Check-in with my teammate at the kickoff](kickoff-2026-09-26-checkin.jpg?width=420px)

### Main content

- The kickoff of the FCAJ Buildrathon 2026 for the interns of the program.
- A talkshow by CMC Global about an internal **Market Slack Bot**. The speaker walked through how the bot grew piece by piece:
  - Slack requests arrive through **Socket Mode** (WebSocket); a **response gate** decides which ambient posts the bot should answer; **Claude Code** runs with the rules, the bot's `SOUL.md`, the thread memory and the message, and prints JSON.
  - `SOUL.md` describes each bot: name, role, description, model, and a mandatory **scope** that drives a live classifier on every channel message. Messages outside the scope are dropped (fail-closed), with no opt-out.
  - Later pieces: **bot-schedule** for planned turns, an **internal API** for app-owned jobs, and **cron + a database** for memory and scheduled jobs.
  - The main message: *"Each piece answered a question I actually faced. Every piece had a reason to exist."*
- A slide on IT jobs in Vietnam: median salaries by role and years of experience (source: ITviec).

![Market Slack Bot: the full picture](kickoff-2026-09-26-market-slack-bot.jpg)

![Jobs on market](kickoff-2026-09-26-jobs-on-market.jpg)

### What I learned

- **Build only what a real problem needs.** The bot did not start with every component; each one was added when a problem appeared. I kept this in mind for our nightly recommendation pipeline: the quality gate and the ACTIVE pointer were added because we needed a safe way to switch versions, not for show.
- **Fail-closed by default.** The scope gate drops anything it is not sure about. This is the same idea I used in security work for the project: reject what is not explicitly allowed (for example, the events API rejects `PURCHASE` and any `userId` sent by the client).
- **Know the market.** The salary table showed how experience changes pay for each role, which helped me think about which skills to build after the internship.
