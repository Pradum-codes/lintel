<img src="/public/lintel-logo-and-text.svg">

# lintel

> Built to build together.

Lintel is a cloud-based, real-time collaborative coding workspace. Join a room by link, edit code together, run it, and keep your work, while the host controls who can do what, live. No installation required.

**Status:** pre-alpha, under active development. See the [roadmap](docs/roadmap.md).

## Why lintel

Teachers, interviewers and groups of friends often juggle separate tools for editing, communication, execution and storage. Most collaborative editors treat every participant the same. Lintel adds **dynamic role-based access**, so a host can run a session where some people watch, some edit on request, and some have full control.

## Workspace modes

| Mode | Typical roles | Typical use |
|---|---|---|
| Classroom | Teacher (host), students | Teacher grants and revokes edit access |
| Interview | Interviewer (host), candidate | Candidate edits, interviewer observes |
| Friends / Project | Everyone edits | Shared, persistent project workspace |

## Features

Planned, tracked by version in the [roadmap](docs/roadmap.md):

- [ ] Real-time shared editor with live cursors and presence
- [ ] Roles (host / editor / viewer) with live grant and revoke, enforced on the server
- [ ] Cloud persistence for rooms and files
- [ ] Sandboxed code execution with a shared output panel
- [ ] Workspace modes: Classroom, Interview, Friends / Project

## Tech stack

| Layer | Choice |
|---|---|
| Client | React, CodeMirror 6 |
| Real-time sync | Yjs (CRDT), Hocuspocus |
| Server | Node.js, Express |
| Database | MongoDB or PostgreSQL (see [ADR-003](docs/adr/)) |
| CI/CD | GitHub Actions |

## Project structure

```
lintel/
├── client/     # React + CodeMirror front end
├── server/     # Node/Express API and sync server
├── docs/       # requirements, ADRs, API specs, roadmap, design system
└── .github/    # CI workflow, PR template
```

## Getting started

### Prerequisites

- Node.js 20 or later
- npm
- A running database (MongoDB or PostgreSQL, depending on ADR-003)

### Setup

```bash
git clone https://github.com/<your-username>/lintel.git
cd lintel

# install dependencies
cd client && npm install
cd ../server && npm install
cd ..

# configure environment
cp .env.example server/.env
# then edit server/.env with your values
```

### Run locally

```bash
# terminal 1: server
cd server && npm run dev

# terminal 2: client
cd client && npm run dev
```

The client runs at `http://localhost:5173` and the server at `http://localhost:4000` (adjust to match your config).

### Test and lint

```bash
cd server && npm test && npm run lint
cd client && npm test && npm run lint
```

## Documentation

- [Roadmap](docs/roadmap.md)
- [Requirements](docs/requirements.md)
- [Architecture](docs/architecture.md)
- [Architecture decision records](docs/adr/)
- [Design system](docs/design.md)
- [Changelog](CHANGELOG.md)

## Contributing

Contributions are welcome once the core is in place. Please read [CONTRIBUTING.md](CONTRIBUTING.md) first.

In short:

- Branch from `main` using `type/issue-number-description`, for example `feat/12-create-room`.
- Use [Conventional Commits](https://www.conventionalcommits.org/) for commit messages.
- Open a pull request linked to an issue; CI must pass before merging.

## Versioning

Lintel follows [Semantic Versioning](https://semver.org/). Releases are tagged on `main` (`v0.1.0`, `v0.2.0`, ...) and listed in the [changelog](CHANGELOG.md).
