# WorkSphere

**[Open the live website](https://worksphere-mnc.vercel.app/)** · [Watch the demo](https://youtu.be/CDXc0z5f8kI) · [View the presentation](docs/artifacts/WorkSphere_Final_Presentation.pdf) · [My contributions](#my-contributions)

WorkSphere connects project delivery, staffing, leave and IT support in one web application. Each of its nine roles sees a different part of the same work. Employees track assignments, managers coordinate deadlines and capacity, and clients review deliverables in a separate portal.

This repository contains the complete [team submission](https://github.com/khanjanshah2006/Workflow-Management-For-MNC/tree/489aa63a871ae3b3dad5d0389c97a800982d43d2) and its commit history. The live link opens the team's deployment. If you don't have an account, watch the recorded demo or [run the project locally](#run-a-local-demo).

## How a project moves through WorkSphere

Imagine a team building a new checkout page for a client.

1. **Form the team.** HR creates employee profiles, places people in departments and designates team leads. A project manager creates the project, sets milestones and assigns staff.
2. **Plan the work.** A team lead checks workload and assigns the checkout task with a priority and deadline. The employee updates progress, flags blockers and discusses implementation in the task thread.
3. **Handle a scheduling conflict.** The employee requests leave during the milestone. Reviewers can see overlapping tasks, check leave entitlement and arrange coverage. The decision triggers notifications and an audit entry.
4. **Review the submission.** The employee submits work for review. The reviewer can accept it or request changes with feedback. The employee can revise and resubmit.
5. **Deliver to the client.** The client reviews the published deliverable in the client portal and can sign off or request changes. Managers track milestones and project status, while executives monitor risks across projects.

## Features by role

| Role | What the user can do |
| --- | --- |
| Employee | Manage assigned tasks, submit work, propose skill updates, request leave and raise support tickets. |
| Team Lead | View rosters and workload, assign or reallocate tasks, review submissions and decide team leave requests. |
| Project Manager | Staff projects, plan milestones, monitor deadlines and risks, and coordinate client deliverables. |
| HR Manager | Maintain employee records, departments, teams, leave types, regional policies and entitlements. |
| Client | Review their own projects and deliverables, sign off or send feedback. |
| MNC Executive | Review organization-wide dashboards and export PDF reports. |
| IT Support | Triage incoming tickets, assign owners, record troubleshooting notes and resolve issues. |
| Administrator | Manage accounts, roles, temporary access, system parameters and searchable audit records. |
| System Administrator | Monitor service health, backup status, anomaly alerts and escalated tickets. |

## Architecture and deployment

```mermaid
flowchart LR
    A[Browser] -->|HTTPS| B[Vercel · React]
    B -->|API requests| C[Render · FastAPI]
    C -->|SQLAlchemy| D[(Supabase · PostgreSQL)]
```

| Component | How it works |
| --- | --- |
| [Frontend](frontend/src/) | React 19 and React Router display role-specific pages. TanStack Query fetches and caches API data. Vite builds the app. |
| [Backend](backend/app/features/) | Python 3.12 and FastAPI route requests. Pydantic validates inputs, services apply business rules, and SQLAlchemy reads and writes records. |
| [Data model](backend/app/models/) | PostgreSQL stores relationships between employees, teams, assignments and decisions. [Alembic](backend/alembic/) manages schema changes. SQLite supports local demos. |
| [Authentication](backend/app/features/auth/) | bcrypt protects passwords. JWT access tokens and refresh cookies maintain sessions. Admin accounts use TOTP multi-factor authentication in production. |
| [Notifications](backend/app/features/notifications/) | Assignments, comments, reviews, leave decisions and escalations generate in-app updates. |
| [Operations](docs/reference/deployment.md) | The team deployment includes scheduled checks, encrypted backups and an [API health endpoint](https://worksphere-api-ku9x.onrender.com/health). This copy retains pull request CI with the two production schedules disabled. |

The API checks both roles and relationships. For example, a team lead can review requests from their own team, while HR has a wider queue. The first request may take longer when the hosted API wakes from inactivity.

## Follow a leave approval through the code

```mermaid
flowchart LR
    A[React review page] -->|PUT approve| B[FastAPI router]
    B --> C[Review service]
    C --> D[Repository]
    D -->|Lock request| E[(PostgreSQL)]
    C --> F[Decision, audit and notifications]
    F --> E
```

Suppose HR and a team lead both open the same pending request. The [router](backend/app/features/leave/review_router.py) passes the signed-in account to the [review service](backend/app/features/leave/review_service.py). The [repository](backend/app/features/leave/repository.py) requests a row lock. On PostgreSQL the second reviewer waits, then sees the committed status and receives an already-processed error. SQLite is useful for a local demo but cannot demonstrate this row lock.

## My contributions

I'm [Dhruv Patel](https://github.com/DhruvPatel142). My work focused on backend workflows, access control and testing. These seven merged pull requests show the implementation and review history in the original team repository.

| Pull request | What I implemented | Evidence |
| --- | --- | --- |
| [#57 · Team roster](https://github.com/khanjanshah2006/Workflow-Management-For-MNC/pull/57) | Added scoped roster queries and the initial team task endpoint. | [Roster tests](backend/tests/test_team_members.py) |
| [#58 · Project status](https://github.com/khanjanshah2006/Workflow-Management-For-MNC/pull/58) | Defined valid lifecycle transitions and restricted status changes to authorized reviewers. | [Status tests](backend/tests/test_project_status.py) |
| [#87 · Task comments](https://github.com/khanjanshah2006/Workflow-Management-For-MNC/pull/87) | Added chronological threads, author snapshots, access checks and participant notifications. | [Comment service](backend/app/features/tasks/comments.py) |
| [#130 · Leave review](https://github.com/khanjanshah2006/Workflow-Management-For-MNC/pull/130) | Built the review queue, approval and rejection rules, quota rechecks and audit records. | [Decision tests](backend/tests/test_leave_decisions.py) |
| [#154 · Department teams](https://github.com/khanjanshah2006/Workflow-Management-For-MNC/pull/154) | Automated lead promotion and demotion while preserving the role for people who still lead other active teams. | [Team tests](backend/tests/test_department_teams.py) |
| [#196 · Security and API fixes](https://github.com/khanjanshah2006/Workflow-Management-For-MNC/pull/196) | Addressed access-control findings, connected team task queries to actual assignments and added deliverable retrieval. | [Audit report](docs/testing/live-security-audit.md) |
| [#204 · System testing fixes](https://github.com/khanjanshah2006/Workflow-Management-For-MNC/pull/204) | Corrected configuration validation, milestone controls and project team member removal across the API and UI. | [Changes](https://github.com/khanjanshah2006/Workflow-Management-For-MNC/pull/204/files) |

I also contributed to [non-functional testing](docs/testing/nfr/) covering performance, security and usability.

## Run a local demo

Use Python 3.12, Node.js 24 and Bash. Start each terminal at the repository root. The local seed resets demo records, so use a dedicated SQLite file.

**Terminal 1 · FastAPI and SQLAlchemy**

```bash
cd backend
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt -r requirements-dev.txt
export DATABASE_URL=sqlite:///wms_dev.db
read -rsp "Choose a local demo password: " SEED_PASSWORD
export SEED_PASSWORD
python scripts/seed_rich_demo.py
python -m uvicorn app.main:app --reload --port 8000
```

**Terminal 2 · React and Vite**

```bash
cd frontend
npm ci
npm run dev -- --port 5173
```

Open [localhost:5173](http://localhost:5173) and sign in as `hr@company.com` with your local demo password. Open the leave queue, inspect a pending request and compare the review options with the team lead view using `john.teamlead@company.com`.

## Verification

Run `TESTING=1 python -m pytest -q` from the backend with the virtual environment active. Run `npm test` and `npm run build` from the frontend. [Browser tests](frontend/e2e/) cover user interactions. The [testing reports](docs/testing/) describe earlier team runs.

## Project documentation

[Requirements and user stories](docs/requirements/) · [System design](docs/design/) · [Database diagrams](docs/reference/database/) · [Postman collection](docs/reference/postman/) · [Documentation index](docs/README.md)
