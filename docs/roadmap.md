## Lintel Roadmap

**Stack:** React + CodeMirror 6 + Yjs · Node/Express · Hocuspocus (sync) · MongoDB or Postgres (decide in ADR-003)

**Modes:** Classroom · Interview · Friends/Project

**Out of scope for v1:** competitive-programming features, video/voice, mobile apps

### Stage A: Design (≈ 1-1.5 weeks)

**A1. Requirements** (2-3 days)

- [ ]  Final problem statement, with success criteria
- [ ]  Personas: teacher, student, interviewer, candidate, friend
- [ ]  User stories for v0.1-v0.2 with acceptance criteria
- [ ]  Non-goals list

**A2. High-level design** (3-4 days)

- [ ]  Component diagram (client, API, sync server, DB, later the runner)
- [ ]  Yjs + CodeMirror spike: two tabs syncing, then delete it
- [ ]  ADR-001 Sync approach
- [ ]  ADR-002 Editor
- [ ]  ADR-003 Database
- [ ]  ADR-004 Auth
- [ ]  ADR-005 Permission model (roles enforced on the server)
- [ ]  ADR-006 Code execution approach (provisional, revisit before v0.4)

**A3. Data and permissions** (2 days)

- [ ]  ER diagram: User, Room, Membership, File, Invite
- [ ]  Role × action permission table
- [ ]  Schema for v0.1-v0.3 only

### Stage B: Foundation

**v0.0 Walking skeleton** (≈ 1 week)

- [ ]  Repo, folder structure, lint/format, `.env.example`, README
- [ ]  CI (lint + tests on every push)
- [ ]  Frontend + API deployed, one DB read/write working end to end
- [ ]  Auto-deploy from `main`
- [ ]  Error tracking and an uptime check
- [ ]  Rollback steps written down

### Stage C: Core product

**v0.1 Realtime rooms** (≈ 2-3 weeks)

- [ ]  API spec for auth and rooms
- [ ]  Sign up / log in
- [ ]  Create room, share join link
- [ ]  Shared single-file editor with live sync
- [ ]  Presence: cursors and participant list
- [ ]  Reconnect handling
- [ ]  Smoke-test checklist, release `v0.1.0`

**v0.2 Roles and live permissions** (≈ 2 weeks)

- [ ]  WebSocket protocol spec: role-changed, kicked, rejected edit
- [ ]  Roles: host, editor, viewer
- [ ]  Host can grant and revoke edit access live
- [ ]  **Server rejects viewer edits** (tested, not just hidden in the UI)
- [ ]  Tests around permission edge cases
- [ ]  Release `v0.2.0`

**v0.3 Persistence** (≈ 1.5-2 weeks)

- [ ]  Save Yjs snapshots to the DB
- [ ]  Room list and reopen later
- [ ]  Rename, delete, basic file management
- [ ]  Backups configured and **restore tested**
- [ ]  Release `v0.3.0`

### Stage D: Execution

**v0.4 Run code** (≈ 2-3 weeks)

- [ ]  Sandbox design doc (isolation, time and memory limits, no network, queueing)
- [ ]  Confirm or revise ADR-006
- [ ]  Run 1-2 languages (e.g. JavaScript, Python)
- [ ]  Shared output panel visible to the room
- [ ]  Rate limiting and abuse protection
- [ ]  Release `v0.4.0`

### Stage E: Modes

**v0.5 Workspace modes** (≈ 1.5 weeks)

- [ ]  Mode chosen at room creation (Classroom / Interview / Friends)
- [ ]  Each mode applies default roles and permissions
- [ ]  Release `v0.5.0`

**v0.6 Mode-specific features** (≈ 2-3 weeks)

- [ ]  Classroom: raise hand, follow a student's cursor
- [ ]  Interview: private interviewer notes, session timer
- [ ]  Friends/Project: multi-file tree
- [ ]  Release `v0.6.0`

### Stage F: Beta and beyond

- [ ]  Get 5-10 real users (classmates, friends, a teacher or interviewer)
- [ ]  Collect feedback, then reorder the backlog
- [ ]  Security pass: input validation, rate limits, dependency audit, HTTPS, least-privilege credentials
- [ ]  Chat, more languages, session history, only if users ask

---

### Release checklist (repeat for every version)

- [ ]  Slice finished on a feature branch, PR opened against yourself, diff reviewed
- [ ]  CI green, merged to `main`
- [ ]  Deployed, then critical path smoke-tested (5-10 steps)
- [ ]  Git tag (`v0.x.0`) and `CHANGELOG.md` updated
- [ ]  Logs and errors watched for the first hour
- [ ]  15-minute retro: what shipped, what slowed me down, what to cut

### Per-slice rhythm

Before each version, in this order: **API/protocol spec → low-level notes for tricky flows → build → test → release.**

### Rough timeline

| Stage | Duration |
| --- | --- |
| A: Design | 1-1.5 weeks |
| B: v0.0 | 1 week |
| C: v0.1-v0.3 | 5.5-7 weeks |
| D: v0.4 | 2-3 weeks |
| E: v0.5-v0.6 | 3.5-4.5 weeks |
| **Total to a usable v0.6** | **≈ 13-17 weeks** |

If you're short on time, **v0.3 is a good first public demo**: realtime rooms, roles and saved work already showcase your differentiator, even before code execution exists.