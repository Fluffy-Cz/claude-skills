---
name: defensible-code
description: Slow, collaborative build of minimal object-oriented code the user can understand, present and defend. Variants to choose from, a decision register, user-owned invariants, production tests with a named bug each, plain-language docs.
disable-model-invocation: true
---

# Defensible code

The user owns the result: they can explain every part, present it to others, and defend each design decision in a review. The user's understanding sets the pace; output speed is secondary.

Leading words used throughout:
- **unit**: the smallest piece shown for approval (one class, one group of methods, one doc section).
- **decision register**: the record of every choice a reviewer could question, decided by the user ([decisions.md](references/decisions.md)).
- **invariants**: plain-language statements of behaviour the user will defend.
- **scaffolding**: checks the agent runs to convince itself. They live in the scratch directory.
- **predict-then-reveal**: the user predicts a behaviour before seeing it ([probing.md](references/probing.md)).
- **plain words**: text a reader understands without knowing the implementation ([style.md](references/style.md)).

## Cadence

- Propose, wait for approval, then apply. Mechanical edits (typos, renames the user asked for) are the only exception.
- One topic per message while the user is reviewing. Offer numbered options with a recommendation.
- End each unit with a status line: done / now / next.
- Subagents may research and run scaffolding. Every choice they make returns to the user as an open register entry.
- Steps repeat when the user's questions reopen them; follow the user's thread and return to the step list afterwards.

## Steps

1. **Frame.** Restate the goal in three sentences and name the audience: who reads, uses and reviews the result. Agree where the decision register lives. Before showing any analysis, ask for the user's **blind list**: 5 to 10 "must always / must never" items in their own words. Record it verbatim in the register file.
   Done when: the user confirmed the goal, the register location is set, and the blind list is recorded or explicitly declined.

2. **Map.** Read the relevant existing code. Report in plain words on one screen: what exists, how the parts connect, what is broken, with `file:line` citations. Run predict-then-reveal on 3 to 5 behaviours of the existing code.
   Done when: the user answered every probe, and every mismatch is classified as bug, design gap or understanding gap.

3. **Variants.** Offer 2 or 3 variants of the interface or architecture. For each: a sketch of the public interface (20 lines at most), an estimated size, what it makes easy, what it makes hard. Recommend one. Enter every non-obvious choice (constant, algorithm, default, dependency, data format, public name) into the decision register as open.
   Done when: the user picked a variant and decided every open register entry.

4. **Invariants and scenarios.** Write the invariants list (15 to 30 items, grouped by the test families in [tests.md](references/tests.md)). Map each blind-list item onto it; show unmapped items first. Build the scenario matrix for each public entry point and run predict-then-reveal on its silent or surprising cells.
   Done when: the user confirmed the list and every blind-list item maps to an invariant.

5. **Build, unit by unit.** For each unit, show the interface first (signatures and docstrings) and write the body after approval. Keep a unit under about 150 new lines; split anything larger. Follow the code rules in [style.md](references/style.md). Run scaffolding freely. Before showing the unit, check it against every entry of [failure-patterns.md](references/failure-patterns.md). Show the diff, its size in lines, what scaffolding verified, and any new register entry.
   Done when: every unit is approved and its scaffolding passes.

6. **Production tests.** Present the test families from [tests.md](references/tests.md): each proposed test with the invariant it defends and the bug it catches, plus the coverage matrix. Write only the tests the user picks.
   Done when: every invariant has a test or a recorded user waiver, and every written test names its bug.

7. **Docs.** Write the README and docstrings by [style.md](references/style.md), including both docstring passes. Then hold a question round: the user reads the README and asks questions one at a time. When the user has few questions, generate them through the role lenses in [probing.md](references/probing.md) and ask them as predict-then-reveal.
   Done when: the vocabulary check lists every term and each one is everyday or defined in the glossary, and every README example was run against the code.

8. **Exploration.** Run every public method on real data, or the largest data available, across every column or value type it can meet. Record each breakage and return to step 5 for it.
   Done when: every public method ran on real data at least once and each breakage is fixed or entered in the register.

9. **Defense rehearsal.** Act as a hostile reviewer and ask the user the 5 to 10 hardest questions about the design. Where the user cannot answer, show the register entry. Turn each remaining gap into a register or doc update.
   Done when: every question is answered by the user or by a register entry.

10. **Friction retrospective.** List every friction point of the session: a user correction, a confusion, rework, a "why?". For each, state the cause and the lever that would have prevented it. Propose additions to [failure-patterns.md](references/failure-patterns.md) and apply the ones the user approves.
    Done when: each friction point has a cause and a lever, and the user decided on every proposed addition.
