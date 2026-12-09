# Git for Designers

A [Claude Skill](https://www.anthropic.com/news/skills) that teaches Git and GitHub to product/UX designers with no assumed technical background — built for use in Claude Code, Claude Chat, and Claude Voice Mode.

It runs as a guided, conversational course:

- **Phase 0 — Orientation.** Pick a starting level (we nudge toward "start from zero" either way — see [SKILL.md](SKILL.md)).
- **Phase 1 — Git fundamentals.** The core concepts (version control, repos, commits, branches, merging, conflicts, remotes), one at a time, each with a short explanation and a question to help it stick. See [fundamentals.md](fundamentals.md).
- **Phase 2 — GitHub in practice.** The day-to-day tool designers actually touch: PRs, code review, issues, forks vs. branches, working with engineers. See [github.md](github.md).
- **Phase 3 — Capstone (optional).** Build and ship real changes to a small Minesweeper React app — branching, committing, opening PRs, and resolving a real merge conflict. Needs a real coding environment (e.g. Claude Code). See [project.md](project.md).
- A takeaway [cheatsheet.md](cheatsheet.md) wraps it up.

## Install

**Claude Code:** drop this folder into `~/.claude/skills/`.

**Claude Chat / Voice Mode:** zip this folder and upload it under Settings → Capabilities → Skills.

Then just ask Claude to teach you Git, or invoke `/git-for-designers`.
