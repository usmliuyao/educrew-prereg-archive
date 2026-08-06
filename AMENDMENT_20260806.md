# Pre-Execution Amendment (2026-08-06)

Status at amendment time: **zero semantic treatment outcomes observed** (only schedule construction and CPU unit tests had run).

1. **Degenerate-pair exclusion**: independent code review (R002 round 1, FAIL) exposed that 22 of the 1,923 frozen near pairs have normalized source and target stems that are identical — for these, "transfer" would equal same-item retesting. The sampling frame is amended to the 1,901 non-degenerate pairs; the 200-pair sample was redrawn with the unchanged method and seed (20260805). Excluded IDs and new SHAs: flagship_run/pair_sample_200_summary.json in the working repository.
2. **Scoring-encoding defect fixed pre-execution**: golds are integer indices in the frozen pair files; the runner now canonicalizes them to letters (fail-closed) before comparison. No outcome data was affected (none existed).
3. **Canary policy upgraded**: fixed 12-gram canary replaced by a frozen three-level policy (hard-fail on contained target stem; quarantine-and-exclude on adaptive n-gram overlap or target-choice containment; quarantines logged for blind adjudication).
4. **A3/A4 now executable**: the runner enforces the approval record (archive commit + prereg SHA) and a passing production-concurrency determinism smoke gate before any main run.

These amendments precede all semantic execution and are disclosed here for the public record.
