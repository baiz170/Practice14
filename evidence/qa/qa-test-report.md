# Booking duration regression QA report

Ibrakhim Razyyev · Participant 2 · Test Engineer

KBTU Software Engineering team practice · 1 December 2026 (Almaty time)

## Revisions and tracking

- `main` baseline and PR #2 merge commit `4e49718338047afb44bb7b471ff736bbea32fdae`.
- Tested revision `6802e1049b70d7bbd2173cc1064ff9a255cff1d9` on `test/duration-regression`. This evidence records the checks made against that revision.
- The QA work is tracked in [Issue #3](https://github.com/baiz170/Practice14/issues/3), assigned to `ibra-0`, and proposed in [QA PR #4](https://github.com/baiz170/Practice14/pull/4).
- The developer's feedback change was tracked in [Issue #1](https://github.com/baiz170/Practice14/issues/1) and merged in [PR #2](https://github.com/baiz170/Practice14/pull/2) before this independent QA review. The visible PR discussion contained no recorded reviews when inspected. This report validates the merged behavior after the fact.

## Commands and results

macOS 15.7.3 arm64, Apple Git 2.39.5, Node.js 26.13.0, npm 11.20.0, Vitest 5.1.0, ESLint 9.12.0, TypeScript 5.6.3, and Vite 7.3.7. The browser run used Playwright 1.57.0 and Chrome 158.0.8127.88.

`npm ci` installed 301 packages from the checked-in lockfile in the QA copy and exited 0. The first run used the two directories exactly as checked out. The next two runs used a temporary copy with the tracked `project /src` tree copied next to `project/package.json`. The copy was compared with the checkout before verification.

| Command | Baseline, checkout layout | Baseline, assembled copy | QA commit, assembled copy |
| --- | --- | --- | --- |
| `npm run test` | BLOCKED · 0 tests collected, exit 1 | PASS · 57 passed, 0 failed, exit 0 | PASS · 60 passed, 0 failed, exit 0 |
| `npm run lint` | Exit 0 · application sources outside this run | PASS · exit 0 | PASS · exit 0 |
| `npm run typecheck` | FAIL · TS18003, exit 2 | PASS · exit 0 | PASS · exit 0 |
| `npm run build` | FAIL · unresolved `/src/main.tsx`, exit 1 | PASS · exit 0 | PASS · exit 0 |
| `npm run test -- --reporter=verbose` | — | — | PASS · 60 named cases passed, exit 0 |

Captured stdout and stderr with exit codes. Logging disabled terminal colors and replaced machine-specific workspace prefixes with placeholders. [Install](logs/install.txt) · [Checkout-layout baseline](logs/baseline-as-checked-out.txt) · [Assembled baseline](logs/baseline-assembled.txt) · [QA verification](logs/verification.txt)

The following commands reproduce the assembled layout from either checked-out revision in a fresh temporary directory.

```sh
qa_repo="$(git rev-parse --show-toplevel)"
qa_dir="$(mktemp -d)"
cp -R "$qa_repo/project/." "$qa_dir"
cp -R "$qa_repo/project /src" "$qa_dir/src"
cd "$qa_dir"
npm ci
npm run test
npm run lint
npm run typecheck
npm run build
```

## Test matrix

The schedule uses Room B-204, a fixed current time of 09:00 (`540`), and an existing booking from 10:00 to 11:00 (`600–660`). The room is unblocked unless specified. The requested intervals are after 09:00. Duration boundary inputs use the free slot starting at noon so an overlap cannot explain their result.

| ID | Input (minutes after midnight) | Expected | Actual | Result and coverage |
| --- | --- | --- | --- | --- |
| T1 | `720–720` (0 min) | Unavailable | Start time must be earlier than end time. | PASS · existing |
| T2 | `720–780` (60 min) | Available | `available: true` | PASS · existing |
| T3 | `720–840` (120 min) | Available | `available: true`; browser displayed **Available** | PASS · existing and UI |
| T4 | `720–841` (121 min) | Unavailable with the requested duration, limit, and next action | The result and browser displayed the message quoted below. The optional explanation recommended shortening the slot. | PASS · existing, new integration case, and UI |
| T5 | `720–870` (150 min) | Unavailable | The result reported 150 minutes, the 120-minute maximum, and how to shorten the slot. | PASS · new |
| T6 | `550–600`, then `660–720` | Both adjacent slots available | Both returned `available: true`; browser displayed **Available** for `660–720`. | PASS · existing and UI |
| T7 | `630–700` | Unavailable because of the existing booking | The rejection identified Intro to Algorithms — Lecture (10:00–11:00). | PASS · existing |
| T8 | `720–780` with `blocked = true` | Unavailable because the room is blocked | Room B-204 is currently blocked and cannot be reserved. | PASS · existing and UI |
| T9 | Check free, overlapping, and invalid requests against fixture snapshots | Before and after contents match | Fixture assertions passed. The fixture’s Git blob is `17d625c53e38ea83c19c64f7a964ee4261b30859` in both revisions. | PASS · existing and Git comparison |
| T10 | `720–841`, `720–840`, `720–841` | Rejection, availability, then the same rejection and guidance | Both 121-minute requests returned the quoted message and the intervening 120-minute request was available. The browser reproduced the sequence. | PASS · new and UI |

> Requested duration is 121 minutes, which exceeds the 120-minute maximum. Please shorten your time slot to 120 minutes or less.

The existing 57 tests cover T1–T4 and T6–T9. `project /src/lib/availability.test.ts` adds T5 and T10. `project /src/lib/explain.integration.test.ts` passes the real T4 rejection into the optional explanation and checks for the limit and actionable correction. The diff contains only added assertions in those test files and this report’s evidence.

## Browser evidence

The Vite production build ran locally with `npm run preview -- --host 127.0.0.1 --port 4173 --strictPort`. Playwright submitted the form, verified the visible text and the existing booking marker, and captured the actual page. The browser used a fresh profile and blocked external assets. [Browser command output](logs/ui-verification.txt)

| Scenario | Capture |
| --- | --- |
| 12:00–14:00, room unblocked | [120 minutes · Available](screenshots/120-minute-valid.png) |
| 12:00–14:01, room unblocked | [121 minutes · Unavailable](screenshots/121-minute-invalid.png) |
| 12:00–14:01, optional explanation expanded | [Duration feedback and next action](screenshots/duration-feedback.png) |
| 11:00–12:00, starts when the existing booking ends | [Adjacent interval · Available](screenshots/adjacent-interval.png) |
| 12:00–13:00, room blocked | [Blocked room · Unavailable](screenshots/blocked-room.png) |

## Defect and QA conclusion

The clean-checkout setup is defective. The two tracked directories are `project` and `project ` (with a trailing space). The former contains the Node project configuration and looks for `src` under its own root. The latter contains `src`. This layout predates PR #2 and blocks the normal test, typecheck, and build commands. The successful checks used the temporary assembly described above. The developer was notified in [the QA issue discussion](https://github.com/baiz170/Practice14/issues/3#issuecomment-7319969425).

All ten duration and availability scenarios passed in the assembled project. A teammate should review the test changes, the browser captures, and the checkout setup defect before merging the QA pull request.
