---
name: kev-mode
description: End-to-end delivery workflow — move Linear issue(s) to In Progress, implement, review-and-clean, judge with a fresh subagent, commit, verify E2E with visual evidence, ship, and process Linear.
disable-model-invocation: true
---

# Kev Mode

Deliver the task end to end. For multiple or large issues, you're free to split the work up however makes sense as long as all changes go through every step below.

## 1. Setup

- Move the Linear issue(s) to **In Progress**.
- Follow the repo's branching convention: use a feature branch when `main` is protected or PR-based (preferring the issue's branch name), or work directly on `main` otherwise.
- For PR-based work too large to review comfortably as one PR, split it into a **GitHub stack** (`gh stack`) of small, dependent layers: `gh stack init <branch>`, then `gh stack add <branch>` for each layer on top. Each layer should be reviewable and pass checks on its own. Keep small changes as a single PR, and independent changes as separate PRs.

## 2. Implement

- Implement the change against the issue's requirements and acceptance criteria.

## 3. Review & Clean

- Read and apply `/review-and-clean` (`~/.agents/skills/review-and-clean/SKILL.md`) to your changes.

## 4. Judge

- Spawn a **fresh subagent** to run `/mitchellh-judge` (`~/.agents/skills/mitchellh-judge/SKILL.md`) against the full diff.
- Triage findings honestly and fix legitimate issues.

## 5. Commit

- Read and apply `/commit` (`~/.agents/skills/commit/SKILL.md`).

## 6. Finish

1. **Verify E2E & capture evidence**
   - Make sure builds, typechecks, lint, and tests pass, then test the change **end to end** (the real app, UI, CLI, or API).
   - For UI changes, capture **issue-specific screenshot(s)** showing the completed work, plus a **short video** when interactions or motion matter.
   - **Look at every screenshot and video yourself** to confirm it clearly shows the change working and nothing is broken or clipped. Keep media files outside the repo.
   - If anything is off, fix it, commit the fix, and re-verify before shipping.
   - If there is no visual UI surface, skip captures and note why.
2. **Ship**
   - Push your branch and open a PR (when applicable) with a concise summary, verification notes, and Linear issue link(s).
   - In the PR description, include a **file-by-file breakdown** covering every changed file, with one line explaining each change in that file.
   - For a stack, run `gh stack submit --auto --open` instead to push every branch and open linked PRs, then edit each PR so its title, description, and file-by-file breakdown cover only that layer's diff. Fix review feedback on the layer it belongs to, then `gh stack rebase --upstack` and `gh stack push`.
3. **Process Linear**
   - Attach the verified screenshot(s) and video (or share the local paths if your integration cannot upload files).
   - Leave a short update covering what changed and how it was tested, link the PR if not auto-linked, and check off acceptance criteria as needed.
   - Update the status to match the workflow (**In Review** for an open PR, or **Done** if merged or pushed straight to `main`).

## Follow-ups

- If you spot out-of-scope bugs or follow-up work along the way, file Linear issues instead of ignoring them or expanding scope.
