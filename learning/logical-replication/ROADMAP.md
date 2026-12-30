# Roadmap and progress

As of 2026-12-30. This is a learning tracker, not a feature-delivery checklist.
Read [HANDOFF.md](HANDOFF.md) for the portable continuation context.

## Status definitions

- **Pending**: no focused lesson completed.
- **Partial**: relevant discussion already happened, but coverage is incomplete.
- **Validated**: a focused lesson, code trace, and relevant exercise are recorded.

No course module is marked Validated yet. Historical parallel-apply reproductions
are separate evidence, not completion of the entire parallelism module.

## Discussion format

For each lesson:

1. Start with one SQL example and its expected result.
2. Draw the processes, connections, transactions, slots, and messages involved.
3. Explain state ownership and lifetime before introducing implementation names.
4. Trace real functions at a recorded commit.
5. Examine concurrency, rollback, crash, restart, and cleanup.
6. Run a small isolated exercise when practical.
7. Record the explanation, evidence, remaining questions, and next checkpoint.

## Phase 1: complete pipeline and foundations

| ID | Topic | Prior progress | Required understanding |
|---|---|---|---|
| 01 | One INSERT, end to end | Partial | Publisher SQL, WAL, decoding, protocol message, subscriber heap/index work, commit, flush, acknowledgement. |
| 02 | Row versions and snapshots | Partial | Creation/deletion transaction IDs, READ COMMITTED versus repeatable snapshots, HOT, cleanup boundaries, ordinary versus internal snapshots. |
| 03 | WAL fundamentals | Partial | INSERT/UPDATE/DELETE/COMMIT records, LSNs, write versus flush, physical replay, logical decoding, unchanged TOAST. |
| 04 | Decoding and transaction assembly | Partial | Interleaved WAL, transaction buffering, savepoints, aborts, spilling, output timing, and output-plugin responsibilities. |
| 05 | Catalog history and decoding snapshots | Partial | Why old metadata is needed, consistent starting points, and the distinction from a snapshot used to copy application rows. |
| 06 | Slots and retention | Partial | Data/catalog xmin, restart and acknowledgement positions, creation/release/drop/invalidation, disk growth, and cleanup interactions. |

Phase checkpoint: explain why retaining WAL does not necessarily preserve heap
row versions needed by an initial copy.

## Phase 2: setup, transfer, and apply

| ID | Topic | Prior progress | Required understanding |
|---|---|---|---|
| 07 | Publications and replica identity | Partial | Table/operation selection, row filters, column lists, partition roots, identity indexes, and FULL identity. |
| 08 | Subscription creation and initial copy | Partial | Main and tablesync workers, their connections/slots, COPY, per-table snapshots, catch-up, handover, and failures. Contrast external exported snapshots. |
| 09 | Replication protocol | Partial | BEGIN, relation metadata, row messages, TRUNCATE, COMMIT, custom messages, keepalives, feedback, and protocol negotiation. |
| 10 | Subscriber execution | Partial | Mapping, types, defaults, generated columns, tuple lookup, locking, indexes, constraints, triggers, privileges, and local WAL. |
| 11 | Durability, progress, and restart | Partial | Remote/local LSN mapping, origins, crash windows, resend behavior, and limits of exactly-once claims. |

Phase checkpoint: trace a crash after a subscriber commit but before the
publisher receives feedback. Identify which state is durable and how restart
avoids treating missing work as completed.

## Phase 3: concurrency and difficult transactions

| ID | Topic | Prior progress | Required understanding |
|---|---|---|---|
| 12 | Large and streamed transactions | Partial | Buffering versus streaming, disk spill, chunks, savepoints, aborts, and receiving versus committing. |
| 13 | Parallel apply | Partial; separate v28 evidence exists | Existing streamed parallel apply versus broader proposed parallelism; ordering, dependencies, worker state, waits, and recovery. |
| 14 | Prepared transactions | Partial | PREPARE/COMMIT PREPARED, retained locks, replication, restart, and why this does not create a global coordinator. |
| 15 | Conflicts and deadlocks | Partial | Missing rows, unique violations, local concurrent writes, origins, invisible wait cycles, skip/repair procedures, and history logging. |

Phase checkpoint: distinguish a skipped operation from a transaction-aborting
conflict, including the fate of other operations and history rows.

## Phase 4: deployment and operations

| ID | Topic | Prior progress | Required understanding |
|---|---|---|---|
| 16 | Schema evolution and feature boundaries | Partial | DDL coordination, rewrites, filters, identity changes, membership changes, sequences, TRUNCATE, and version-specific limits. |
| 17 | Failover and upgrades | Pending | Publisher/subscriber failures, slot synchronization, promotion, failover slots, WAL loss, rebuilding, and upgrade compatibility. |
| 18 | Performance and monitoring | Partial | Separate decoding/network/apply/flush bottlenecks; interpret waits, lag, spill/stream/abort statistics, and WAL retention. |
| 19 | Security and execution identity | Partial | Connection roles, ownership, run-as-owner behavior, row security, trigger execution, and untrusted custom messages. |
| 20 | Topologies and consistency | Partial | Fan-out, cascading, bidirectional replication, origin filtering, write ownership, synchronous acknowledgement, certification, and atomic commit. |

Phase checkpoint: design a topology and state exactly what it guarantees during
concurrent writes, lag, failure, promotion, and repair.

## Planned exercises

These are not yet executed as part of this course. Use disposable, isolated
clusters; never deliberately crash or corrupt a shared server.

- [ ] Record the chosen released version, exact commit, settings, and cluster layout.
- [ ] Trace one committed INSERT and its subscriber acknowledgement.
- [ ] Copy a table while another connection updates it; explain the observed versions.
- [ ] Export/import one snapshot across several connections and inspect protection lifetime.
- [ ] Force a large transaction to spill, then compare streaming and abort behavior.
- [ ] Create a unique-key conflict and recover without silently discarding unrelated work.
- [ ] Interrupt a subscriber around commit/feedback and inspect restart behavior.
- [ ] Observe WAL retention and cleanup as a slot consumer pauses and resumes.
- [ ] Demonstrate cascading replication with different origin-filter settings.
- [ ] Reproduce one snapshot or lookup bug using its exact affected revision and fix.

For each completed exercise, record commands, expected versus actual output,
source revision, and persistent evidence. Author benchmarks do not check these
boxes.

## Next discussion: module 02 cleanup horizons

We stopped at HOT pruning: redirect roots, heap-only intermediate slots, and
DEAD roots awaiting index cleanup. Next explain how active snapshots,
transactions, and slots determine whether an old version is removable, then
connect pruning to VACUUM and freezing. Adapt the order to questions.

## Module 01 discussion reference

Use a simple table with a primary key and one non-key column. Follow:

```text
Publisher INSERT
  -> heap/index changes and WAL
  -> publisher COMMIT
  -> decoder and pgoutput
  -> replication connection
  -> subscriber apply
  -> subscriber local COMMIT and WAL flush
  -> acknowledgement in publisher LSN coordinates
```

Questions to answer:

- Which process does each step?
- What can happen before the publisher commits?
- What is durable at each stage?
- Which LSN belongs to which server?
- What happens if either server crashes between adjacent steps?

## Updating progress

After each lesson, update the corresponding status only with supporting evidence.
Append a short entry below and add lasting explanations to NOTES.md:

```text
Date:
Module and exact PostgreSQL version/commit:
Discussed:
Source functions inspected:
Exercise and evidence:
Corrections / remaining questions:
Next discussion:
```

### 2026-12-08

Created the structured course after patch-driven discussions. Modules are Partial
or Pending rather than completed. Next: module 01; select a released baseline
before the code trace or experiments.

### 2026-12-09 through 2026-12-21; handoff prepared 2026-12-30

Discussed module 01's INSERT-to-durable-feedback path and crash/restart progress.
Module 02 expanded into snapshots, command IDs, pg_xact layout, isolation, SSI,
update conflicts, HOT chains, and pruning. Modules 03-06 and 09-11 were also
partially covered. Detailed explanations and source functions are in HANDOFF.md.

Source reads used development commit
`ad33a140c76f53d66f37330edfa47c5d96e2d6ce`, unchanged by documentation commit
`ba99791b99f6b8d5bb25eb88d3f9f15d5bb3fa18`. A released lab baseline has not
been selected. No new course exercises ran; all module statuses remain Partial
or Pending and all exercise checkboxes remain unchecked.

Corrections retained: received feedback is not a WAL file-write guarantee;
ExecSimpleRelationInsert is replication-oriented but index/storage routines are
shared; successful children are not discarded as "uncommitted"; SIREAD edges
describe serial ordering, not operation time; HOT flags eliminate the need to
search indexes for direct references to heap-only children.
