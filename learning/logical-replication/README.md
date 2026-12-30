# PostgreSQL logical replication learning notebook

Last updated: 2026-12-30.

This notebook preserves the learning plan, discussion progress, corrected
explanations, and public references from our logical replication study. It is
personal learning material in this fork, not official PostgreSQL documentation
or a proposal to upstream these notes.

## Start here

| Document | Purpose |
|---|---|
| [Portable handoff](HANDOFF.md) | Start on another machine: clone commands, resume prompt, current checkpoint, detailed learning context, and source map. |
| [Roadmap and progress](ROADMAP.md) | Twenty ordered topics, completion criteria, planned exercises, and the next discussion. |
| [Technical notes](NOTES.md) | Explanations worth retaining, especially distinctions that caused confusion. |
| [Patch reading log](PATCHES.md) | Which proposals we discussed, their exact revisions, sources, and unresolved questions. |

## Current checkpoint

- We have discussed initial synchronization, slots and snapshot protection,
  streaming, parallel apply, conflict handling, custom messages, multi-insert,
  cascading replication, and multi-writer consistency.
- Much of that discussion was driven by individual patches. It is not a
  completed, systematic course, and discussion does not imply practical mastery.
- A separate parallel-apply v28 investigation produced runtime evidence. Other
  proposals were discussed and inspected, not independently reproduced unless
  explicitly stated.
- The ordinary INSERT pipeline has been discussed end to end. Module 02 is in
  progress through MVCC, snapshots, isolation, SSI, transaction-status storage,
  and HOT pruning. No course labs have been executed.
- Last topic: a fully removable HOT chain leaves a DEAD root until index cleanup
  permits slot reuse. Next: **how cleanup horizons determine which old versions
  are safe to remove**. See HANDOFF.md for the complete continuation context.

## Resume in a future conversation

Use this prompt:

> Read HANDOFF.md first, then README.md, ROADMAP.md, NOTES.md, and PATCHES.md in the
> [learning notebook](https://github.com/maheshk114/postgres/tree/docs/logical-replication-learning/learning/logical-replication)
> on maheshk114/postgres branch docs/logical-replication-learning (or master after
> the learning PR is merged). Continue from the current checkpoint.
> Explain one topic at a time using a concrete example, then actual code and
> failure cases. Keep released behavior separate from proposed patches.
> Update the progress and references after the discussion; do not mark a topic
> complete merely because it was mentioned.

## Evidence and version rules

1. Select and record a released PostgreSQL version and exact source commit
   before the first hands-on experiment. That released baseline is still pending;
   HANDOFF.md records the development-source revision used for discussion.
2. The fork's `master`, a published patch, and our patched review branch are
   different source trees. Never assume a feature is present just because it
   appears in this notebook.
3. Patch revisions below are historical reading checkpoints. CommitFest status
   and default-branch code can change; recheck before claiming current behavior.
4. Distinguish source inspection, author/reviewer-reported results, and our own
   executed experiments. Only the last category counts as our reproduction.
5. Use illustrative pseudocode only when explicitly labeled. Do not invent
   function names and present them as PostgreSQL APIs.

## Prior parallel-apply evidence

The existing review is preserved separately:

- [Personal review branch](https://github.com/maheshk114/postgres/tree/review/parallel-apply-v28)
- [Driver-adjudicated report](https://github.com/maheshk114/postgres/blob/1fedf6d6cf789a49b0a12da28f26d8bdb74dee39/Features/28/reviews/task-unknown-attempt-1-stage-attempt-1-review-1-astra.md)
- [Reproduction material](https://github.com/maheshk114/postgres/tree/1fedf6d6cf789a49b0a12da28f26d8bdb74dee39/Features/28/reviews/reproduction)

That investigation applied all twelve published v28 patches and reproduced seven
defects. The review coverage gate remained **blocked** because some specialist
reviews did not complete. It was not a clean signoff, and the defects were not
fixed. This documentation branch does not include that patch series.
