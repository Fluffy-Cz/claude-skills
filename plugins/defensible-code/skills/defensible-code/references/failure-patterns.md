# Failure patterns

The self-review list for step 5 and step 7. Check every unit, every document and every commit message against each pattern before showing it.

1. **Vocabulary leak.** An implementation word appears in user-facing text. Check: the vocabulary check in [style.md](style.md).
2. **Overloaded word.** One word carries two meanings (for example "bucket" for a hash range and for a storage group). Check: each glossary term maps to one concept.
3. **Formula first.** A rule is given as a formula before an example. Check: the README order in [style.md](style.md).
4. **Silent default.** A constant, algorithm or default that has no register entry. Check: every literal and default parameter in the diff.
5. **Unstated invariant.** Behaviour depends on something the user assumed but never confirmed (for example, statistics depending on how a split is made). Check: the behaviour maps to a confirmed invariant.
6. **Workaround.** Code that patches around a cause: type coercion at a call site, a special case for one caller, an exception swallowed. Check: "would the user defend this line in a review?"
7. **Outrunning.** A unit above the size budget, or several decisions in one message. Check: line count and the number of open register entries in the message.
8. **Doc drift.** A README or docstring claim not re-verified after the code changed. Check: rerun the README examples.
9. **Imagined data.** Behaviour verified only on synthetic data. Check: step 8 covers it.
10. **Silent failure.** An error that disappears (`except: continue`, a skipped item without a log line). Check: every exception handler and filter in the diff.
11. **Private context.** Code, a docstring, a comment or a commit message refers to something the reader cannot see: files that exist only on the user's disk, the conversation, steps planned for later. Check: the repository-only test in [style.md](style.md). When the sentence fails, question the code behind it as well: code that serves only private context goes too.
12. **Dangling pointer.** A reference leads a stranger nowhere: "README §1.5" in a repository with several READMEs, a section that does not exist, or a target that arrives in a later commit. The author never notices, because they know what is meant. Check: list every pointer, then confirm by script that its target is named in the same file, exists, and is already part of the series at that commit.
13. **Unproven claim.** A sentence praises the work or covers more cases than were checked ("each usable and tested on its own"). One counterexample makes a reviewer doubt the true sentences around it. Check: the claim test in [style.md](style.md).
14. **Parallel mechanism.** New code does a job an existing mechanism already does, or sends one of several similar components down a path of its own. Check: for every new function, parameter and class in the diff, name the existing mechanism for the same job. When one exists, reuse or extend it; when the new design must differ, open a register entry that says why.
15. **Unchecked fact.** A message, document or commit states a concrete fact that no command in the session showed: a commit hash, a line or row count, a path, a section or version number, "X works" or "X cannot". Check: point to the command output behind each such fact; run it now, or mark the fact as unverified.
16. **Untested command.** A command handed to the user changes data or history, and what it touches was not checked. Check: a dry run or a read-only inspection first; name any part that was not tested.
