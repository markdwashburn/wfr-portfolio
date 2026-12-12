# Backend API

The mobile apps talk to a PHP API that grew over several years of volunteer work. It had
no tests, no local copy to try changes on, and no record of what clients depend on, so
any fix risked breaking the apps in the field. Its users can't be asked to update quickly.

Today, every change to the API passes the test harness and the contract check before it
merges, and the security fixes, including the password migration, are live in production.

## 1. A local copy of production

- A Docker image and Compose stack that match the production web server and PHP, with a
  throwaway database built from the real schema plus sample data, and a mail catcher so
  no test ever sends real email.
- A smoke test that checks the wiring: settings reach PHP, the database is seeded, mail
  is caught, uploads are stored, the code is read-only to the web server, and only the
  app's own files are served.
- An environment flag that keeps production on exactly the settings it has always used,
  while test and future-container modes read settings from the environment and refuse
  to start if anything required is missing.

## 2. An isolated test harness

- PHPUnit tests that run only inside Docker, on a network with no internet route and
  nothing published to the host. A guard checks the isolation before the first request.
- Production runs two different PHP versions (web requests and scheduled jobs). The
  harness has both, configured from a fresh server inventory, and the build fails if
  they drift. Code that only the scheduled job runs is tested on that job's PHP, started
  the same way the scheduler starts it.
- One entry point (`run.sh`) for build, unit, integration, compare and a full CI run.
  Every run cleans up after itself: no leftover containers, volumes or temp files.

## 3. A contract check

The API's real contract is whatever the apps already rely on, so I made that executable:

- A characterization suite (tests that record what the code does today) sends the same
  requests to two copies of the API, the reviewed `main` branch and the version being
  changed, and compares HTTP responses, database contents, captured email and stored
  files.
- The default mode allows additions (a new field, a new column) and fails on anything
  removed or changed. A strict mode requires identical results for refactors.
- When a security fix has to change behavior no working app depends on, the test case
  records the intended result and the reason, so the exception is reviewed and then
  protects the fix once merged.
- Policy: changes that a working app would notice go into a new API version, never the
  current one.

## 4. Security work

With the safety net in place, I ran a security review and shipped fixes as patch
releases, each one passing the contract check:

- **Password storage:** moved to Argon2id, a password-hashing method designed to be
  slow to crack. Existing accounts are upgraded at their next login, a one-time script
  protects accounts that never log in again, and the rollback was rehearsed in the
  harness before deploy.
- **Account-enumeration resistance:** a failed login takes the same time whether or not
  the account exists.
- **Authentication checks, input validation and exact matching** on endpoints that
  needed them; signature verification with constant-time comparison for a third-party
  callback.
- **CSV injection protection** in staff reports, so data that looks like a spreadsheet
  formula can't run when staff open an exported report.
- **Attack-surface reduction:** removed unused legacy scripts, and kept development
  files off the production server.

## 5. Releases

- Semantic Versioning, with the HTTP API defined as the public interface, and a table
  that says which number each kind of change bumps.
- A Keep a Changelog file, a `VERSION` file, annotated tags, and release steps with
  checks that the tag, the file and the changelog agree.
- Every change goes through a feature branch and a reviewed pull request, squash-merged
  onto a linear `main`. Tests run locally, since the organization doesn't pay for CI.
