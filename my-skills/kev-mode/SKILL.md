---
name: kev-mode
description: End-to-end delivery workflow — mark Linear issue(s) In Progress, implement, run review-and-clean, run an adversarial mitchellh-judge subagent, commit, then finish with end-to-end verification and visual evidence, push/PR, and processing the Linear issue(s).
disable-model-invocation: true
---

# Kev Mode

Execute the requested task end to end using this workflow. Complete each phase in order before moving to the next.

## 1. Linear & Branch Setup

- Locate the relevant Linear issue(s) and move them to **In Progress**.
- Follow the repo's branching convention: use a dedicated feature branch when `main`/`master` is protected or PR-based (preferring the Linear issue's branch name if specified); otherwise working directly on `main` is fine.

## 2. Implement

- Implement the requested change against the Linear issue's requirements and acceptance criteria.

## 3. Review & Clean (`review-and-clean`)

- Follow `/review-and-clean` (read `~/.agents/skills/review-and-clean/SKILL.md` and apply it directly) on your changes:
    - Question the diff from first principles, simplify overengineering, check abstractions, and prune unnecessary tests.

## 4. Adversarial Subagent Review (`mitchellh-judge`)

- Spawn a **fresh subagent** and instruct it to follow `/mitchellh-judge` (`~/.agents/skills/mitchellh-judge/SKILL.md`) against the full diff.
- Triage every finding honestly: fix legitimate bugs, edge cases, regressions, or weak spots.

## 5. Commit (`commit`)

- Follow `/commit` (`~/.agents/skills/commit/SKILL.md`) to split the changes into logical, well-explained commits with message bodies and passing validation.

## 6. Finish: E2E Verify, Ship & Process Linear Issue(s)

- **Verify end to end & capture visual evidence:**
    - Ensure the project's relevant build, typecheck, lint, and automated test checks pass, and test the completed change **end to end**—exercise the actual app, UI, CLI, or API flow to confirm every requirement and acceptance criterion works cleanly in practice.
    - Capture **issue-specific screenshot(s)** of the completed work—focused directly on the UI, state, or behavior changed for this issue (not generic or unrelated screens).
    - Record a **short video** when relevant—such as animations, transitions, interactive multi-step flows, or dynamic behavior that static screenshots cannot clearly show.
    - **Inspect every screenshot and video yourself** before using them (actually view the captured image/video files) to verify they clearly demonstrate the completed issue and look right—not blank, clipped, stale, or broken.
    - Keep captured files outside the repo (or clean them up) so no untracked artifacts are left behind.
    - If verification or visual inspection turns up a problem, fix it, commit the fix, and re-verify before shipping.
    - If the change has no visual UI surface (e.g., pure backend/CLI/refactor), skip visual captures and note why.
- **Push & open PR:**
    - Push the branch to the remote and open a pull request (when applicable).
    - Include a concise summary, E2E verification notes, and links/references to the relevant Linear issue(s).
- **Process Linear issue(s):**
    - Attach the verified screenshot(s) (and video, if recorded) to the Linear issue(s). If your Linear integration cannot upload media files directly, state that clearly and provide the saved file paths so the user can attach them.
    - Link the PR (if applicable and not auto-linked) and leave a concise update covering what changed and how it was tested end to end, checking off acceptance criteria or updating relevant fields as needed.
    - Move the status to the appropriate state matching the team's workflow (e.g., **In Review** if a PR is open awaiting review, or **Done**/closed if the PR is merged or you pushed straight to main).

## Follow-up Issues

- Throughout the workflow, if you notice any out-of-scope bugs, rough edges, or follow-up work worth tracking, file Linear issues for them rather than ignoring them or pulling them into the current PR.
