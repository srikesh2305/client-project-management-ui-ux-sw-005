# Design Documentation — Client Project Management UI (UX-SW-005)

**Student:** Srikesh · **Student Code:** DAS016454 · **Task ID:** UX-SW-005
**Figma:** https://www.figma.com/design/zawICSLY2aO1pfhxB3w8Z1
**Interactive Prototype:** https://www.figma.com/proto/zawICSLY2aO1pfhxB3w8Z1/Client-Project-Management-UI-%E2%80%94-UX-SW-005?node-id=2-170&p=f&t=ZslDkatkB5eRhuXf-0&scaling=min-zoom&content-scaling=fixed&page-id=2%3A3&starting-point-node-id=2%3A170
**Task Link:** https://www.freeinternships.in/ui-ux-internship/virtual-ui-ux-internship-project-management-ux-sw-005.php

## Product
**ProjectFlow** — a client project management workspace where delivery teams and clients share one view of projects, kanban tasks, milestones, time, files and discussion. Designed from scratch in Figma as a high-fidelity UI with an interactive prototype.

## Research & Process
Studied Asana, Trello, ClickUp and Monday patterns: dashboard-first overview, kanban drag-and-drop, task detail modals, milestone timelines, timesheets and activity feeds. Personas: project manager (Srikesh), delivery team (designers/developers), and client approver (Nova Retail). Workflow mapped: project → tasks → board → review → milestone → launch, with time/files/chat supporting every step. Then: design system → 8 desktop screens → tablet/mobile → prototype wiring → screenshots, video and documentation.

## Design System
- **Colors:** Primary Indigo `#4F46E5`, Primary Dark `#3730A3`, Accent `#06B6D4`, Background `#F5F6FA`, Dark `#17172E`. Task status colors: Todo slate `#64748B`, In Progress blue `#2563EB`, Review amber `#D97706`, Done green `#16A34A`, Urgent red `#DC2626`.
- **Typography:** Inter headings, Poppins body. Scale: 28 page title / 16 section / 14 body / 11 caption.
- **Spacing:** 8px grid (4/8/16/24/32), 248px sidebar, 40px content padding, 16px card radius, 24px gutters.
- **Components:** KPI cards, project rows with progress, task cards (priority badge, assignee avatar, due date, checklist progress), status/priority badges, avatar stacks, tabs, tables, timeline, timer, file cards, chat bubbles, activity feed.
- **States:** drag-and-drop (card lifts, column highlights), empty column, loading skeleton, error, hover (indigo border + quick actions), typing indicator.

## Screens (8 desktop 1440px + responsive)
1. **Dashboard** — KPIs, all-projects overview with progress/deadlines/health, upcoming deadlines, team workload.
2. **Project Detail** — project header with progress, Tasks/Milestones/Files tabs, task table, team + next milestone.
3. **Task Board (Kanban)** — Todo / In Progress / Review / Done columns, task cards with priority, assignee, due date; drag states.
4. **Task Detail Modal** — status/priority, assignees, due date, estimate, checklist, attachments, client comments, actions.
5. **Milestone Tracker** — vertical timeline with owners/progress, milestone health, at-risk warning.
6. **Time Tracking** — running timer, weekly billable summary, timesheet table, per-day and per-project reports.
7. **File Sharing** — drag-and-drop upload, file cards with type/size/owner/version, storage and client access.
8. **Team Collaboration** — project chat with typing indicator and quick replies, activity feed.
Plus Cover, Design System, Tablet Dashboard (768px), Mobile Task Board (375px), Mobile Dashboard (375px). 13 frames total.

## Key Design Decisions
- Indigo primary for a focused, professional product feel; cyan accent for time/live elements.
- Status color always means task state, so board health reads at a glance.
- Dashboard answers "what needs attention?" first: deadlines and at-risk projects before detail.
- Kanban cards carry priority, assignee, due date and checklist progress — no need to open every task.
- Task detail is a modal over the board, so context is never lost.
- Client is a first-class user: approver role, comments and view/comment file access.
- Milestone health panel flags risk early with a one-tap client nudge.
- Responsive: sidebar → icon rail (tablet) → bottom navigation + column chips (mobile).

## Interactions / Prototype
Sidebar navigation wired across all 8 desktop screens (dissolve, ease-out 0.25s), flow starting at Dashboard. Designed interactions: drag-and-drop tasks between columns, modal transitions, progress animations, hover effects, timer start/pause, file upload, chat typing indicator.

## Learning Outcomes
Dashboard and kanban design, task workflow and modal design, milestone timeline design, time-tracking/timesheet patterns, file management with versions, team collaboration patterns, creating an original design system with semantic status colors, responsive design, and interactive prototyping in Figma.

Thank you to Data Alcott Systems and freeinternships.in for this learning opportunity.
