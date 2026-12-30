# Patch reading log

Historical checkpoint: 2026-12-08. A revision below identifies what we read, not
necessarily the latest patch or committed implementation. Check the linked thread
and target source before making a current-status claim.

## Discussed proposals

| Proposal | Reading checkpoint | Main lesson | Evidence level |
|---|---|---|---|
| Parallel apply, twelve-patch series | v28 | Dependency ordering, streaming, memory suspension, FK/unique conflicts, defaults, crash recovery. | Source review plus our runtime reproductions; coverage gate blocked. |
| [Row filters and unchanged TOAST #7188](https://commitfest.postgresql.org/patch/7188/) | v6 | UPDATE becoming INSERT can need unchanged external values absent from ordinary UPDATE WAL. | Discussion/source inspection only. |
| [DirtySnapshot lookup race #5151](https://commitfest.postgresql.org/patch/5151/) | v21 | Index candidates and heap visibility can disagree under concurrent updates; MVCC/SSI compatibility matters. | Source inspection; performance figures were reviewer reports. |
| [Subscriber message hook #7092](https://commitfest.postgresql.org/patch/7092/) | v10 two-patch series | Subscription option, pgoutput message request, extension hook, transaction handling, and replay safety. | Discussion/source inspection only. |
| [Conflict history #6696](https://commitfest.postgresql.org/patch/6696/) | v97; earlier v66 and v86 compared | Transactional history versus server logs; ERROR handling; prepared-transaction lock cycles. | Discussion/source inspection only. |
| [Per-table resync #7126](https://commitfest.postgresql.org/patch/7126/) | v15 base patch | Reuse initial synchronization for an existing table; safe truncation, worker stopping, slot/origin cleanup. | Discussion/source inspection only. |
| [Multi-insert apply #7104](https://commitfest.postgresql.org/patch/7104/) | v1 WIP | Batch subscriber heap writes; distinguish actual code from cover-email intent. | Source inspection; benchmarks attributed to author. |
| [Exported-snapshot race #7760](https://commitfest.postgresql.org/patch/7760/) | v1 fix and reported test/review | Slot-to-exporter xmin handover must have no cleanup-protection gap. | Source inspection; reproduction reported by author/reviewer, not run by us. |
| [Abort statistics #7777](https://commitfest.postgresql.org/patch/7777/) | Initial proposal; v2 availability noted | Publisher-side decoded work for aborted transactions, including streamed transactions. | Concept discussion; detailed revision review pending. |
| [Conflict-table discovery #7778](https://commitfest.postgresql.org/patch/7778/) | Thread through v5 documentation follow-up | Proposal narrowed from psql display columns to documenting catalog queries. | Brief discussion; detailed walkthrough pending. |

## Corrections that must survive future summaries

- Conflict-history v97 does not save ERROR-level conflicts in a separate
  committed table transaction. Earlier revisions attempted that and were changed.
  Those errors remain server-log-only.
- v86's proposed timeout-based conflict-table lock handling must not be
  attributed to v97. The examined v97 still documents a two-phase lock-queue
  stall that can require cancelling a waiting session.
- The per-table resync base patch requires the subscription disabled and workers
  stopped. It truncates the selected subscriber table; it is not an online merge.
  Partitions were excluded from the base patch, with separate follow-up work.
- Multi-insert v1 buffers the first row and lacks the cover email's
  volatile-default eligibility check. Do not claim the email and implementation
  exactly match.
- The exported-snapshot fix operates in ReplicationSlotRelease during slot
  creation. That release neither drops the slot nor ends the exporting snapshot.
- Abort statistics are publisher-side counters, not measurements of subscriber
  rollback CPU or memory consumption.
- All performance numbers discussed from mailing-list experiments are reported
  measurements, not independently reproduced benchmark results.

## Exact source anchors

### Parallel apply

The personal review commit is
[`1fedf6d6cf789a49b0a12da28f26d8bdb74dee39`](https://github.com/maheshk114/postgres/commit/1fedf6d6cf789a49b0a12da28f26d8bdb74dee39).
It includes the original patches and preserved evidence, not product fixes.
See the report and reproduction links in README.md for individual verdicts.

### TOAST and lookup

- [TOAST v6 attachment](https://www.postgresql.org/message-id/attachment/202958/v6-0001-Log-unchanged-out-of-line-columns-for-row-filtere.patch)
- [MVCC lookup v21 attachment](https://www.postgresql.org/message-id/attachment/207720/v21-0001-Find-tuples-to-update-or-delete-during-apply-usi.patch)

### Custom messages

- [v10 callback XID patch](https://www.postgresql.org/message-id/attachment/209625/v10-0001-Add-an-xid-argument-to-the-logical-decoding-mess.patch)
- [v10 subscriber hook patch](https://www.postgresql.org/message-id/attachment/209626/v10-0002-Add-a-hook-for-handling-logical-messages-on-subs.patch)

The examined version requests messages only from PostgreSQL 20+ publishers and
not from tablesync workers. Transactional handler database changes participate
in the apply transaction; external side effects still need replay-safe design.

### Conflict history

- [v97 attachment](https://www.postgresql.org/message-id/attachment/209846/v97-0001-Record-logical-replication-conflicts-in-the-conf.patch)
- [v86 two-phase lock handling, including the timeout](https://www.postgresql.org/message-id/attachment/207634/v86-0002-Avoid-stalling-apply-on-the-conflict-log-table-w.patch)
- [v66 separate-transaction error logging design](https://www.postgresql.org/message-id/attachment/201172/v66-0002-Perform-conflict-log-tuple-insertion-directly-in.patch)
- [Author's decision to exclude ERROR-level conflicts](https://www.postgresql.org/message-id/CAFiTN-su6+fvQWtHWOvq3X0QZ7mvzcyR4OdkGewS=oh0tni60A@mail.gmail.com)

The latest follow-up plan to restore ERROR-level table logging was not established
in our reading. Do not convert an unspecified "follow-up" into a promised feature.

### Resynchronization

- [v15 base patch](https://www.postgresql.org/message-id/attachment/208448/v15-0001-refresh-table.patch)
- [Original motivation and workarounds](https://www.postgresql.org/message-id/CAA36mso9zgvMVr4UNHMMAQyU-dQy33EqxjZ=yEDG8SAB6yYDJw@mail.gmail.com)

Refresh truncation commits before a later tablesync copy. Failure of that copy
does not restore the pre-refresh contents. The main slot remains; stale
per-table synchronization resources are cleaned up.

### Multi-insert

- [v1 attachment: five files, +378/-2](https://www.postgresql.org/message-id/attachment/198805/v1-0001-WIP-Multi-insert-for-logical-replication-apply.patch)
- [Proposal, review, and author response](https://www.postgresql.org/message-id/flat/CALj2ACXGhzRSVpMwkFX0mwvkhDdFwnPLzTXYrtRFHcGGxo6XhA@mail.gmail.com)

Hayato Kuroda questioned the complexity/benefit tradeoff and small-batch cost.
The author reported improved crash recovery and physical-standby catch-up with
little overall apply-time change, and agreed a dedicated multi-insert wire
message could simplify the design. That alternative was discussion, not part of
the v1 code examined.

### Snapshot correctness

- [Report and reproducer description](https://www.postgresql.org/message-id/CAEQBPGoDOjUPvEbGyHTTmQ5JduNv=jmy4ZwdApo6cZGNYudzFQ@mail.gmail.com)
- [v1 fix: one file, +19/-14](https://www.postgresql.org/message-id/attachment/210349/v1-0001-Clear-PROC_IN_LOGICAL_DECODING-before-dropping-a-.patch)
- [Ajin Cherian's validation report](https://www.postgresql.org/message-id/CAFPTHDbwjBU1Tvf7kSnFH6tbAqV5mos2swaCnZbaNhew6hFTsQ@mail.gmail.com)

### Statistics and discovery

- [Abort-statistics proposal](https://www.postgresql.org/message-id/CAJoZ81syOn8p7ZkCPcSGkW3FGGXPXsd0XTpoY89rB5EK=a_rxg@mail.gmail.com)
- [Abort-statistics v2 attachment](https://www.postgresql.org/message-id/attachment/210604/v2-0001-Add-aborted_txns-and-aborted_bytes-to-pg_stat_rep.patch)
- [Conflict-table discovery discussion](https://www.postgresql.org/message-id/flat/CALDaNm18vRLzXTe1yj=aCn2fW6_ZpX2jxN=LmbF+4a9t6Ga0GQ@mail.gmail.com)

The initial abort proposal counts top-level and subtransaction work and discusses
which decoded change types contribute bytes. Verify the chosen revision before
treating those details as a released statistics contract.
