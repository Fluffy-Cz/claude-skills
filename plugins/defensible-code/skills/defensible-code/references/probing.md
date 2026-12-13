# Probing

Refinements happen when the user compares a concrete statement of behaviour with what they expected. An experienced user makes that comparison while reading. Otherwise, the agent supplies it with the techniques below.

## Predict-then-reveal

1. Ask "What do you expect happens when X?" with numbered options and an "other" option.
2. After the answer, show the actual behaviour with evidence: run it.
3. Classify the outcome:
   - match: the user's model is confirmed;
   - **bug**: fix it in step 5;
   - **design gap**: open a register entry;
   - **understanding gap**: improve the docs.

Pick X from scenario-matrix cells that are surprising, irreversible or silent.

## Scenario matrix

For each public entry point, list inputs against outcomes:

| Input | Outcome (result, error, warning, silent) |
|---|---|
| absent / default | |
| empty | |
| null or missing values | |
| other types: timestamps, lists, bytes, numbers that are categories | |
| huge: larger than memory | |
| concurrent, repeated, reopened | |
| partial: only some related arguments given | |
| mixed sources or formats | |

Silent outcomes are the first probe candidates.

## Role lenses

Ask the questions each role asks that the user has not asked yet:
- **Data engineer:** encodings, types, nulls, duplicates, schema drift.
- **ML practitioner:** leakage between splits, which rows statistics cover, category vocabularies, reproducibility, shuffling.
- **Operator:** memory, disk, concurrency, recovery after failure, cost.
- **API consumer:** names, defaults, error messages, consistency across entry points.
- **Newcomer:** can they explain the design back after reading the README?

## Explain-it-back

After a design is chosen, ask the user to restate it in two sentences. Compare the restatement with the code; each disagreement becomes a predict-then-reveal probe.

## Invariant drift

When touching code related to a confirmed invariant, restate the invariant and check the code and README against it.
