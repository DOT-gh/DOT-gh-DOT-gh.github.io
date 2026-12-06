# Edu_Survival_Kit (Dot Kit)

> **Live Platform:** [dot-kit.app](https://dot-kit.app) | **License:** MIT | **Research:** 3x IEEE Published | **MIPRO Invitee**

<img width="1680" height="920" alt="Снимок экрана 2026-12-05 в 11 39 59" src="https://github.com/user-attachments/assets/b3e3c1c5-4735-42f0-b2f7-7ba3fce40490" />

**Edu_Survival_Kit** is an open-source, ultra-lightweight, **offline-first adaptive learning platform** designed to keep school education running smoothly during blackouts, war, and unstable internet connectivity in Ukraine.


Built to run completely in the browser without an internet connection (optimized even for low-end and legacy devices) and seamlessly sync progress with the teacher's dashboard once connectivity returns.

---

## Core Architecture & Features

* **True Offline-First Engine:** Powered by custom Service Workers (`sw.js`) and local caching. Students can close the browser, reboot their device, and continue studying, coding, and taking tests with zero internet access.
* **Two-Phase Adaptive Learning:**
  * *Phase 1:* Standard classroom workflow for baseline assessment.
  * *Phase 2:* AI-driven personalization where tasks, hints (across 6 adaptive AI complexity tiers), and explanations are dynamically tailored to each student.
* **AI Cognitive & Skill Profiling:** Analyzes learning patterns and general intelligence ($g$-factor) metrics to build an interactive **Knowledge Graph** (skill tree) and private encrypted AI tutor chats, generating actionable insights for students, parents, and educators.
* **Built-in Coding & Anti-Cheating:** Integrated code execution environment alongside client-side code obfuscation to prevent answer scraping.
* **Gamified Progression:** Replaces rigid grading with XP, streaks, hidden achievements, unlockable mini-games tied to homework completion, and automated AI rubric conversion for teachers.

---

## Tech Stack

* **Framework:** Next.js 14 (App Router), React 18, TypeScript
* **Styling & UI:** Tailwind CSS, shadcn/ui, Radix UI (OLED Dark Theme for battery saving)
* **Offline & Storage:** Custom Service Workers, LocalStorage / IndexedDB sync

---

## Real-World Impact & Academic Recognition

* **Live School Deployment:** Actively used by real school classes in Ukraine to maintain uninterrupted education during power and network outages.
* **Competitions:** 1st Place winner in **4 national Ukrainian competitions** and participant in **2 international conferences**.
* **Publications:** Backed by **3 peer-reviewed IEEE publications** covering offline-first EdTech architecture and AI-driven cognitive profiling.
* **International Recognition:** Officially invited to present across **3 tracks at MIPRO** (Croatia).

---
## Roadmap (Autonomous AI Architecture)

* **From Manual Work to Autonomous AI Agents:** Currently, class exercises are crafted manually. The next milestone is building a self-sustaining AI agent pipeline that automatically generates, validates, and adapts task variations into lightweight static offline bundles.
* **AI-Assisted Engineering:** Leveraging advanced AI coding assistants to scale multi-subject modules, local sync engines, and automated grading tools.

---

## Live Access & License

* **Platform:** [https://dot-kit.app](https://dot-kit.app)
* **License:** MIT
