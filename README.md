# purchasing-portal

purchasing-portal is a full-stack web app for purchase intake and sign-off. Staff raise purchase requests, configurable approval flows route them, every state change lands in an audit trail, and a reporting dashboard summarises the results.

## How the code is organised

```
purchasing-portal/
├── backend/          Python + FastAPI + Strawberry GraphQL + SQLAlchemy
├── frontend/         React + TypeScript + Apollo Client + Recharts
├── e2e/              Playwright end-to-end tests
├── docker-compose.yml
└── .github/workflows/ci.yml
```

The directory shown above keeps its original name; only the repository name changed.

- **Server side:** FastAPI, Strawberry GraphQL, async SQLAlchemy, PostgreSQL, JWT authentication and Alembic migrations.
- **Browser side:** React 18, TypeScript, Apollo Client, React Router and Recharts.

## Getting it running

### What you need

- Docker together with Docker Compose
- Python 3.12 or later
- Node.js 24

### Setup in one command

```bash
bash setup.sh
```

Afterwards bring the services up:

```bash
# Terminal 1 - Backend
export DATABASE_URL=postgresql+asyncpg://purchasing:purchasing@localhost:5433/purchasing
export DATABASE_URL_SYNC=postgresql://purchasing:purchasing@localhost:5433/purchasing
cd backend && python -m alembic upgrade head && uvicorn app.main:app --reload --port 8000

# Terminal 2 - Frontend
cd frontend && npm run dev
```

Then browse to **http://localhost:3000**.

### Everything inside Docker

```bash
docker compose up --build
```

Again, the UI is at **http://localhost:3000**.

### Accounts for trying it out

| Role | Password | Account email |
|------|----------|---------------|
| Admin | admin123 | admin@acme.com |
| Approver | approver123 | approver@acme.com |
| Approver, VP | approver123 | approver2@acme.com |
| Requester | requester123 | requester@acme.com |

## What it does

### Purchase requests

- Requests can be created, edited and submitted.
- Each request moves through a lifecycle: Draft, then Submitted, then Pending Approval, then Approved or Rejected.
- The list can be filtered and searched by status or category.

### Approvals

- Routing follows rules, and the policies behind those rules are configurable.
- Policies can key off amount thresholds or categories.
- Approval chains may have several steps.
- Approvers get an inbox where they approve or reject and can leave comments.
- When no policy matches, the request is approved automatically.

### Audit trail

- Every state change is written to an audit log.
- Each request has its own audit timeline.
- Entries record who did what, and when.

### Reports

- Cycle time for each status step.
- A pie chart of requests per category.
- Spend split by category.
- A bottleneck view showing pending items per approver.

### Administration

- Approval policies can be created, edited and removed.
- Rules are configurable (amount thresholds, category matching).
- Approvers are assigned and given a priority.

### Security

- Authentication uses JWTs.
- Access is controlled by role (RBAC).
- Organisations are separated as tenants.
- API endpoints are protected.

## Entities

```
Organization
├── User (role: admin | approver | requester)
├── ApprovalPolicy
│   └── PolicyRule (field, operator, value)
└── PurchaseRequest
    ├── ApprovalStep
    │   └── ApprovalDecision
    └── AuditLog
```

## GraphQL API

`/graphql` serves the API and includes an interactive playground.

### Main queries

- `purchaseRequests`: a paginated, filterable list
- `purchaseRequest(id)`: one request together with its approval steps
- `approvalInbox`: approvals waiting on the signed-in user
- `approvalPolicies`: every policy of the organisation
- `auditLogs`: the audit trail, paginated
- `cycleTimeReport`, `categoryReport`, `bottleneckReport`: analytics

### Main mutations

- `login`: authenticate and receive a JWT
- `createPurchaseRequest` / `updatePurchaseRequest`: create and edit
- `submitRequest`: send for approval, which triggers routing
- `approveStep` / `rejectStep`: approve or reject a step
- `createApprovalPolicy` / `updateApprovalPolicy`: policy management for admins

## Tests

### Backend unit tests

```bash
cd backend && python -m pytest tests/ -v
```

### PostgreSQL transaction proof

```bash
cd backend
export TEST_DATABASE_URL=postgresql+asyncpg://purchasing_test:purchasing_test@localhost:5432/purchasing_test
python scripts/prove_postgres.py
```

The proof applies migrations and runs genuine row-lock races inside disposable schemas. Without `TEST_DATABASE_URL` the ordinary suite skips those cases, whereas the proof script needs a PostgreSQL database it can reach. The mutation contract, the limits of the evidence and the upgrade steps for an existing database are covered in [the proof and migration guide](docs/postgres-proof.md).

On the frontend the toolchain is now Vite 8 and Vitest 5, with React Router 7.18, running on Node 24. If you change bundler configuration, consult the [Vite migration guide](https://vite.dev/guide/migration.html). React 18 and the existing `react-router-dom` imports keep working after the move to Router 7; that re-export compatibility is documented in the [official v7 package reference](https://api.reactrouter.com/v7/modules/react-router-dom.html). To reproduce the lockfile, use `npm ci`.

### Frontend component tests

```bash
cd frontend && npm test
```

### End-to-end tests

```bash
cd e2e && npm install && npx playwright install chromium
npx playwright test
```

The end-to-end test walks the whole flow: log in, create a request, submit it, approve it, then check the status and the audit log.

## Continuous integration

The GitHub Actions workflow in `.github/workflows/ci.yml` performs three jobs:

1. Backend tests with pytest.
2. A frontend build plus the Vitest tests.
3. Playwright end-to-end tests against a running Postgres instance.

## Screens

1. **Login**: sign in with the demo credentials.
2. **Request List**: a table of all purchase requests that can be filtered.
3. **Create Request**: a form for a new request, which can optionally be submitted right away.
4. **Request Detail**: full details, the approval timeline and the audit trail.
5. **Approver Inbox**: approvals that are pending, with actions to approve or reject.
6. **Policy Editor**: admin-only management of approval policies with a rule builder.
7. **Reports**: a dashboard covering cycle time, category breakdown and bottlenecks.
