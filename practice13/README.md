# Practice Work #13 — Team Workflow and Collaboration

This practice continues the public [Smart Campus repository](https://github.com/bdaniyar/boltnewproject). The original README already documents setup and tests. The existing .gitignore excludes local dependencies, build output, and .env. A filename and token-pattern check of the tracked baseline found no matching secrets, environment files or generated dependency and build directories. The check was limited to the current tree and common credential formats. Prior practice artifacts remain in the repository. Baseline and remote main at the start both pointed to [308c5e3cfe2ddd590ca6324ad2cae3e74b4e3b25](https://github.com/bdaniyar/boltnewproject/commit/308c5e3cfe2ddd590ca6324ad2cae3e74b4e3b25).

## Shared acceptance criteria

| Criterion | Expected behavior |
| --- | --- |
| AC1 | Start time is after the supplied demo clock. |
| AC2 | The interval is longer than 0 minutes and at most 120 minutes. |
| AC3 | Overlapping bookings are unavailable. Intervals that only share an endpoint are allowed. |
| AC4 | A blocked room is unavailable. |
| AC5 | Availability is clear. The five fictional bookings stay unchanged. |
| AC6 | Invalid inputs show understandable feedback. For 121 minutes, give the entered duration, the 120-minute maximum and an action to take. |

The numbers above follow the lesson. The repository's earlier AC3 and AC4 labels use the opposite order for blocked rooms and overlap.

## Evidence matrix

| Issue and owner | Branch and implementation commit | Pull request | Reviewer | Test evidence |
| --- | --- | --- | --- | --- |
| [#3 — Duration feedback](https://github.com/bdaniyar/boltnewproject/issues/3), assigned to `bdaniyar` | [fix/duration-feedback](https://github.com/bdaniyar/boltnewproject/tree/fix/duration-feedback), [0ecfaa5](https://github.com/bdaniyar/boltnewproject/commit/0ecfaa58f72a87ff71593f736c1f7d30bb005cd7) | [#5](https://github.com/bdaniyar/boltnewproject/pull/5), open | Independent teammate review pending | [Baseline and feature results](Test_Results.md). [GitHub Actions](https://github.com/bdaniyar/boltnewproject/pull/5/checks). |
| [#4 — Focused regression test](https://github.com/bdaniyar/boltnewproject/issues/4), unassigned | Awaiting teammate branch and commit | Awaiting separate test PR | Boranov Daniyar reviews after role rotation | New test pending. Existing coverage is listed in [Test_Results.md](Test_Results.md). |

- [Issue list](evidence/github/issue-list.png), [Issue #3](evidence/github/issue-3.png), [Issue #4](evidence/github/issue-4.png) and [initial PR conversation](evidence/github/pr-5-conversation.png).
- [Before](evidence/baseline/duration-121-panel.png) and [after](evidence/feature/duration-121-panel.png), local Chrome on A-102 at 12:00–14:01. Each folder includes full desktop and mobile-panel captures and the exact text observed.
- [Simulated AI review](AI_Review_Log.md), [human review handoff](Human_Review.md) and [background-agent safeguards](Background_Agent_Plan.md).

## Merge status and reflection

The PR is open and main is at the baseline. The current hold is independent human review and owner authorization. The published Bolt link is the earlier demo. Practice 13 was tested locally and in GitHub Actions.

The issue split gives the reviewer a small copy change to inspect and leaves the teammate a focused contribution to author. Running the previous suites exposed how the explanation classifier and several tests depend on the existing wording. The review can check those dependencies directly in the diff.
