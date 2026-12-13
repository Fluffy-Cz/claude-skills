# Tests

## Two kinds

- **Scaffolding**: what the agent needs to trust its own work. Probes, development-time brute-force comparisons, tests of private helpers, exact message wording, intermediate states, performance measurements. They live in the scratch directory. The unit report summarises what they verified.
- **Production tests**: defendable tests that enter the codebase. A production test names the plausible bug it catches, and that bug breaks one of:
  - the public contract;
  - an invariant the user confirmed;
  - a bug that really happened;
  - the correctness of a tricky algorithm (an oracle test).

## Families

1. **Contract**: the promises of the public API, as a user observes them.
2. **Invariants**: properties that hold across inputs (splits never overlap, statistics come from the whole selection, a save/load round trip returns identical results).
3. **Failure modes**: wrong input raises a clear error at the boundary where it enters.
4. **Regression**: one test per bug that really happened, named after the bug.
5. **Oracle**: a tricky algorithm compared with a simple brute-force version on small inputs.
6. **End to end**: an example or a full pipeline on fixture or real data.

## Presenting tests to the user

Per family: one line on why the family exists, then a table:

| Test | Invariant | Bug it catches | Cost |
|---|---|---|---|

Keep the presented list to 15 to 40 rows; group similar tests into one row with a count.

Guards against review fatigue:
- **Blind list first.** Show the blind-list mapping above the families: each item of the user's blind list with the tests that cover it. Unmapped items come first, marked.
- **Invariants, then tests.** The user reviews the invariants list; test bodies follow from it.
- **Coverage matrix.** Invariants as rows, families as columns. Empty cells stay visible.
- **Cut rule.** Cut a test that names no bug. When two tests catch the same bug, keep the cheaper one.

## Test code

One behaviour per test. Test names read as sentences. Shared fixtures for shared setup.
