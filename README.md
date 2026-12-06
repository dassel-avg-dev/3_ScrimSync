# ScrimSync — Esports Practice Matchmaking Platform

**Group 3 • IT317-G1 • Agile Scrum Project Management**

ScrimSync helps esports teams find a fair practice opponent and lock in a scrimmage without long message threads. A team posts an open slot, the system matches it with a team of similar skill, and both managers confirm the match.

---

## Project Links

- **Kanban Board (GitHub Project):** https://github.com/users/dassel-avg-dev/projects/1
- **Epics (`label:epic`):** https://github.com/dassel-avg-dev/3_ScrimSync/issues?q=label%3Aepic
- **Features (`label:feature`):** https://github.com/dassel-avg-dev/3_ScrimSync/issues?q=label%3Afeature
- **User Stories (`label:user-story`):** https://github.com/dassel-avg-dev/3_ScrimSync/issues?q=label%3Auser-story

---

## Scrum Team (Group 3 — IT317-G1)

| Role | Member |
|---|---|
| **Product Owner** | John Jassim R. Elarcosa |
| **Business Analyst** | Sam Chester R. Cotejo |
| **Scrum Master** | Dassel E. Bacaltos |

---

## Product Backlog Summary

- **5 Epics**, **16 Features** (≥ 3 Features per Epic), **62 User Stories** (≥ 10 Stories per Epic), **620 Acceptance Criteria** (10 testable Given/When/Then ACs per User Story).
- **Priority & Sprint Breakdown:**
  - **High (`Sprint 1`):** 14 User Stories *(core MVP)*
  - **Medium (`Sprint 2`):** 25 User Stories *(v1 baseline)*
  - **Low (`Sprint 3`):** 23 User Stories *(including 21 proposed post-WBS stories)*

| Epic | Features | Feature Count | User Story Count |
|---|---|---|---|
| **E1: Authentication Management** | F1.1 Login, F1.2 Register, F1.3 Change Password, F1.4 Forgot Password | 4 | 15 |
| **E2: Team Management** | F2.1 Update Profile, F2.2 Roster Management, F2.3 Team Invitations | 3 | 13 |
| **E3: Scheduling System** | F3.1 Availability Calendar, F3.2 Match Dashboard, F3.3 Match Result Logging | 3 | 13 |
| **E4: Matchmaking** | F4.1 Skill-Tier Algorithm, F4.2 Opponent Search and Filters, F4.3 Matchmaking Preferences & Rules | 3 | 11 |
| **E5: Notifications** | F5.1 Match Alerts, F5.2 Push Notifications, F5.3 Notification Preferences & Quiet Hours | 3 | 10 |
| **Total** | **F1.1 – F5.3** | **16** | **62** |

---

## Kanban Board & Workflow (Current Stage: Planning)

The GitHub Project uses a 4-column Kanban workflow:

- **`Backlog` (59 items):** Medium & Low priority items queued for `Sprint 2` and `Sprint 3`.
- **`Todo` (24 items):** High priority `Sprint 1` MVP items ready to pick up.
- **`In Progress` (0 items):** Intentionally empty — development has not started yet.
- **`Completed` (0 items):** Intentionally empty — development has not started yet.

### Issue Hierarchy & Acceptance Criteria
- Every item on the board is a real GitHub Issue linked in a 3-level **Sub-issues** hierarchy: **Epic → Feature → User Story**.
- Each **User Story** issue (`#22`–`#83`) contains its **10 `- [ ]` Given/When/Then Acceptance Criteria** checkboxes inside the issue body.

---

## Definition of Ready (DoR) & Definition of Done (DoD)

Prepared November 30, 2026 (Team Agreement signed November 29, 2026):

- **Planning DoR & Planning DoD:** Govern backlog readiness and completion for the current planning stage (INVEST compliance, 10 Given/When/Then ACs per story, PO approval & priorities, dependencies/risks documented, and signed team agreement).
- **Development DoR & Development DoD:** Establish the entry and quality gates for upcoming implementation sprints (UI/UX & technical clarity, sprint estimation, code review, automated/manual testing on Chrome & mobile, security/privacy checks, and PO acceptance).
