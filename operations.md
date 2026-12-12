# Operations

A volunteer keeps the production server updated and configured, but neither the
server's setup nor the cloud account was thoroughly documented. I wrote read-only
scripts to record both, and a deploy process that doesn't depend on one person.

## Read-only inventory scripts

Two Bash scripts document the server and the cloud account without risking anything:

- **Server inventory:** OS, web server, PHP (each version that runs the app's code),
  database, scheduled jobs, TLS certificates, mail, firewall and package versions, plus
  checks for known issues and evidence of unused software.
- **Cloud inventory:** run from a laptop with the provider's CLI. VM settings and 30-day
  usage, disks, network rules, DNS and mail records, backups, security and cost
  advisories, policies, role assignments, the activity log and costs.

Safety design:

- Strictly read-only: no service started, stopped or reloaded, no file, package or
  database changed. Runs at the lowest CPU and disk priority.
- Passwords, keys and database names are masked in the output. The output file is
  readable only by the person who ran it, and `.gitignore` blocks it from every repo.
- Each script is checked with `bash -n` and ShellCheck. Changes go through pull
  requests, and every finding was reviewed in a code review.

The inventories are now the written record of the setup: the test harness's PHP
settings, the Docker image, and the priorities in the issue list all come from them.

## Deploy process

I designed and documented a deploy process that doesn't depend on one person:

- Deployers use their own accounts and GitHub keys (SSH agent forwarding, so keys never
  sit on the server). A shared group gives them write access, and the web server can
  read the code but not change it.
- A sparse checkout means only runtime code reaches the web folder. Web-server rules
  block development folders as a backstop.
- A deploy is a reviewed fast-forward pull, with checks before and after. Undo means
  reverting on GitHub and deploying again; nobody edits code on the server.
- A post-deploy checklist covers docs, tags and follow-ups after every release.
