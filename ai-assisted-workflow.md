# AI-assisted workflow

I do much of this work with [Claude Code](https://claude.com/claude-code). On a
volunteer team with a production server and real users' data, what matters is the
guardrails around it. I built those guardrails as tools, in my own repos.

Today, Claude Code writes about 90% of the docs pages and 99% of the pull requests, and I
review every one before it's published. The guardrails have stopped changes, deletions
and GitHub pushes that needed my approval, and kept confidential data from being saved
where it shouldn't be.

## My Claude Code configuration (claude-code-dotfiles)

The instructions, settings, hooks, rules and skills that decide how Claude Code behaves
on my machine are kept in version control, so every change is a reviewed diff, not an
edit made in place.

Design points:

- **The sandbox is the boundary.** Commands run in an OS-level sandbox with no access to
  SSH keys, cloud credentials or `.env` files, and limited network access. Anything
  outward-facing or hard to undo (pushes, GitHub actions, installs, publishing) is handed
  to me as a command I run myself.
- **Claude can't edit its own configuration.** Settings, instructions, hooks and tools are
  write-protected from the agent; changes are drafted in the repo and applied by me.
- **Path guards.** Every repo's `.claude` folder and git hooks/config are write-protected,
  so a command can't plant a hook or project setting; a session-start hook reports any
  repo that's missing its guards.
- **Sources first.** Before assuming how code or a tool behaves, the agent reads the
  code, then the project's docs, then the tool's official docs, and says when they
  disagree.
- **Small, current memory and context.** Memory holds dated state with the command that
  re-checks it; doc links load only when a matching file is opened.
- **A maintenance routine.** A skill covers making changes, a periodic cleanup review,
  a privacy review before publishing, and a smoke test after each Claude Code update.

How it's published: it's split into two [chezmoi](https://www.chezmoi.io/) sources. The
public one holds generic templates, design notes and an example with dummy data. A
private one holds the personal details (names, projects, paths, which repos are
guarded) that fill the templates at install time. Every public change gets a leak
check and a privacy review first.

## gitbook-tools (private)

`gb` is a thin wrapper around GitBook's own CLI that lets Claude Code send page edits
from local files into a GitBook change request; people then review, edit and merge in
the GitBook app.

Why I built it: GitBook's MCP connector can't send a file, so the agent had to retype a
whole page for every edit, which was slow, expensive and error-prone on long pages. With
`gb`, only the changed lines pass through the agent. Design points:

- Edits always go into a change request, never straight to the live site.
- Uploads name the revision they were based on, so if anyone else edited the change
  request in the meantime, GitBook rejects the upload and nothing is half-applied.
- Each page is read back after upload and checked for lost links.
- It runs outside the sandbox (it needs an API token), so it's installed where the
  agent can't modify it, and every call needs my approval. Its working files are
  handled without following symlinks, so a sandboxed command can't redirect them.

Its README also records GitBook quirks I found the hard way (link anchors with dots
dropped on import, headings demoted by a normalize option, markdown normalization that
makes byte comparisons useless).

Why it's private: it's built for one setup (our docs space and my machine's sandbox),
not packaged for anyone else; its history and examples refer to the organization's
private docs; and it documents exactly how the tool sits outside my sandbox and which
paths are protected, which is a map of my machine's defenses I'd rather not publish.

## Public repos from this work

- [claude-code-dotfiles](https://github.com/markdwashburn/claude-code-dotfiles): my Claude
  Code configuration, as a reusable example.
- [rclone-mirror](https://github.com/markdwashburn/rclone-mirror): a read-only local
  mirror of Google Drive, with a setup guide. Google has no Drive client for Linux, and I
  wanted Claude Code to read Drive files without a second, editable copy that drifts
  from Drive. The mirror is one-way, so Drive stays the only place files change. It also
  serves as an offline backup, and a filter keeps folders with private information off
  the disk entirely, so the assistant can't read or send them.
