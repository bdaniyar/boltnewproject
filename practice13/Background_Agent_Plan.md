# Hypothetical background-agent task for Issue #4

Implement one focused regression for the 121-minute feedback after the human owner assigns the issue. Start from a recorded commit containing PR #5's feedback. If PR #5 is still in review, the owner can approve its exact head as the starting point and have the draft test PR target the feedback branch until the implementation lands. Use a dedicated branch such as `test/duration-121-feedback` in a dedicated worktree.

## Access and scope

- Read the issue, AGENTS.md, the booking panel, validator, fixture definitions, Vitest configuration and existing test examples.
- Prefer adding the focused case in `tests/practice09.refactoring.test.tsx`, which Vitest already collects. If an isolated file is needed, allow only `tests/practice13.duration-feedback.test.tsx` and its explicit include in `vitest.config.ts`. Use room A-102, a fictional clock, and 12:00–14:01. Assert Unavailable, the entered duration, the limit and guidance. Keep production code, package files, existing assertions and data intact.
- Run Node 22 in a disposable sandbox with a workspace-scoped file system, no host mounts or credential forwarding, and an execution budget of 15 minutes. Provision locked dependencies using `npm ci` through an allowlisted package registry in the setup stage. Disable general network access for edits and tests. A separate human-controlled publisher handles any remote write.
- Allow repository inspection with `git status`, `git log`, `git show`, `git diff`, `rg` and ordinary file reads. Allow `npx --no-install vitest run tests/practice09.refactoring.test.tsx` or the approved new path, `npm test`, `npm run test:legacy`, `npm run typecheck`, `npm run lint` and `npm run build`. Use a unique loopback port and `--strictPort` if a browser check is separately approved.
- Use fictional data only. No secrets, personal records, credential stores, production access, external model calls, dependency upgrades, deployment, direct push or merge into main.

## Review and rollback

Return the starting SHA, branch, changed-file list, complete diff, focused/full test commands and logs with exit codes, and a draft PR description linking #4 and #5. The human author checks scope and test collection, then pushes the branch and opens the PR. The independent reviewer checks the actual diff and evidence. CI, reviewer approval and explicit owner authorization are required before merge.

If the sandbox run is rejected, preserve logs and discard the isolated worktree after the owner approves cleanup. For a pushed proposal, the human closes the draft PR and retires the branch only after preserving evidence. After an authorized merge, revert the related commit in a new PR and rerun verification. Keep shared history intact.
