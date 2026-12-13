# Decision register

The register is where reasons live. Code and docstrings state what is; the register states why, so the user can defend each choice. Its location is agreed in step 1; the default is `DECISIONS.md` next to the code it covers.

## What enters

Every choice a reviewer could question with "why this?": constants, algorithms, defaults, dependencies, data formats, public names, error policy, performance trade-offs. Choices made by subagents enter as open entries.

## Entry format

```markdown
### D<n>: <the question, one line>
- Status: open | decided <date> | revisited <date>
- Options:
  - A: <one line> (consequence)
  - B: <one line> (consequence)
- Chosen: <option>, decided by the user
- Why: <one to three lines>
- Evidence: <measurement, run, or file:line>
- Affects: <files, invariants, tests>
```

The blind list from step 1 sits at the top of the file, verbatim.

## Defense rehearsal (step 9)

Questions follow the pattern of a hostile reviewer:
- "Why not the simpler alternative?"
- "What happens when <silent cell of the scenario matrix>?"
- "Which test fails if this line is removed?"
- "Who decided this constant, and on what evidence?"

Ask one question at a time. When the user cannot answer, show the entry. When no entry exists, open one.
