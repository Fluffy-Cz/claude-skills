# Code and documentation style

## Code

- **Minimal size.** Write the smallest code that meets the invariants. Report the line count with every unit. Prefer deleting to adding.
- **Reuse first.** Before adding a function, parameter or class, find the mechanism the codebase
  already has for the same job and extend it. Similar components go through the same rules.
- **Object-oriented.** A class holds state and the behaviour that belongs to it, with one responsibility. Compose classes; keep stateless helpers as module functions. Introduce a class hierarchy once two implementations exist.
- **Names** come from the user's domain vocabulary and the README glossary. One word has one meaning across code and docs.
- **Technical commentary** sits directly above the critical lines it explains, one to three lines long.

## Docstrings

Layered, from shallow to deep:
- **Module:** a short overview: what the module provides, its main classes, and pointers to the methods that hold the detail.
- **Class:** what it represents and how to use it, five lines at most.
- **Method:** what it does, its arguments, return value and raised errors. Detail lives here.

Content: state what the thing is and does, in positive statements. Reasons, history and rejected alternatives belong in the decision register. A reason documented elsewhere in the codebase (a README section, a design document) may be referenced by a pointer.

Two passes:
1. Write the docstrings with the code.
2. After the unit is approved, edit every docstring in it:
   - keep statements of what the thing is and does;
   - move reasons and history to the register, or replace them with a pointer to existing documentation;
   - split any paragraph longer than six lines into an overview plus method docstrings.

   Search terms that find candidates: `not`, `no longer`, `unchanged`, `instead`, `previously`, `used to`, `because`, `legacy`, `old`, `original`.

## What the text may mention

Docstrings, comments and commit messages are read by someone who has the repository and nothing else. **Repository-only test** for each sentence: could that reader understand it and check it with the repository alone? If it needs the user's disk, the conversation or the plan, remove it.

Search terms that find candidates: `retired`, `later`, `for now`, `as discussed`, `local`, and the names of files that version control does not track.

Removing such a sentence is half of the fix. Look at the code it described: a line that can only be explained with private context has no reason to exist for this reader. Show it to the user, run the checks on a clean checkout without it, and propose to delete it.

**Claim test** for each sentence that remains:
- Does it describe or judge? Keep descriptions. Cut judgements of quality (`clean`, `robust`, `simple`, `well tested`): the reader forms that opinion from the code.
- Does it cover every case it names? `each`, `every`, `all`, `only`, `always` and `never` are claims about all cases. Look for a counterexample in the code; on finding one, narrow the sentence or cut it.

**Commit message:** what changed and why, short. The "how" stands next to the code, where the person changing it will look.

A message is frozen once committed. Each sentence must describe this commit's change. Cut sentences about code the commit does not touch (for example "the existing models use the old class"): they turn wrong when that code changes, the docstring or config usually states them already, and next to the new code they read as an old-versus-new comparison. Such facts belong in a file that can change along with the code.

For a generated file, the message names the command that regenerated it and the entries this change adds. It does not explain other rows that change: the command produces the whole file from the code, so rerunning it explains them. A sentence such as "the committed file was already out of date" describes the old file, not this change, and judges an earlier commit.

## Commit series

Cut the series so that each commit can be read and tested alone:
- The design document comes first. Code that points to it follows.
- A module arrives in the same commit as its test. When the test needs something from a later commit, the module belongs there too.
- Changes to existing shared files come before the new files that rely on them.
- Run the checks on every commit in a clean clone, on top of the previous one.

### Rewriting history

- Build a rebase, squash or reorder in a separate clone, never in the user's working
  repository. Keep a backup branch before each rework.
- Show each rewritten commit for review before going on. Fold a fix into its commit:
  `git commit --fixup=<sha>`, then `GIT_SEQUENCE_EDITOR=: git rebase -i --autosquash <base>`.
- Before handing over, check the working repository read-only: tracked files are clean, no
  untracked path would be overwritten by the new series, and the remote's current sha is known.
- The user publishes: back up the old branch, fetch the result into `FETCH_HEAD`, check the log,
  `git reset --hard FETCH_HEAD`, then push with `--force-with-lease=<branch>:<full sha>`. The
  explicit sha keeps the lease meaningful when a background fetch has moved the remote-tracking
  branch.

## README

Audience: a reader who knows the domain loosely and none of the implementation names.

Order for each concept:
1. What it is for, in one sentence.
2. A worked example with real values.
3. A table of what changes the outcome and what does not.
4. The precise rule or formula, last.

Describe implications the reader will observe ("rows with a missing value are kept unless the list holds `None`") in preference to library mechanics.

**Glossary:** define every term outside everyday programming vocabulary in plain words. When one word carries two meanings, rename one of them in the code as well.

**Vocabulary check** (the completion criterion for docs): list every term the text uses; each must be everyday vocabulary or have a glossary entry. Show the list to the user.

Run every README example and verify every factual claim against the code as scaffolding before showing the README.
