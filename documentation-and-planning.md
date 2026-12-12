# Documentation and planning

The organization's technical knowledge was spread across people, chat threads and the
code itself. I started a documentation site that a new volunteer can read instead, and
a planning process around it.

The site runs on [GitBook](https://www.gitbook.com/), a hosted documentation platform.
I set it up for the organization, arranged GitBook's nonprofit pricing, and wrote the
content, with help from Claude Code (see [AI-assisted workflow](ai-assisted-workflow.md)).

Today, a new volunteer can learn how the apps, the API and the server work from one site,
and every known issue has a priority and a place in the plan.

## Reference documentation

- **App references:** screen-by-screen descriptions of both the iOS and Android apps
  (login, sign-up, logging a walk, leaderboard, news feed, profile, theme, shared
  components), written from the code, plus a page on where the two apps differ.
- **API reference:** the endpoints the apps use, the Docker setup and the automated
  tests.
- **Production server:** a dated snapshot drawn from the inventory scripts, with a page
  on the scripts themselves.
- **History pages:** reference pages show current status only; what changed and when
  lives on separate history pages, so readers don't wade through old states.
- **Team procedures:** build and deploy (documented with the API code), and a references
  page that points to the official docs for every tool the team uses.

## Issue tracking and prioritization

- A single ranked list of known issues with a priority scheme (P0 to P3) and stable
  numbers that are never reused.
- Issues are mirrored in a GitHub Project, each linked back to its row, so status lives
  in one place and planning in another.
- Fixes are grouped by whether they can ship in the current API or need the next
  version, following the contract policy in [Backend API](backend-api.md).

## How changes get reviewed

- Every docs edit goes through a change request that a person reviews before it goes
  live.
- Docs describe what's deployed only. Docs for unmerged work stay as drafts until the
  pull request merges.
- Every pull request lists the pages it makes stale, so code and docs don't drift.
- What isn't safe to publish (credentials, server weaknesses, personal details) stays in
  private notes, even though the docs site itself isn't public.
