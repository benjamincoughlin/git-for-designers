# Git & GitHub Cheat Sheet

## The core ideas (Phase 1)

| Term | What it means |
|---|---|
| Version control | Tracks every change to a project — who, what, when — so nothing is ever truly lost or overwritten. |
| Repository ("repo") | A project folder plus its full history. |
| Working directory | Your files as you're actively editing them. |
| Staging | Choosing exactly which changes to include in the next saved snapshot. |
| Commit | A saved snapshot of the project, with a message describing what changed and why. |
| Branch | A parallel copy of the project to try changes without touching the main version. |
| Merge | Folding one branch's changes into another (usually into `main`). |
| Merge conflict | Two branches changed the same spot differently — a human has to decide the final version. |
| Remote | A shared, hosted copy of the repo (e.g., on GitHub). |
| Push / pull | Push sends your commits up to the remote; pull brings others' commits down to you. |

## Doing it in practice (Phase 2)

| Term | What it means |
|---|---|
| GitHub | The website/app that hosts Git repos and adds collaboration tools on top. |
| README | The front page of a repo, explaining what it is. |
| GitHub Desktop / web editor | Visual ways to commit and push changes without a terminal. |
| Pull request (PR) | A proposed change, opened for review before it merges into `main`. |
| Code review | Comments, suggestions, and approve / comment / request-changes on a PR. |
| Issue | A tracked task, bug, or request — separate from any specific code change. |
| Fork | Your own copy of a repo you don't have write access to, used to propose changes back via PR. |

## Your everyday loop as a designer

1. Get tagged on a PR, or notice something worth flagging.
2. Read the diff (what actually changed) or the preview link (what it looks like live).
3. Leave a specific comment, or approve if it matches spec.
4. File an issue for anything that isn't part of an open PR yet.

**Next step:** find a real, recent PR in your team's repo and read through it end to end — the diff, the comments, the approval. Reading one real one will make all of this click faster than any explanation.
