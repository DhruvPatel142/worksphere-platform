# WorkSphere | Workforce & project management

A manager approving time off needs to know which tasks overlap, who can cover the work, and who needs to hear about the decision. WorkSphere brings leave, project staffing and task discussions into one role-based application.

[Watch the team demo](https://youtu.be/CDXc0z5f8kI) · [Presentation](docs/artifacts/WorkSphere_Final_Presentation.pdf) · [Design](docs/design/) · [Test reports](docs/testing/)

## My contributions

I’m [Dhruv Patel](https://github.com/DhruvPatel142). This is my independent portfolio copy of our [team project](https://github.com/khanjanshah2006/Workflow-Management-For-MNC), based on [the submitted version](https://github.com/khanjanshah2006/Workflow-Management-For-MNC/tree/489aa63a871ae3b3dad5d0389c97a800982d43d2). The original authors and commit history are preserved. The links below point to changes I authored in the team repository.

| Area | Engineering decision | Evidence |
| --- | --- | --- |
| Leave reviews | Scope the queue by reviewer, recheck quota at decision time and lock the request to handle competing decisions. | [Implementation](https://github.com/khanjanshah2006/Workflow-Management-For-MNC/commit/f6d39abdeaa557d75382f528a057ef009c7ab576) · [Tests](backend/tests/test_leave_decisions.py) |
| Department teams | Promote a new lead and check for other active teams before demoting the previous lead. Audit both role changes. | [Role logic](https://github.com/khanjanshah2006/Workflow-Management-For-MNC/commit/8a1675bf23d961cd63ccfa6367b6db48dc2ff397) · [Tests](backend/tests/test_department_teams.py) |
| Team workloads | Restrict roster access by team and replace the original empty task response with assigned work. | [Task query](https://github.com/khanjanshah2006/Workflow-Management-For-MNC/commit/219ccc4a6d4926bd7abb6fc8a03d05c0bd96662c) · [Roster tests](backend/tests/test_team_members.py) |
| Task discussions | Check project access, preserve author details and route notifications to participants. | [Comment service](https://github.com/khanjanshah2006/Workflow-Management-For-MNC/commit/642a92abc1d284b2a164e6b7c5beafb2e48e8ccb) · [Tests](backend/tests/test_task_comments.py) |
| Project lifecycle | Centralize allowed status transitions so invalid changes can be rejected consistently. | [Transition rules](https://github.com/khanjanshah2006/Workflow-Management-For-MNC/commit/35a8e1e4e1094d2d847e1bbbb445a63cb8e695e7) · [Tests](backend/tests/test_project_status.py) |
| System testing | Address validation and team removal defects across the API and project screens. | [Backend](https://github.com/khanjanshah2006/Workflow-Management-For-MNC/commit/15bfd1ce79899f956f91784123544ca3e5ec099e) · [Frontend](https://github.com/khanjanshah2006/Workflow-Management-For-MNC/commit/f80569b87d55ae1cbdadcc5bd3b8e6f887ddd818) |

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

## Deployment context

The team deployed React on Vercel, FastAPI on Render and PostgreSQL on Supabase. The [deployment guide](docs/reference/deployment.md) describes that environment. This copy retains pull request CI and disables the original scheduled jobs and database backup workflows.
