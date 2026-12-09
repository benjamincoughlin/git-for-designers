# Phase 2 — GitHub in Practice

Teach these concepts in order, same loop as Phase 1: explain, ask, wait, respond warmly using the "listen for" note as a guide (not a score), move on. This phase is deliberately practical — favor the GitHub web UI and GitHub Desktop over terminal commands, since this audience will rarely open one. Frame each concept around a real work scenario, not abstract theory.

---

## 1. GitHub vs. Git

**Explanation:** Git is the version-control system itself — it works entirely on your own computer and doesn't require the internet. GitHub is a website (and app) that *hosts* Git repositories online so teams can share them, plus adds tools on top for collaboration: comments, reviews, task tracking, notifications. Git is the engine; GitHub is where your team actually works together on top of it.

**Checkpoint question:** "If Git can work entirely on one computer with no internet, what does GitHub actually add?"

**Listen for:** a shared/online home for the repo, plus collaboration features — reviewing, commenting, tracking, notifying — not version control itself.

**Visual:** two stacked layers — a bottom layer labeled "Git (version control, works offline)" and a top layer labeled "GitHub (hosting + collaboration: comments, reviews, issues)."

---

## 2. Repositories on GitHub

**Explanation:** On GitHub, a repo is a page with the project's files, its full history, and usually a README — a front-page document explaining what the project is and how to use it. Every project your team ships probably has a GitHub repo somewhere, even the design-adjacent ones (a docs site, a component library, a prototype).

**Checkpoint question:** "What's the README on a GitHub repo roughly equivalent to, in a Figma file?"

**Listen for:** something like a cover page / description frame — the thing that orients someone landing in the project for the first time.

---

## 3. Making a change without the terminal (GitHub Desktop or the web UI)

**Explanation:** You don't need to type Git commands to participate. GitHub Desktop gives you a visual app for staging, committing, and pushing changes. For small edits (fixing a typo in a doc, updating a config value), GitHub's web editor lets you edit a file and commit directly from the browser. Both do the same underlying Git steps you already learned — they just remove the command line.

**Checkpoint question:** "You need to fix one typo in a markdown doc in a repo. Would you reach for the terminal, GitHub Desktop, or the web editor — and why?"

**Listen for:** web editor, because it's a single small edit directly in the browser — no need for a full local setup for something that trivial. (Accept "GitHub Desktop" too if their reasoning is sound — the point is recognizing the terminal isn't required.)

---

## 4. Branches on GitHub

**Explanation:** Same concept as Phase 1, now in practice: before making a change, you create a new branch (often named for the change, like `update-empty-states`) so `main` stays untouched while you work. On GitHub or in Desktop, this is a dropdown/button, not a command to memorize.

**Checkpoint question:** "You're about to update three icons across the app. Do you make that change directly on `main`, or create a branch first — and why?"

**Listen for:** create a branch first, so `main` stays stable/shippable while the icon changes are in progress and reviewed.

**Visual:** `main` as a straight line with a GitHub-shaped box above it, a branch peeling off labeled with the change, and a "Create branch" button/dropdown icon at the fork point.

---

## 5. Pull requests (PRs)

**Explanation:** A pull request is a formal request to merge one branch's changes into another (usually into `main`) — and the place where that change gets discussed and reviewed before it happens. Opening a PR shows exactly what changed (a "diff"), lets people comment on specific lines, and only merges once someone approves. This is the single most important GitHub concept for day-to-day collaboration.

**Checkpoint question:** "Why open a pull request instead of just merging your branch into `main` yourself the moment you're done?"

**Listen for:** it creates a review step — a chance for someone else to look at the exact change, comment, and approve before it becomes part of the shared/main version.

**Visual:** a 4-step horizontal flow — "Branch" → "Pull request opened" → "Review & comments" → "Merged into main" — this is the single most useful diagram in the whole course, since nearly everything else routes through it.

---

## 6. Code review flow

**Explanation:** Inside a PR, reviewers can leave comments on specific lines, suggest exact edits, and then either **approve**, **comment** (feedback, not blocking), or **request changes** (blocking — something needs to change before merge). This is the same spirit as a design review or comment thread on a Figma file, just with the change and the conversation attached to each other permanently.

**Checkpoint question:** "A reviewer leaves a comment on your PR that says 'this breaks on mobile' but doesn't explicitly say 'request changes.' Should you treat that as blocking or non-blocking, and what would you do?"

**Listen for:** a plain comment is technically non-blocking, but a substantive issue like a mobile break should be treated as something to address before merging regardless of the formal label — the right move is to ask/clarify or just fix it, not merge past it.

**Visual:** three labeled states side by side with their typical icon/color — "Comment" (speech bubble, neutral), "Approve" (check, green), "Request changes" (x or flag, red) — to make the three outcomes visually distinct.

---

## 7. Issues

**Explanation:** An issue is a tracked unit of work — a bug, a task, a design request — that lives on the repo, separate from any specific code change. Issues can be assigned, labeled, discussed, and linked to the pull request that eventually resolves them. This is often where designers show up in a codebase before any code exists: filing "this button's hover state is wrong" as an issue.

**Checkpoint question:** "You notice a spacing bug in production. Do you open a pull request or an issue first, and why?"

**Listen for:** an issue — you're reporting a problem to track and discuss, not yet proposing the actual code fix (which would come later as a PR, possibly linked to the issue).

---

## 8. Forks vs. branches

**Explanation:** A branch lives inside a repo you already have write access to. A fork is your own full copy of someone else's repo, used when you *don't* have write access — common for open-source projects, or repos outside your team. You make changes on your fork, then open a pull request back to the original repo asking them to pull your changes in.

**Checkpoint question:** "You want to fix a typo in an open-source design tool's docs, but you're not a contributor on that project. Branch or fork?"

**Listen for:** fork — no write access to the original repo, so you copy it, change it there, and PR back.

**Visual:** side-by-side comparison — "Branch: inside a repo you can write to" (one box, a line splitting off inside it) vs. "Fork: a full copy of someone else's repo" (two separate boxes with an arrow between them, then a PR arrow going back).

---

## 9. Working with engineers day to day

**Explanation:** In practice, most designers' GitHub interactions are: getting tagged for review on a PR that touches UI, commenting to flag something that doesn't match spec, checking a preview link (many teams auto-deploy a live preview per PR so you can click through the actual change), and filing issues for bugs or polish items. You rarely need to write code — you need to read a diff, leave a clear comment, and know when to approve versus flag.

**Checkpoint question:** "An engineer tags you on a PR for review. The spacing looks slightly off from your Figma file, but nothing else is wrong. Do you approve, comment, or request changes?"

**Listen for:** comment (or request changes, if the team treats spec-mismatches as blocking) — either is defensible, but "approve" without saying anything is the wrong instinct to reinforce, since it would ship a real inconsistency.

---

Once all nine are checked off, move to the wrap-up in [SKILL.md](SKILL.md) and share [cheatsheet.md](cheatsheet.md).
