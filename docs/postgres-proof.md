# Proving the workflow on PostgreSQL

Run the proof against a PostgreSQL 16 database you can throw away, with Python 3.12 and
the backend requirements as pinned. The role must be allowed to create schemas.
Every test migrates a schema with a random name and afterwards drops that schema and nothing else.
Each case about locks and migrations runs on PostgreSQL. If the database
URL is absent, invalid or cannot be reached, the script fails.

```sh
cd backend
python -m pip install -r requirements.txt
export TEST_DATABASE_URL=postgresql+asyncpg://purchasing_test:purchasing_test@localhost:5432/purchasing_test
python scripts/prove_postgres.py
```

In PowerShell, use `$env:TEST_DATABASE_URL = 'postgresql+asyncpg://...'` in place of
`export`. Before the proof runs, the script prints the version of the server.

What the tests check: decisions made twice, sibling approvals at the same moment, submit
operations that compete, and cancelling while an approval is under way. Each holds a real lock on a parent row
and waits until `pg_stat_activity` shows the competing backend waiting on that lock before
letting go. By then the competing session has loaded a snapshot of the ORM that is pending;
that catches locking implementations which do not refresh state they cached. The final
assertions run in their own session and look at the committed decisions, status, steps
and counts of audit rows.

The proof also forces a failure after real SQL has been flushed by routing, and verifies
that audit rows, steps and status all roll back as one; then the session is used again for
a mutation that succeeds. Further cases cover ownership, validation of approvers across
organizations, validation of money, the error codes of GraphQL over HTTP, constraints in the database itself,
comparing schema with models, and a downgrade followed by a rebuild of the schema backed by enums.

## The contract of mutations

Every mutation field of GraphQL commits a transaction of its own. When one fails, that
field is rolled back, while a field earlier in the same operation that succeeded stays committed.
The GraphQL types returned, and the Float fields for amounts, stay compatible with the
current frontend. An amount of a purchase must be positive and finite, fit in Numeric(12,2),
and have no more than two decimal places; inputs that are invalid are refused before anything is written.

Editing, submitting or cancelling a request is allowed for the requester, or for an admin of
that organization. Decisions need the approver assigned (or an admin) in the organization of the
request, as well as a request and a step that are pending. Cancelling skips the steps that are
pending. Policies need approvers or admins from the same organization and rules that are supported.
Mandatory request fields and the values of policy rules are trimmed before they are stored;
string rules that already exist with padding still match after trimming.
Changes made at the same time are serialised on the parent request under READ COMMITTED in PostgreSQL;
different requests can go ahead independently. Policies that match create pending
steps in order of priority; once every step approves, the request is approved.

Failures that are expected carry `errors[].extensions.code`: `UNAUTHENTICATED`,
`FORBIDDEN`, `NOT_FOUND`, `BAD_USER_INPUT` or `CONFLICT`. Errors from GraphQL's own validation of syntax and types
behave the way standard GraphQL does. Exceptions nobody expected roll back as well.

## Migrations

Creating the schema is versioned: `0001` holds the original tables and the enums of
PostgreSQL; `0002` adds a single decision per step, a single step order per request, and bounds on money that are finite
and positive. Run `python -m alembic upgrade head` before you start
the app or run `python -m app.seed`. Neither startup nor seeding calls
`metadata.create_all` any more. Startup in Docker, the setup and CI all run migrations explicitly.

If a database was created earlier through the old `create_all` path, back it up and
check that its schema matches revision `0001` before you stamp it:
`python -m alembic stamp 0001`, followed by `python -m alembic upgrade head`. The two database
URLs have to point at one and the same database. Look first for step decisions or orders that are duplicated and for
historical amounts that are invalid. Revision `0002` is meant to fail when data is invalid,
and it neither deletes decisions nor rewrites past purchases.

This proof is evidence produced by tests on data that can be thrown away. It does not show
capacity in production, latency, or how things behave under other levels of transaction isolation.
