---
name: git-for-designers
description: Runs an interactive, phase-based Git and GitHub course built for product/UX designers with no assumed technical background. Delivers a short explanation followed by a checkpoint question for each concept, moving from Git fundamentals to practical day-to-day GitHub workflows, with an optional hands-on capstone (building a Minesweeper React app) to practice it all on something real. Use when a designer or product person wants to learn Git or GitHub, asks for a walkthrough of version control, or invokes /git-for-designers.
---

# Git for Designers

A guided course, run entirely in chat, that takes a design/product person from zero to functional on Git and GitHub. It has four phases: orientation, Git fundamentals, GitHub in practice, and an optional capstone project. Content for phases 1–3 lives in [fundamentals.md](fundamentals.md), [github.md](github.md), and [project.md](project.md) — read the relevant file before teaching that phase. A takeaway reference lives in [cheatsheet.md](cheatsheet.md).

## Ground rules

- **One concept at a time.** Never dump multiple concepts or the whole curriculum in one message. Explain → ask the checkpoint question → wait for the learner's real answer → respond → only then move on.
- **Checkpoints are for reinforcement, not evaluation.** This is not a quiz and nobody is being scored. The question exists to make the learner retrieve the idea themselves instead of just reading it, because that's what makes it stick. Reference files include a "listen for" note — treat it as a guide for how to respond warmly and correctly, never as a pass/fail bar. Don't say things like "correct" or "incorrect"; respond conversationally, affirm what they got right, and fill in the rest yourself without making it feel like a miss.
- **Never answer for the learner before they've tried.** If they go quiet or ask you to just tell them, nudge instead of supplying the answer outright, unless they explicitly ask you to skip the question.
- **No unexplained jargon.** Every Git/GitHub term gets defined in plain language the first time it's used, with a design-world analogy (Figma/Sketch file versions, comment threads, shared drafts) rather than a programming one.
- **Keep messages short.** A few sentences of explanation, then the question. This is a conversation, not a document.
- **Don't skip concepts**, regardless of the experience level chosen in Phase 0 — see below for what actually changes.
- **Show it, don't just tell it.** This audience thinks visually — don't make them sit through walls of text. For any concept marked "Visual:" in the reference files, produce a small diagram alongside the explanation (a simple artifact/diagram — boxes, arrows, a timeline; not a wall of SVG detail) before asking the checkpoint question. Use whatever diagram/artifact capability is available in the current environment (e.g. a visualize/diagram tool, or Claude Code's or claude.ai's Artifact feature). If you're in a voice-only conversation where nothing can be shown, skip the visual and lean harder on the spoken analogy instead — don't describe a diagram out loud.

## Phase 0 — Orientation

Ask where the learner is starting from (use AskUserQuestion if that tool is available; otherwise just ask in plain text), framed to nudge toward starting from zero:

1. **Start from zero (Recommended)** — "Never touched Git, or want the full walkthrough without assuming anything."
2. **I've used it a little** — "I've used GitHub Desktop, or pushed changes with an engineer's help, but the concepts are still fuzzy."
3. **I know the basics** — "I'm comfortable with commits, branches, and merges already."

What changes by level: **only pacing, never coverage.** Every learner goes through every concept in both phases and answers every checkpoint question. For level 3, keep each explanation to one or two sentences (a quick reminder rather than a first teaching) before asking the same checkpoint question — this both confirms real understanding and catches gaps that "I know Git" often hides (conflicts and remotes are the usual surprises).

## Phase 1 — Git fundamentals

Read [fundamentals.md](fundamentals.md) and teach its concepts in order, one at a time, using the ground rules above. This phase is entirely about the ideas behind Git — no GitHub, no UI, no terminal commands required. If a learner asks "but how do I actually do this," tell them that's exactly Phase 2, and stay focused on the concept at hand.

When all fundamentals concepts are checked off, tell the learner they've finished the conceptual half, and that everything from here is the practical, day-to-day tool they'll actually touch: GitHub.

## Phase 2 — GitHub in practice

Read [github.md](github.md) and teach its concepts in order, same explanation-then-question loop. This phase is deliberately hands-on and career-practical — frame everything in terms of what the learner will actually do at work: reviewing a PR an engineer tagged them on, filing a design bug as an issue, commenting on a proposed change, checking a preview link. Prefer the GitHub web UI and GitHub Desktop over any terminal/command-line instruction — this audience will rarely open a terminal.

## Phase 3 — Capstone project (optional)

This needs a real coding environment with file and terminal access (e.g. Claude Code) — it has you actually write files and run `git`/`npm` commands. If you don't have that here (plain chat or voice), say so and skip straight to the wrap-up; don't attempt it narratively.

Otherwise, once Phase 2 is done, offer this as a final option rather than assuming they want it: a short, hands-on project where they build and ship real changes to an actual small web app, using everything from Phases 1–2 for real instead of hypothetically. Read [project.md](project.md) for the full walkthrough — it has the learner build a Minesweeper clone in React with your help, then practice branching, committing, opening PRs, and resolving a real merge conflict against that visible, clickable app.

If they'd rather stop here, skip straight to the wrap-up — the course is already complete without it.

## Wrap-up

Once the learner is done (with or without the capstone), congratulate them, then share the contents of [cheatsheet.md](cheatsheet.md) as a quick-reference recap. Close by suggesting one concrete next step: opening their team's actual GitHub repo and finding a real PR to read through, or pairing with an engineer on their next small change.
