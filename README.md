# CoachPilot — case study

**A complete AI coaching platform — web app, native mobile app, backend, and payments — shipped in weeks, not quarters.**

🟢 Live: **[coachpilotapp.com](https://coachpilotapp.com)** · Case study: **[catapulthq.dev/work/coachpilot](https://catapulthq.dev/work/coachpilot/)**

![CoachPilot chat](assets/02-chat-desktop.png)

## The scope

Coaches were juggling scheduling, clients, habits, and payments across five tools. CoachPilot replaces the stack:

- **AI-assisted coaching chat** — desktop and mobile
- **Habit tracking** — programs, streaks, accountability
- **Progress & stats** — client dashboards for coaches
- **Payments** — subscriptions built in
- **Voice input** — talk instead of type

## Screenshots

| Habits | Stats |
|---|---|
| ![Habits](assets/03-habits-desktop.png) | ![Stats](assets/05-stats-desktop.png) |

Mobile chat:

<img src="assets/06-chat-mobile.png" width="320" alt="Mobile chat" />

## Architecture

- **Backend:** NestJS + TypeORM + PostgreSQL — one API serving web, mobile, and admin
- **Web:** Next.js
- **Mobile:** React Native / Expo — one codebase, both stores
- End-to-end ownership: architecture → build → deploy → app-store delivery

## Stack

`NestJS` `TypeORM` `PostgreSQL` `Next.js` `React Native / Expo` `TypeScript` `Stripe`

## Why is the source private?

CoachPilot is a live commercial product. This repo is the public case study.

---

Built by [Catapult](https://catapulthq.dev) — founder-led, AI-native product studio. Production MVPs in 24 hours to one week, fixed price. **[Get a quote →](https://catapulthq.dev/#pricing)**
