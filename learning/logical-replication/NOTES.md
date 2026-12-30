# Technical notes and corrected explanations

These notes summarize discussion through 2026-12-08. They are not exhaustive.
Proposal-specific behavior is identified in PATCHES.md. Confirm the selected
PostgreSQL version before using a detail operationally.

The continuation through 2026-12-21 is preserved in [HANDOFF.md](HANDOFF.md):
the full INSERT pipeline, WAL durability/restart, MVCC, isolation and SSI,
pg_xact, and HOT pruning. Start there when resuming the course.

## 1. Three separate kinds of protection

| Mechanism | What it preserves |
|---|---|
| Snapshot / active transaction xmin | Old heap row versions a reader might still need. |
| Slot data xmin / effective_xmin | A slot's requirement to retain ordinary row versions; temporary during logical initial-snapshot creation in the workflow discussed. |
| Slot catalog_xmin / effective_catalog_xmin | Catalog history needed to interpret decoded records. |
| Slot restart_lsn | WAL needed to resume decoding; not ordinary heap row versions. |

`confirmed_flush_lsn` records consumer-confirmed progress; it is not the same
thing as the oldest WAL still required. Keeping WAL alone does not preserve old
heap versions for COPY.

For a simple row version deleted by committed transaction 100, a cleanup boundary
of 80 prevents removal. If the boundary advances past 100, for example to 120,
the version can become removable. An uncommitted deletion is not removable merely
because of a numeric comparison. PostgreSQL uses wraparound-aware transaction-ID
comparisons, not ordinary integer ordering.

The boundary incorporates active transaction/snapshot requirements and slot
requirements. It is conservative, not a per-row list of readers. Valid data
requirements of non-invalidated slots are aggregated server-wide, not filtered by
publication table membership. Ordinary data and catalog cleanup have distinct
boundaries.

For the primary-side initial logical-slot calculation examined, PostgreSQL starts
with the next transaction ID and considers older running transaction IDs and
existing slot protection. The result is an oldest known-safe starting cutoff, not
the only possible safe cutoff. A newer cutoff can be safe too, but may require
waiting longer to build a usable decoding snapshot. The aim is correctness, not
minimizing retained data.

## 2. Built-in subscription creation

Assume tables and compatible schemas already exist on the subscriber, and the
default initial copy is enabled.

1. CREATE SUBSCRIPTION connects to the publisher, discovers published tables,
   creates the main slot, and records which tables require synchronization.
2. After creation commits, a main apply worker connects using that slot.
3. Tablesync workers, limited by configuration, create their own connections and
   synchronization slots for individual tables.
4. Each tablesync worker obtains a consistent snapshot and uses COPY to load the
   table. Its slot retains changes needed after the snapshot.
5. The tablesync worker catches up and coordinates a handover position with the
   main worker. The main worker does not independently double-apply that table's
   changes while synchronization owns it.
6. Once synchronization is complete, the extra slot is dropped and the main
   worker handles ongoing changes.

```text
During synchronization:
  main apply worker ---- main subscription slot
  table A worker ------- table A synchronization slot
  table B worker ------- table B synchronization slot

After synchronization:
  main apply worker ---- main subscription slot (both tables)
```

The built-in tablesync path examined uses the snapshot on its own replication
connection (`SNAPSHOT 'use'`). It is not the separate exporter/importer workflow
below. Different table workers can use different snapshots.

A COPY failure rolls back that copy's local transaction. After a successful copy,
the persisted FINISHEDCOPY state allows a later catch-up retry without repeating
the copy. `disable_on_error` disables the subscription, not a slot, when enabled.
Otherwise failed synchronization can be retried.

## 3. External CDC: exported snapshots

An external client can use two connections to the publisher:

```text
A: create logical slot and export snapshot S
B: begin repeatable-read transaction; import S; COPY rows; COMMIT
A: stream changes from the slot's consistent starting position
```

COPY reads rows visible in S, not the latest rows at COPY execution time.
Concurrent changes not included in that view are supplied by the change stream.
The client must arrange the copy/stream handoff and durable consumer progress.

This example assumes an unfiltered publication covering the copied data and
relevant change operations. An ordinary COPY does not inherit publication row
filters or column lists. For filtered publications, the client must select the
matching initial rows and columns; the snapshot aligns timing, not data scope.

A must keep S available until B imports it. After import, B independently
protects its snapshot until its transaction ends. Several connections can import
S before A releases it, allowing parallel copies at the same database view.

For the replication-command export path, A's next command or disconnect releases
its exported snapshot. B can continue after that if import already succeeded.
B should commit after its copy; it does not need to hold its old snapshot open
through continuous streaming. Long-lived exporting or importing snapshots can
delay cleanup and cause bloat.

## 4. The exported-snapshot handover race (#7760)

This is the reported v1 bug/fix, not a claim that every built-in synchronization
path uses exported snapshots.

During slot creation, the slot protects old rows. A then exports the snapshot and
sets its own `MyProc->xmin`. However, while A has `PROC_IN_LOGICAL_DECODING` set,
cleanup calculations ignore A's xmin and rely on slot protection.

The unsafe order was:

```text
Remove the slot's temporary data protection
  -> cleanup can observe a gap
Clear PROC_IN_LOGICAL_DECODING so A's xmin counts
```

The fix reverses those two operations under the appropriate shared-state locking.
A already owns the snapshot; clearing the flag makes its protection count before
the slot stops supplying protection.

`ReplicationSlotRelease()` releases the connection's acquired use of the slot.
It is not DROP SLOT and does not release A's exported snapshot. A does not wait
for B during that function. The external client coordinates B's later import.

The name `clear_logical_decoding_flag()` used in an earlier discussion was
illustrative pseudocode, not a PostgreSQL function.

## 5. Logical messages, WAL, and progress

- `pg_logical_emit_message()` explicitly adds custom information to WAL.
  Applications/extensions can call it; ordinary INSERTs do not automatically
  generate those custom messages.
- Existing external decoding consumers can request messages from pgoutput.
  The subscriber-hook proposal adds handling inside the built-in subscriber.
- A subscription requests output-plugin options through START_REPLICATION,
  not by remotely altering a publication.
- Custom messages are not publication-table-scoped. Prefix handling belongs to
  the consumer, subject to normal transaction/origin rules.
- A logical subscriber writes its own WAL when applying rows. It tracks the
  relationship between the publisher's transaction end and its local commit WAL.
- Durable feedback to the publisher uses publisher-side positions. Additional
  local WAL is covered by waiting for the corresponding local commit to flush.
- Replication origins help record remote progress; they are not exported
  snapshots and are not interchangeable with slots.

## 6. Streaming and failures

For ordinary one-phase transactions without in-progress streaming, the publisher
can decode and buffer before commit, but delivers changes only after commit.
With two-phase decoding active, changes can instead be delivered at PREPARE,
even with streaming off. They remain uncommitted on the subscriber until
COMMIT PREPARED, or are discarded by ROLLBACK PREPARED.

Streaming can send uncommitted changes before commit or prepare; the subscriber
buffers them or applies them in an uncommitted transaction, depending on mode.

An abort can discard publisher buffers and subscriber buffered/applied work.
The aborted-transaction-statistics proposal counts publisher decoding work,
including streamed cases, not subscriber rollback cost.

Receiving a row is different from committing it. Acknowledging receipt is
different from reporting durable applied progress. External side effects such
as sending emails are not made exactly-once by database replication.

## 7. Conflict logging and lookup

The conflict-history v97 revision discussed records LOG-level conflicts inside
the apply transaction. ERROR-level conflicts, such as a unique violation, remain
in the server log. Earlier nonfatal history rows also roll back if their
enclosing apply transaction later aborts. An empty history table is not proof of
healthy replication.

The internal history insertion uses heap insertion rather than the ordinary SQL
executor path. It still uses WAL, MVCC, locks, TOAST, and transaction rollback.
Logical decoding of the history table and its associated TOAST insertions is
suppressed in that revision.

NOT NULL and CHECK validation are executor checks. Unique constraints use index
machinery; foreign keys use constraint triggers. These mechanisms should not be
conflated.

The DirtySnapshot lookup proposal addresses a race between collecting index
tuple pointers and fetching heap versions. A concurrent committed non-HOT update
can make the old version invisible while its new index entry is absent from the
scan's collected candidates. The v21 MVCC fix and READ COMMITTED worker override
have compatibility implications; do not present either as released behavior
without verifying the target branch.

PostgreSQL's serializable SIREAD markers detect dependencies; they do not make
conflicting writers wait like ordinary row locks. Dependency tracking is not
simply re-evaluating the original WHERE clause at commit.

## 8. Batching, cascading, and physical replay

The multi-insert v1 proposal batches subscriber heap writes within a transaction.
Its limits are 1,000 tuples or 65,535 received value bytes. It does not combine
transactions or introduce a multi-row wire message.

Only the heap write is batched. Index work, conflict checks, and constraints
remain per-row. The principal saving is fewer local page-lock cycles and WAL
records, not less network traffic.

The attached v1 differs from its cover email: it buffers the first eligible row
and does not implement the stated volatile-default eligibility check. It is WIP,
not proof that all single-row semantics are preserved.

For A -> B -> C logical cascading, B decodes its local WAL and forwards logical
changes if publications and origin filtering allow it. That is different from a
physical standby of B replaying B's WAL. The author's reported physical-standby
catch-up improvement was about the latter, not faster logical apply.

## 9. Multi-writer consistency

A logical subscriber is writable. Two subscriptions can form a bidirectional
topology, but native logical replication is not a complete globally serializable
multi-master system. Origin filtering prevents selected forwarding loops; it
does not solve write conflicts.

Keep these guarantees separate:

- Replicas eventually converge.
- Business invariants remain valid during concurrent writes.
- A transaction commits atomically across participants.
- Readers see a consistent transaction outcome.
- A committed result is durable despite failures.

Timestamp-based last-writer-wins can converge while choosing the wrong real-time
winner under clock skew. Synchronous replication alone does not certify
conflicting writes. Two-phase commit coordinates atomic outcomes, not
serializable isolation by itself.

One write owner per shard fits PostgreSQL's local concurrency-control model.
Cross-shard transactions need additional coordination. Multi-writer
pre-commit certification over logical replication was a design discussion,
not an implementation produced in this study.

CockroachDB-style consistent visibility does not require every computer to update
at the same instant: readers use coordinated transaction outcomes and consistent
views. Implementing comparable behavior in PostgreSQL would require substantial
transaction/read-path integration, not merely adding timestamps to messages.

## Reading entry points

- [PostgreSQL 18 logical replication](https://www.postgresql.org/docs/18/logical-replication.html)
- [PostgreSQL 18 logical decoding](https://www.postgresql.org/docs/18/logicaldecoding.html)
- [Replication protocol](https://www.postgresql.org/docs/18/protocol-replication.html)
- [Logical replication message formats](https://www.postgresql.org/docs/18/protocol-logicalrep-message-formats.html)
- [Replication slot view](https://www.postgresql.org/docs/18/view-pg-replication-slots.html)
- [Transaction isolation](https://www.postgresql.org/docs/18/transaction-iso.html)
- [CockroachDB transaction layer](https://docs.cockroachlabs.com/docs/stable/architecture/transaction-layer)
- [PGD conflict handling](https://www.enterprisedb.com/docs/pgd/latest/geo-replication-dev/conflict-resolution/)
- [GoldenGate active-active guidance](https://docs.oracle.com/en/database/oracle/oracle-database/21/haovw/ogg-active-active-guidance-dev-and-admin1.html)

The PostgreSQL 18 references are released-version foundations, not documentation
for all development proposals discussed here. Product "stable" or "latest" links
can change; pin a version before relying on specific behavior.
