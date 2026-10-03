<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Roadmap</h1>
<p>8 sprints, 1 week each. Chat is the critical path — everything downstream is scoped around protecting it.</p>

Sprint | Focus | Full-stack dev | Trainee (backend-only) | AI/ML engineer
-- | -- | -- | -- | --
1 | Auth & login | JWT auth, password hashing, protected routes, login/signup UI | Email verification, password reset tokens (backend) | Review architecture, scope the AI module
2 | Mail + workspaces | Mailtrap/Nodemailer, workspace UI, invite modal | Workspace backend, roles logic, invite token generation | Begin data-schema design for agent read access
3 | Chat core  | Socket.io messaging, channels, DMs, chat UI | Message persistence API, online status logic | Agent groundwork, in parallel
4 | Chat extended | Threads, reactions, mentions, file upload UI | Thread reply backend, mention parsing, file storage backend | AI assistant Q&A prototype
5 | Issue tracker | Kanban UI, drag-and-drop | Ticket CRUD API, assignee/priority logic, comments | Continue agent integration
6 | Docs + notifications | Docs editor UI, notification feed UI | Nested docs backend, autosave endpoint, notification triggers | Agent testing against real tracker/docs data
7 | Time tracker + AI + search | Time tracker UI, timesheets, global search UI | Timer backend, timesheet aggregation | Finalize read-only Q&A agent, search indexing
8 | Testing & deployment | Deployment, bug fixes, integration testing | Unit tests, bugs on owned modules | Final agent testing, FYP documentation


<p> <strong>Sprint 3 (Chat) is the highest-risk module in the plan.</strong> A delay here triggers re-scoping of Sprint 7 first — time tracker is the first module cut if the schedule slips, not chat, not the agent.</p>
<h2>Stretch sprint (only if ahead of schedule)</h2>
<p><strong>Huddles</strong> — voice/video via WebRTC. Full-stack dev leads given the technical risk involved; explicitly not assigned to the trainee track.</p>
<h2>Why the trainee track looks different</h2>
<p>Every trainee task is backend/logic only — no UI, no visual/color-dependent work. That's not a limitation, it's a sequencing choice: database and API fundamentals first, UI judgment later. The trainee's modules were picked specifically to build those skills progressively across sprints, not just to fill a task list.</p>
<h2>Realistic timeline</h2>
<p>The 8-sprint math is <strong>~2 months of core development</strong>. Budgeting for part-time availability, the Chat module's flagged risk, cross-module integration testing, and FYP report/defense prep, a realistic end-to-end timeline is <strong>4–5 months</strong> from kickoff to a defensible submission.</p></body></html><!--EndFragment-->
</body>
</html>