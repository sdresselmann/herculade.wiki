# Herculade analysis: GitHub tickets, CLAUDE.md and README

As of 2026-11-30. Sources: GitHub issues and PRs of `sdresselmann/Herculade` (31 issues, 4 open), `git ls-remote`, the GitHub compare API, and the working tree.

## 1. Repository state

| Ref | Commit | State |
|---|---|---|
| `main` (local = `origin/main`) | `892b25d`, 2024-04-28 | Last merge: PR #72 (refactor firestore service, issue #63) |
| `feature/#71_create_training_plan_page` | `ad18964`, 2024-06-15 | **38 commits ahead of `main`, unmerged, no open PR.** All commits are for issue #73 |
| `stable` | `654e6d0` | 175 commits behind `main`, 2 ahead; release builds (`build.yml`) run only from here |

## 2. Tickets

### Open

| # | Title | Created | Status in code |
|---|---|---|---|
| 73 | create training plan list page | 2024-04-28 | Implemented on the unmerged feature branch: plan selector dropdown, editable table, add/remove rows, delete confirmation dialog, `Comments` column, unit tests for the controller. **Not found:** shortening long entries to a preview. |
| 75 | replace dartRx and streambuilders/controllers with GetX | 2024-05-04 | Partly done on the feature branch: GetIt is replaced by GetX (`Get.lazyPut`/`Get.find`), and `get_it` is removed from `pubspec.yaml`. **`rxdart` is still a dependency**, and `FirebaseService` still uses a `BehaviorSubject` for initialisation. |
| 74 | i18n | 2024-05-01 | Not started. UI strings are still `const` strings in `core/constants/localization.dart`. #75 mentions GetX as a possible i18n solution. |
| 33 | create functionality GIFs for readme | 2022-08-08 | Not started; the README has no GIFs. Empty ticket. |

### Closed (most recent first; earlier ones were done before 2023)

| # | Title | Closed | Remark |
|---|---|---|---|
| 48 | add training plan list to page | 2024-05-12 | **Closed, but the code is only on the unmerged feature branch.** `main` has no training plan list on the page. |
| 12 | don't show context switch on app page navigation | 2024-05-09 | **Same:** solved on the feature branch (`#73 - task(routing): remove routing`, `NavigationContainer`), not on `main`. |
| 63 | refactor firestore service | 2024-04-28 | Done on `main` (PR #72). The commits use the prefix `#61` instead of `#63`. |
| 57 | overhaul test cases | 2024-04-22 | `main` has only `user_service_test.dart`, `app_widget_test.dart` and the navigation smoke test. |
| 60 | user specific views base | 2024-04-22 | Done: documents keyed by Firebase `uid`, user chosen via `--dart-define` (it was `.env` until `bbbd093`). |
| 61, 62, 64, 65 | pipeline triggers, CONTRIBUTING ruleset, definition of done, dev tools | 2024-04-22 | Done; reflected in the workflows and `CONTRIBUTING.md`. |
| 56 | restructure project architecture (package by feature) | 2023-11-23 | Done (`core/`, `firebase/`, `training_plan/`, `pages/`). |

### Process findings from the tickets

- **Issue numbers don't match their work.** The firestore refactor (#63) was committed as `#61`. The #73 work lives on a branch named `feature/#71_…`, but #71 is a PR (*Task/update dependencies*), not an issue. This breaks the `#<issue>` traceability that `CONTRIBUTING.md` asks for.
- **Tickets closed before their code reached `main`:** #48 and #12. Either merge the feature branch or reopen them.
- **The #73 branch has been unmerged since 2024-06-15.** Every doc written against `main` (including `CLAUDE.md`) will partly go stale when it merges; see section 4.
- **`TrainingPlanService` is still not registered** in the service locator, on `main` or on the branch. This was the "known issue" removed from `CLAUDE.md`, and there is no ticket for it.

## 3. CLAUDE.md analysis (against `main`)

Size before: 32 lines / 404 words. After the applied edits: 23 lines / 277 words (−31 %).

### Enforcement

| Rule | Enforced by |
|---|---|
| `flutter analyze` clean | CI `code_analysis.yml` |
| Unit and integration tests pass | CI `flutter_tests.yml` |
| `dart analyze`, `flutter analyze`, `dart format lib` | `.husky/pre-commit`, **not installed in this clone** (no `.husky/_`, no `core.hooksPath`) |
| Formatting | **Nothing.** CI runs `dart format lib` without `--set-exit-if-changed`, so it never fails |
| Branch and commit format | Nothing |

### Applied

| # | Line | Verdict | Change |
|---|---|---|---|
| 1 | Pre-commit/CI keep analyze + format clean | ⏳ Stale | Replaced: run `flutter analyze` and `dart format lib` yourself and stage the result. The hook only runs after `dart run husky install` and doesn't re-stage. |
| 2 | `/init` boilerplate intro | ❌ Cut | |
| 3 | `flutter test` / single file / `--plain-name` | ❌ Cut | Standard Flutter usage |
| 4 | Known issue: `TrainingPlanService` not registered | ❌ Cut | Still true; needs a fix or a ticket (see section 2) |
| 5 | CI Flutter versions 3.13.9 vs 3.19.6 | ❌ Cut | Volatile, one lookup in the workflows |
| 6 | Mocktail / `build_runner` | 📉 Shortened | "hand-written `mocktail` classes; there is no codegen"; the README step was removed |
| 7 | Startup + Readiness | 📉 Merged | Kept the invariant: wait on `isInitializationComplete()` / `user$`; `late final _firestore` throws until then |
| 8 | Data access | 📉 Shortened | Kept the layering rule, `JsonSerializable` convention and `uid` keying |
| 9 | UI routes | 📉 Shortened | Kept "UI strings and route names are constants in `localization.dart`" |

README: removed the stale "Generate Mockito Mocks" (`dart run build_runner build`) section.

### Proposed, not yet applied

**CLAUDE.md:** the intro duplicates the README description; keep only the package name.
```diff
- Herculade is a Flutter fitness planner (training plans assigned to calendar days) backed by Firebase Auth + Firestore. The Dart package name is `lifting_progress_tracker`; imports use `package:lifting_progress_tracker/...`.
+ The Dart package name is `lifting_progress_tracker` (not Herculade); imports use `package:lifting_progress_tracker/...`.
```

**README:**
- `flutter run -d chrome` (Start section) fails sign-in without `--dart-define=TEST_USER_EMAIL=… --dart-define=TEST_USER_PASSWORD=…`; add them.
- The Commit Hooks section lists `flutter format lib`, but the hook runs `dart format lib`.
- "Add husky to your dev dependencies" is already done in `pubspec.yaml`; only `dart run husky install` is needed.
- Line 9 says "Windows, Mac and Linux", but line 15 says "Android, IOS, Web". Decide which is correct.
- `build_runner` is still in `dev_dependencies` but unused.

**`CLAUDE.local.md` (new, gitignored):** Flutter is not on the WSL PATH, and `.dart_tool` is absent. Record where the Windows SDK lives and that integration tests on Windows use `-d windows`. Needs the SDK path from you.

## 4. Impact of the #73 branch on CLAUDE.md

When `feature/#71_create_training_plan_page` merges, these lines go stale:

| CLAUDE.md line | On the branch | Replacement |
|---|---|---|
| **Dependency injection**: services resolve from `GetIt.I`; tests register mocks in GetIt and unregister in `tearDown` | GetX: `Get.lazyPut` in `core/service_locators.dart`, services use `Get.find()` in field initialisers; tests call `connectToMockDatabase()` and `Get.delete<…>()` in `tearDown` | `- **Dependency injection**: services resolve dependencies with `Get.find()` in field initialisers, so tests register mocks (`connectToMockDatabase()` in `test_utils/helpers/data.dart`) *before* constructing the service and `Get.delete` them in `tearDown`.` |
| **UI**: "route names and UI strings are constants in `localization.dart`" | `routes.dart` removed; pages are switched by `NavigationContainer` without routes (#12) | `- **UI**: UI strings are constants in `core/constants/localization.dart`; add new ones there, not inline.` |
| none | New file naming convention (`6c6d319`): `user.service.dart`, `training_plan.model.dart`, `training_plan.controller.dart`, `firestore_mock.data.dart` | Add under Conventions: `- File names carry their role as a suffix: `<name>.service.dart`, `.model.dart`, `.controller.dart`, `.data.dart`.` |
| none | GetX controllers are registered through `ControllerRegistry.registerController` so `disposeAll()` can clean them up | Add under Architecture: `- **Controllers**: register GetX controllers via `ControllerRegistry.registerController`, not `Get.put`, so `disposeAll()` can remove them.` |
| **Readiness** (`BehaviorSubject`, `user$` Completer) | Unchanged on the branch, but #75 plans to replace rxdart with GetX | Re-check when #75 lands. |
| `localization.dart` | Unchanged; #74 (i18n) will replace it | Re-check when #74 lands. |

## 5. Recommended next steps

1. Merge or rebase `feature/#71_create_training_plan_page` (open a PR for #73), then apply the section 4 replacements to `CLAUDE.md` in the same PR.
2. Reopen #48 and #12 until the branch merges, or close them through the PR.
3. Open a ticket for registering `TrainingPlanService` in the service locator (still missing on the branch).
4. Implement the missing #73 acceptance criterion (preview of long entries) or split it into a follow-up ticket.
5. Apply the open README and `CLAUDE.md` intro edits from section 3.
6. Add `--set-exit-if-changed` to `dart format lib` in `code_analysis.yml` so formatting is actually enforced.

## 6. Rescue or start new (assessment of 2026-11-30)

Sources: the working tree, `pubspec.yaml` on `main` and on the feature branch, the CI workflows, and the git history. The ticket status comes from sections 1–2; the live GitHub check was blocked by the sandbox.

### Current state

| Area | State |
|---|---|
| Activity | 291 commits, 2022-07 to 2024-04 on `main`; last work on the feature branch on 2024-06-15. Dormant for about 2.5 years. |
| Size | About 1,200 lines of Dart on `main`, about 1,900 with the feature branch. |
| Works | Firebase init, sign-in as the `--dart-define` test user, a welcome message showing the email, navigation buttons. On the branch: an editable training plan table. |
| Stubs | Calendar, training day, training period, exercise and statistics pages are 10–17 lines each, holding buttons or placeholders. The calendar, the core idea of the app, does not exist. |
| Auth | No login UI. |
| Tests | One unit test file, one widget test, one navigation smoke test. |

### Done vs. open

- **Done:** package-by-feature structure, CI (analyze, tests, APK release), Firestore service abstraction, documents keyed by user `uid`, `CONTRIBUTING.md` rules.
- **Half done:** #73 (plan list page) and #75 (GetIt → GetX; `rxdart` remains), both only on the unmerged branch.
- **Not started:** #74 (i18n), real login, the calendar and assigning plans to days, workout logging and progress history, statistics.

### Outdated

- Flutter 3.13.9 and 3.19.6 in CI, early-2024 versions.
- `firebase_core ^2`, `cloud_firestore ^4`, `firebase_auth ^4`: several major versions behind, with breaking changes in between.
- GitHub Actions `upload-artifact@v1`, `download-artifact@v1`, `create-release@v1`: deprecated or archived, so `build.yml` will fail.
- Java 11 in CI; current Android Gradle tooling needs JDK 17 or newer.
- GetX, the branch's direction, is widely discouraged: little maintenance, and it mixes routing, DI, state and i18n in one package.
- Clutter: unused `build_runner`, `mocktail` in `dependencies` instead of `dev_dependencies`, a stray file `training_plan_service.ts.dart`.

### Verdict: start new

1. **Little to rescue:** about 1,200 lines, mostly scaffolding. Cleaning it up costs about as much as rewriting it.
2. **The upgrade alone is a project:** two years of breaking changes across Flutter, Firebase, Gradle and AGP, plus merging a half-finished DI migration first.
3. **The architecture is heading somewhere you'd undo** (GetX, plus `rxdart` mixed with `FutureBuilder`).
4. **The core feature was never built**, so a rewrite throws away no domain logic.

**Keep:** the domain concepts (training plan → entries, plans assigned to days), the per-user `uid` data layout, the CI setup idea, `CONTRIBUTING.md`, and the lessons learned. Archive the old repo rather than deleting it.

### Technology evaluation

| Choice | Verdict |
|---|---|
| Flutter / Dart | Still a good fit: one codebase for Android, iOS and web, and productive for one developer. Alternatives: React Native/Expo if you prefer TypeScript, a PWA if you only use it in the phone browser. Kotlin Multiplatform is too much effort for a hobby app. |
| Firebase / Firestore | Fine on the free tier, but a document store fights relational training data (plans → days → exercises → sets → history), and it ties you to Google's platform. Consider offline-first with local SQLite (`drift`), since gyms often have poor signal, and add sync (Firebase, Supabase, PocketBase) only if needed. |
| State management / DI | Drop GetX. Use Riverpod, or plain `ChangeNotifier`/`ValueNotifier` with constructor injection. Either one also removes the register-in-a-locator-before-constructing test pattern. |
| Routing | `go_router` |

Flutter, Firebase and package versions here come from memory; verify them in step 2 of the plan.

## 7. Plan: skills to run through

| Step | Skill / tool | Goal | Output |
|---|---|---|---|
| 1 ✅ | Parallel subagents, one per module (see below; results in section 8) | Deep per-module audit to confirm or overturn the "start new" verdict, and to pull out reusable domain logic | One findings section per module, appended to this file |
| 2 ✅ | `/mattpocock-skills:research` | Check current Flutter, Dart and Firebase versions, and compare Firestore vs. Supabase vs. local-first (`drift`) against primary sources | `docs/research/2026-11-tech-stack.md`: drift (local SQLite) first, PowerSync + Supabase sync later; Riverpod 3, go_router; Flutter 3.50 / Firebase 5–7 |
| 3 ✅ | `/mattpocock-skills:grilling` | Stress-test the rescue-vs-rewrite decision and cut the new scope to a real MVP | `docs/mvp-scope.md`: rewrite in a new repo; MVP = login, month calendar, day table of sets with planned/done values, Firebase on Android + web, online-only. **Overrides step 2's storage pick (drift → Firebase).** |
| 4 ✅ | `/mattpocock-skills:domain-modeling` | Fix the terms (plan, entry, training day, period, exercise, set) and record decisions | `GLOSSARY.md` (training plan and period dropped; exercise entry, comment per entry, catalog/rename/merge and progression rules also added to `docs/mvp-scope.md`); ADRs `docs/adr/0001` (Firebase over drift), `0002` (Riverpod over GetX). Move them to the new repo. |
| 5 ✅ | `/mattpocock-skills:codebase-design` | Design the module boundaries and interfaces of the new app | `docs/module-design.md`: pure `domain` (values, edits, `plannedSets`), deep `TrainingLog` (7 methods, whole-day `save`) over Firestore, tested with `fake_cloud_firestore` (no repository port), thin `account`, `app` awaits Firebase init. Progression rules settled (per set; see `docs/mvp-scope.md`). |
| 6 ⏸️ | `/mattpocock-skills:prototype` | Throwaway UI for the calendar → plan → workout-log flow | Prototype; decision on the UI flow |
| 7 ⏸️ | `/create-branch`, `/mattpocock-skills:tdd` | Build the MVP test-first | Code with unit, widget and integration tests |
| 8 ⏸️ | `/code-review`, `/mattpocock-skills:pr` | Review each feature branch and write the PR body | PRs |

⏸️ Steps 6–8 are on hold (2026-11-30). The environment and project setup in section 9 comes first, so development starts shift-left: hooks, pipelines and tickets are in place before the first feature line.

### Step 1: module audit with parallel subagents

Run one `Explore` or `general-purpose` subagent per module, in parallel. Each reads only its module and reports: purpose, completeness (working / stub / broken), code quality, test coverage, outdated APIs or dependencies, and what is worth carrying into a rewrite. The main session merges the reports into this file.

| Subagent | Scope |
|---|---|
| core | `lib/core/` (services, models, widgets, constants, utils), `lib/app*.dart`, `lib/main.dart` |
| firebase | `lib/firebase/`, Firebase config, `pubspec.yaml` Firebase dependencies, `android/`/`ios/` Firebase setup |
| training_plan | `lib/training_plan/` on `main` and on `feature/#71_create_training_plan_page` |
| pages / UI | `lib/pages/`: what is real UI and what is a stub |
| tests | `test/`, `test_utils/`, `integration_test/`: coverage and the mock and DI patterns |
| build / CI | `.github/workflows/`, `android/`, `ios/`, `web/`, `windows/`, `linux/`, Gradle and JDK versions, Husky |
| feature branch | Full diff `main...origin/feature/#71_create_training_plan_page`: what is worth keeping |

## 8. Module audit results (step 1, 2026-11-30)

Seven read-only subagents audited the code, one per module. They ran nothing (Flutter is not on the WSL PATH), so "fails" means "very likely fails". **All seven support "start new"; none overturns it.**

### Per module

| Module | State | Main problems | Worth carrying |
|---|---|---|---|
| core (251 lines) | Works on the happy path | Nothing in startup is awaited (`app_utils.dart:11-22`). A failed Firebase init is only logged, then `setupCurrentUser` hits `late _auth`. A failed sign-in leaves `user$` waiting forever. The user can be set only once (`late final` + `Completer`), so logout is impossible. Seeding is check-then-set, not a transaction. Button labels double as route names. `JsonSerializable.toJson()` returns `{}`. | Seeding a default plan per `uid` (in a transaction). Generic data layer plus domain JSON conversion (use `freezed`/`json_serializable`). `localization.dart` as a feature inventory. |
| firebase (~140 lines) | Minimal | Only `exists`/`set`/`get`; no update, delete, query or stream. No security rules in the repo (`firestore.rules`, `firebase.json` missing). Errors are swallowed or rethrown without a message. `firebase_options.dart` throws on Linux and Windows. Client configs and API keys are committed (low risk; rely on rules and App Check). | The Firebase project: re-run `flutterfire configure`, don't copy files. The `plan-entries/{uid}` layout. |
| training_plan | `main`: models only, broken. Branch: works, rough | `main`: `toJson` wraps the data in a key `fromJson` doesn't read, so nothing round-trips. Branch: `comment` is read as a required `String` and throws on `main`-era documents; `addEmptyPlanEntry` passes arguments in the wrong order (`training_plan.controller.dart:64`); `TrainingPlanService` exists only via `Get.put` in a widget field; `TrainingPlan.id` is never saved. Weight and reps are free text (`"20kg"`, `"5x6"`). Seed key `trainingplan1` vs constant `trainingPlan1`. | Vocabulary `TrainingPlanList → TrainingPlan → TrainingPlanEntry {exerciseName, weight, repeats, comment}`. The branch's symmetric JSON and value equality as a reference. The controller operations (select, add, update, remove) as a spec. |
| pages (~240 lines) | Almost all stubs | Calendar is two buttons; Training Day, Period, Exercise and Statistics are "... Screen" text. **No calendar logic, no calendar package, no `DateTime` in `lib/` on either ref.** `home.dart` shows "Hello , ..." on error. Material 2 leftovers (`primarySwatch`, `BottomNavigationBar`, `Colors.blueAccent[800]` is null). | The four-tab layout (Home / Calendar / Plans / Stats). |
| tests | 11 cases on `main`, 20 on the branch | Under 15 % of lib files have real tests; no model has a JSON test. The widget test and the navigation tests only check that nothing crashes. Global service lookup forces register-before-construct and leaks registrations (`connectToMockDatabase()` is never undone). Branch: the controller tests share one instance; one test passes for the wrong reason (`:117-127`); duplicate test name (`:177`); `TrainingPlanTable` calls an unstubbed mock, so its integration test is likely red. Integration tests never sign in; `startApp` skips `setupAppUtils`, which is why `-d linux` runs despite `firebase_options` throwing there. | The `Given` fixture builder, the `navigate.dart` helpers, the behaviour specs from the controller and user-service tests, the Xvfb CI recipe. |
| build / CI | Out of date on every platform | `build.yml` uses `upload-artifact@v1`/`download-artifact@v1`, which GitHub now rejects; `create-release@v1` is archived. The format step can't fail. Xvfb starts without a wait. Android: AGP 7.1.2, Gradle 7.4, Kotlin 1.6.10, imperative `apply plugin` (removed in current Flutter), `applicationId com.example…`, release signed with the debug key. iOS 9.0 / macOS 10.11 targets (Firebase needs iOS 13+ / macOS 10.15+); no Podfile. `stable` is an older `firedart` app, nothing to salvage. | The three-workflow split (analyze / test / release) with v4 actions and `--set-exit-if-changed`. `analysis_options.yaml` (`strict-casts`, `strict-raw-types`). |
| feature branch (38 commits) | Merges cleanly | `main` has no commits since the merge base, so it fast-forwards. It leaves the app half-migrated: `rxdart` is still used, and `calendar.dart` still calls `pushNamed` with no route table, so Training Day and Period are unreachable; the integration tests for them were deleted. Debounce workers leak (registered on every build), `UniqueKey()` loses focus, the future is created in `build()` so Firestore is re-fetched on every rebuild, whole-document writes are fire-and-forget, and there are deep `package:get/.../src` imports. | The UX: plan picker, inline-editable grid, add row, delete with confirmation (`DeleteDialog(subject, onConfirm)`), empty state, debounced auto-save. The 12 controller test scenarios as a spec. |

### Corrections to earlier sections

- **Platforms (section 3, README):** Android, iOS, macOS and web are configured. Windows and Linux are not: `firebase_options.dart` throws there, and the Linux build has no plugins. The README should say "Android, iOS, macOS, Web".
- **Integration tests on Linux** (`CLAUDE.md` command) work only because they never initialise Firebase. Any future integration test that needs Firebase needs the emulator or a fake.
- **New bugs not in section 2:** the seed-key mismatch, the `main` models that don't round-trip, the branch's missing-`comment` load failure and its argument-order bug, and the unreachable pages on the branch. No ticket covers them; a rewrite makes them moot.

### Carry-over list for the rewrite

1. **Domain:** plan list → plan → entry, plus the calendar-day assignment that was never built. Model weight and reps as numbers with units and sets × reps, not strings.
2. **Data:** per-user data keyed by `uid`, default plan seeded on first sign-in.
3. **UX:** the four tabs, the editable plan grid, delete confirmation, debounced auto-save.
4. **Specs:** the controller and user-service test scenarios.
5. **Tooling:** the workflow split, the lint config, `CONTRIBUTING.md`.

Everything else (GetIt and GetX DI, `ControllerRegistry`, startup bootstrap, routing by label, page widgets, native platform scaffolds) gets regenerated or rewritten.

## 9. Phase 0: environment and project setup (draft, 2026-11-30)

The rewrite gets run like a real project, so it can also serve as a portfolio piece: tickets first, checks shift left, and every change goes through a PR. Steps 6–8 of section 7 resume after this phase.

| Step | Goal | Output |
|---|---|---|
| 0.1 | **Toolchain.** Install the Flutter SDK (3.50.x, which ships Dart 3.14, so no separate Dart install), the Android SDK and an emulator, Chrome for web, Node with the Firebase CLI and `flutterfire_cli`, and JDK 17+ (21 is already installed in WSL) for Gradle and the Firebase emulators. Changes outside the repo, so it needs your go first. | `flutter doctor` is clean for Android and web |
| 0.2 | **New repository** on GitHub: protected `main` (PR only, required checks, linear history), issue and PR templates, labels, an `MVP` milestone, a project board. Move `GLOSSARY.md`, `docs/adr/`, `docs/mvp-scope.md` and `docs/module-design.md` into it. | Empty Flutter app (`flutter create`, Android + web only) with docs, `CONTRIBUTING.md`, `CLAUDE.md` |
| 0.3 | **Tickets.** One issue per setup step, plus the MVP features from `docs/mvp-scope.md` (auth, calendar, day table, progression, catalog/rename/merge, security rules), each with acceptance criteria. | Issues in the `MVP` milestone and on the board |
| 0.4 | **Local shift-left checks.** Git hooks with a hook manager committed to the repo: pre-commit `dart format --set-exit-if-changed` and `flutter analyze`; commit-msg checks the `#<issue> - type(scope): …` format; pre-push runs unit and widget tests. A strict lint set. | Hooks that work after one setup command, documented in `CONTRIBUTING.md` |
| 0.5 | **CI pipelines** (GitHub Actions, current action versions): format + analyze, unit and widget tests with coverage, Firestore rules tests and integration tests against the Firebase emulators, web and APK builds. Dependabot for pub and actions. | Required status checks on `main` |
| 0.6 | **Firebase.** New project (or dev + prod pair), `flutterfire configure`, `firestore.rules` and `firestore.indexes.json` in the repo, emulator config for local runs and CI. | App starts against the emulators |
| 0.7 | **Delivery.** Web deploy to Firebase Hosting (preview channel per PR, live on merge to `main`); signed APK as a release artifact on tags. | Live web URL, release workflow |
| 0.8 | **Claude Code setup for the new repo.** `CLAUDE.md`, plus Claude hooks (e.g. format on edit). | Agent works inside the same checks |
