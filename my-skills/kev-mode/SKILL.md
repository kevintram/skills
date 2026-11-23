---
name: kev-mode
description: End-to-end delivery workflow — mark Linear issue(s) In Progress, implement, run review-and-clean, run an adversarial mitchellh-judge subagent, commit, push and open a PR, and process the Linear issue(s) with evidence and updated status.
disable-model-invocation: true
---

# Kev Mode

Execute the requested task end to end using this workflow. Complete each phase in order before moving to the next.

## 1. Linear & Branch Setup

- Locate the relevant Linear issue(s) and move them to **In Progress**.
- Make sure you are on a dedicated feature branch (not `main`/`master`). If the Linear issue specifies a branch name, prefer it.

## 2. Implement & Verify

- Implement the requested change.
- Run the project's relevant build, typecheck, lint, and automated test checks.
- Run and test the change **end to end** (exercise the actual app, UI, CLI, or API flow—not just unit tests or typechecks) to verify it works in practice.

## 3. Review & Clean (`review-and-clean`)

- Follow `/review-and-clean` (read `~/.agents/skills/review-and-clean/SKILL.md` and apply it directly) on your changes:
    - Question the diff from first principles, simplify overengineering, check abstractions, and prune unnecessary tests.
- Re-run verification after cleanup edits.

## 4. Adversarial Subagent Review (`mitchellh-judge`)

- Spawn a **fresh subagent** and instruct it to follow `/mitchellh-judge` (`~/.agents/skills/mitchellh-judge/SKILL.md`) against the full diff.
- Triage every finding honestly: fix legitimate bugs, edge cases, regressions, or weak spots, then re-run verification.

## 5. Commit (`commit`)

- Follow `/commit` (`~/.agents/skills/commit/SKILL.md`) to split the changes into logical, well-explained commits with message bodies and passing validation.

## 6. Push & Open PR

- Push the branch to the remote and open a pull request (when applicable).
- Include a concise summary, verification notes, and links/references to the relevant Linear issue(s).

## 7. Process Linear Issue(s)

- Update the relevant Linear issue(s) so they accurately reflect the state of the work:
    - Move the status to the appropriate state matching the team's workflow (e.g., **In Review** if a PR is open awaiting review, or **Done**/closed if the PR is merged or no PR is used).
    - Link the PR (if applicable and not auto-linked) and leave a concise update covering what changed and how it was verified, checking off acceptance criteria or updating relevant fields as needed.
- Capture and attach evidence screenshots demonstrating the working change (keep screenshot files outside the repo or clean them up so no untracked artifacts are left behind).
    - If the change has no visual UI surface (e.g., pure backend/CLI/refactor), skip screenshots and note why.
    - If your Linear integration cannot upload image files directly, state that clearly and provide the saved screenshot paths so the user can attach them.

## Follow-up Issues

- Throughout the workflow, if you notice any out-of-scope bugs, rough edges, or follow-up work worth tracking, file Linear issues for them rather than ignoring them or pulling them into the current PR.
