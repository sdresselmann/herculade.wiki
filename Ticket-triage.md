# Old Herculade: ticket triage

As of 2026-12-10. Source: GitHub API, `sdresselmann/Herculade`, 30 issues (#9 no longer exists). Branch status comes from [Old repo analysis](Old-repo-analysis) (2026-11-30). Use this page for orientation; the detailed analysis is in that file.

The old app is Flutter + Firebase (Firestore, Auth). Last activity: 2024-06-15. `main` was last merged on 2024-04-28.

## Open (not started)

| # | Title | Note |
|---|---|---|
| 74 | i18n | Research only. UI strings are hardcoded in `core/constants/localization.dart`. |
| 33 | functionality GIFs for README | Empty ticket. |

## In progress (code on the unmerged branch `feature/#71_create_training_plan_page`)

| # | Title | State |
|---|---|---|
| 73 | create training plan list page | Mostly done on the branch: plan dropdown, editable table, add/remove rows, delete dialog, comments column. Missing: preview of long entries. |
| 75 | replace rxdart / StreamBuilders with GetX | Partly done: GetIt is replaced by GetX. `rxdart` is still used. Superseded by [ADR 0002](https://github.com/sdresselmann/herculade/blob/main/docs/adr/0002-riverpod-over-getx.md) (Riverpod). |
| 48 | add training plan list to page | **Closed on GitHub**, but its code is only on the branch. |
| 12 | no context-switch animation on page navigation | **Closed on GitHub**, but its code is only on the branch. |

## Done (on `main`), by theme

| Theme | Issues | What exists |
|---|---|---|
| Pages and navigation | #1, #3, #5, #6, #7, #8, #15, #17, #18 | Home, statistics, calendar, training plan list, training day/period, exercise pages; footer navigation. Most pages are empty shells. |
| Training plan table | #30, #31, #32 | Table of exercise / weight / reps; add, edit and delete entries; synced with Firestore. |
| Backend | #23 (invalid, replaced by #26), #26, #60, #63 | Firebase backend; data per user, keyed by `uid`; a reusable Firestore service. |
| Tests | #20, #41, #57 | Navigation smoke test and training plan tests. #57 (test overhaul) was closed with little coverage on `main`. |
| Architecture and process | #56, #61, #62, #64, #65 | Package by feature; CI triggers on branches; CONTRIBUTING with branch/commit rules and a definition of done; dev tools. |

## Lessons for the new app

1. **The core feature never shipped.** The training plan list (#48/#73) sat on a branch for months. Keep branches small and merge often.
2. **Close tickets only once the code is on `main`.** #12 and #48 were closed while their code was still on the branch.
3. **Keep ticket and commit numbers in sync.** #63's work was committed as `#61`, and #73's work is on a branch named `#71`.
4. **Decide state management and i18n at the start.** The state-management switch (#75) and i18n (#74) came late and were never finished. Both are cheaper to set up on day one.
5. **Most pages were placeholders.** Statistics, calendar and period pages had no real function. [mvp-scope.md](https://github.com/sdresselmann/herculade/blob/main/docs/mvp-scope.md) should decide which of them the new app needs.
