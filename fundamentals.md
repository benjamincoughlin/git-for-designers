# Phase 1 — Git Fundamentals

Teach these eight concepts in order. For each: give the explanation (adapt the wording/analogy freely, keep the core idea), ask the checkpoint question, wait for a real answer, then respond warmly using the "listen for" note as a guide — this is retrieval practice to help the idea stick, not a test, so there's no wrong-answer penalty, only a chance to reinforce or gently fill in the gap.

---

## 1. Why version control exists

**Explanation:** Design tools already have you doing a rough version of this: `Homepage_v2_final_reallyfinal.fig`, or a comments thread where someone says "wait, which version has the new nav?" Version control is a system that tracks every change to a project over time — who changed what, when, and why — so you never have to guess which file is current, and you can always go back to an earlier point without losing anything. Git is the most widely used version control system, and it works on any kind of file, not just code.

**Checkpoint question:** "In your own words — what's one thing version control gives you that just renaming files `v1`, `v2`, `v3` doesn't?"

**Listen for (any one of these is plenty):** tracks *who* changed what and *when* (not just that it changed); lets you jump back to any exact past point, not just the last saved version; avoids someone overwriting someone else's work by accident.

---

## 2. Repositories ("repos")

**Explanation:** A repository is a project folder plus its entire history — every past version of every file inside it, all in one place. Think of it as a shared binder that keeps every draft you've ever put in it, not just the current one. When people say "the repo," they mean that folder-plus-history, usually shared with a team.

**Checkpoint question:** "If a repo is a project binder that keeps every past draft, what's the one thing a normal folder of design files on your laptop is missing that a repo has?"

**Listen for:** the history/timeline of past states — a normal folder only ever shows you the current version of each file.

**Visual:** a simple horizontal timeline of 4-5 dots (commits), each with a tiny label like "added hero," "fixed typo," "new nav" — contrasted with a single box labeled "a normal folder" that only shows "now."

---

## 3. Working directory, staging, and commits (the local three steps)

**Explanation:** Inside a repo, Git thinks about your changes in three stages. The **working directory** is your workbench — the files as you're actively editing them. **Staging** is a holding area where you pick exactly which changes you want to save as a group, like pulling specific drafts out of a pile before you file them. A **commit** is the actual saved snapshot — a permanent point in the project's history, with a note attached explaining what changed. You stage first, then commit.

**Checkpoint question:** "Why might you want that separate 'staging' step, instead of Git just saving every changed file automatically the moment you save?"

**Listen for:** it lets you choose exactly what goes into a given snapshot — so you can group related changes together and leave unrelated half-finished edits out, rather than saving everything indiscriminately.

**Visual:** three boxes left to right — "Working directory" → "Staging" → "Commit" — with an arrow between each, and a couple of file icons moving across to show only some files get picked up into staging.

---

## 4. Commits and commit messages

**Explanation:** Every commit is a snapshot plus a short message describing what changed and why. Good commit messages are specific enough that someone (including future you) can understand the history without opening every file: "Change checkout button from blue to teal for contrast" beats "fixed stuff."

**Checkpoint question:** "Write a good commit message for this change: you updated the empty-state illustration on the billing page because user testing showed people didn't understand it."

**Listen for:** specific about *what* changed (empty-state illustration, billing page) and ideally *why* (user testing / clarity) — not just "updated design" or "fixed illustration."

---

## 5. Branches

**Explanation:** A branch is a parallel copy of the project where you can make changes without touching the main version. Think of it as duplicating a Figma page to try a redesign — the original stays untouched while you experiment, and you can throw the branch away or bring it back into the main version later. The main branch (often called `main`) is usually treated as the stable, shippable version.

**Checkpoint question:** "Why would a team create a branch to try something, instead of just editing the main version directly?"

**Listen for:** it isolates in-progress or experimental work so the main version stays stable/working the whole time — nobody else is affected until the change is ready and deliberately brought in.

**Visual:** a straight line labeled `main`, with a second line branching off it labeled with an experiment name (e.g. `try-new-nav`), running parallel for a bit before the explanation of merging reconnects it in concept 6.

---

## 6. Merging

**Explanation:** Merging is bringing a branch's changes back into another branch — most often, taking a finished branch and folding its changes into `main`. Once merged, `main` now includes that work, and the branch has usually served its purpose.

**Checkpoint question:** "After someone finishes their work on a branch and it gets merged into `main`, does the original branch's work disappear, or does main now include it?"

**Listen for:** main now includes it — merging combines the changes in, it doesn't erase or replace anything.

**Visual:** extend concept 5's branch diagram — show the branch line curving back into `main` at a merge point, with `main` continuing on afterward now "containing" both paths.

---

## 7. Merge conflicts

**Explanation:** A conflict happens when two branches changed the *same* spot in the *same* file in different ways, and Git can't tell which version should win. This isn't an error or something broken — it's Git correctly refusing to guess, and handing the decision to a human. Resolving a conflict means looking at both versions and deciding (or combining) what the final version should say, then committing that resolution.

**Checkpoint question:** "Two people edited the same paragraph of a project README differently, and now there's a merge conflict. What does Git do, and what do you have to do?"

**Listen for:** Git flags the conflicting section and stops rather than guessing; a person has to look at both versions, decide/combine the final wording, and commit that resolution.

**Visual:** two small text boxes side by side, each showing a different edited version of the same sentence, both pointing into a single "⚠ conflict" box, which then points to one final resolved box.

---

## 8. Remotes, push, and pull

**Explanation:** Everything so far has happened on one person's computer. A **remote** is a copy of the repo hosted somewhere shared — most commonly on GitHub — that a whole team can connect to. **Pushing** sends your local commits up to the remote so others can see them. **Pulling** brings down commits others have pushed, so your local copy stays current.

**Checkpoint question:** "In one sentence, what's the difference between pushing and pulling?"

**Listen for:** pushing sends your local commits up to the shared/remote copy; pulling brings other people's commits down to your local copy. (Direction is the key thing to get right.)

**Visual:** two boxes, "Your computer" and "GitHub (remote)," with an upward arrow labeled "push" and a downward arrow labeled "pull" between them.

---

Once all eight are checked off, tell the learner they now have the mental model for how Git works, and that Phase 2 is where it gets hands-on: GitHub, the tool they'll actually open day to day.
