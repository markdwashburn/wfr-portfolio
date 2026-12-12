# Walking For Rochester: volunteer engineering work

[Walking For Rochester](https://walkingforrochester.org) is a Rochester, NY nonprofit whose
volunteers walk the city and pick up litter, logging their walks in the organization's
mobile apps.

I'm the organization's volunteer CTO. Since November 2026 I've been taking its technical
side (a PHP API behind iOS and Android apps, the server it runs on, and the team's
documentation) from working but undocumented to something a rotating group of volunteers
can change safely.

The code lives in the organization's private repositories, so this repo describes the
work instead of showing it. It names no servers, versions, accounts or open issues, by
design.

## What I did

| Area | Summary |
| --- | --- |
| [Backend API](backend-api.md) | Put a legacy PHP API under test without changing its behavior: a Docker copy of production, an isolated test harness, a contract check that compares every change against `main` (the reviewed branch production is deployed from), then security fixes and a password-hashing migration on top. |
| [Operations](operations.md) | Read-only inventory scripts for the server and the cloud account, and a deploy process that doesn't depend on one person. |
| [Documentation and planning](documentation-and-planning.md) | Set up the team's docs site on GitBook and wrote its content: reference pages for both apps and the API, a ranked issue list, history pages, and a review flow for every change. |
| [AI-assisted workflow](ai-assisted-workflow.md) | How I use Claude Code for this work, with guardrails that keep secrets and server details out of anything published. |

## Skills shown

- PHP, SQL, Bash; PHPUnit; Docker and Docker Compose
- Characterization (contract) testing of legacy code; test isolation
- Application security: password storage, input validation, authentication checks
- Semantic Versioning, Keep a Changelog, pull-request workflow with linear history
- Linux server operations; read-only auditing; deploy design
- Technical writing for mixed technical and non-technical volunteers
- Prioritization and tracking with GitHub Projects
