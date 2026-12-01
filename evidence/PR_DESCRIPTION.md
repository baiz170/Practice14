## Improve duration validation feedback

### Problem
The message for requests longer than 120 minutes only stated the limit; it did not tell the user how to fix the request.

### Changes
- `project /src/lib/availability.ts`: appended "Please shorten your time slot to 120 minutes or less." to the >120-minute reason.
- `availability.test.ts`, `practice12.test.ts`: updated the two exact-string assertions for the new text (no assertion removed or weakened).
- Availability decision logic and booking fixtures are untouched; the prefix "exceeds the … maximum" is kept so `explain.ts` still matches it.

### Related issues
Closes #1. Related to #2 (regression test for the new message is Issue #2 / QA).

### Verification (actual runs, 2026-12-01)
| Check | Baseline (main) | This branch |
|---|---|---|
| npm run test | 57/57 pass | 57/57 pass |
| npm run lint | exit 0 | exit 0 |
| npm run typecheck | exit 0 | exit 0 |
| npm run build | exit 0 | exit 0 |

Logs: `evidence/baseline-tests.txt`, `evidence/after-tests.txt`.
Before/after UI (09:00 now, 12:00–14:01): `evidence/screenshots/`.

### Risks
Unintended change to duration validation or availability behaviour. Existing tests (120 valid, 121 rejected) pass.

### Review requirements
- Verify exactly 120 minutes remains valid and 121 unavailable.
- Confirm bookings are not mutated.
- Inspect the before/after screenshots.

Human approval is required before merging. Author does not self-approve.
