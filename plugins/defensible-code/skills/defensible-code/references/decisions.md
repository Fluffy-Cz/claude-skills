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

## Findings in existing code

When the work exposes an inconsistency in a contract it does not own (two definitions of one
interface, a gap in shared tooling), or relies on a choice reviewers may question (a new
dependency, an engine, a protocol):

1. Explain it from the sources, with `file:line` for each conflicting definition.
2. Open a register entry with the options. Do not patch around it in code (failure pattern 6 in [failure-patterns.md](failure-patterns.md)).
3. Offer to record it in the review document of the work (for example a merge request
   description) as a discussion section. The section compares the alternatives fairly, names the
   weak points (unmeasured assumptions, features not used yet), and ends with the question the
   reviewers must answer.
4. Change code only after the user picks an option.

## Defense rehearsal (step 9)

Questions follow the pattern of a hostile reviewer:
- "Why not the simpler alternative?"
- "What happens when <silent cell of the scenario matrix>?"
- "Which test fails if this line is removed?"
- "Who decided this constant, and on what evidence?"

Ask one question at a time. When the user cannot answer, show the entry. When no entry exists, open one.
