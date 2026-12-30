# Logical replication study: portable handoff

Prepared 2026-12-30. Technical discussion checkpoint: 2026-12-21.

## Resume on another machine

This is the continuation entry point, not a raw conversation transcript.
Read this file, then [ROADMAP.md](ROADMAP.md), [NOTES.md](NOTES.md), and
[PATCHES.md](PATCHES.md). Together they preserve the course and earlier reviews.
No original machine, session directory, running server, or credentials are needed
to read the material.

In a new directory on the destination machine:

```sh
git clone --branch docs/logical-replication-learning https://github.com/maheshk114/postgres.git postgres-learning
cd postgres-learning
git status --short
git log -1 --oneline
```

Repository: <https://github.com/maheshk114/postgres>.
Learning branch: `docs/logical-replication-learning`.
Existing learning PR: <https://github.com/maheshk114/postgres/pull/2>.
Do not assume the PR has merged or that master contains these documents.
If the branch is later removed, check the PR for its merge or final head commit.

Paste this into the new assistant conversation:

> Continue my PostgreSQL logical replication course in maheshk114/postgres,
> branch docs/logical-replication-learning. First read
> learning/logical-replication/HANDOFF.md and its linked notebook files.
> We covered the ordinary INSERT pipeline and then explored MVCC, isolation,
> SSI, transaction-status storage, and HOT pruning. Last topic: when an entire
> HOT chain becomes removable, its index-referenced root becomes DEAD rather
> than a dangling redirect; index cleanup precedes slot reuse.
> Continue module 02 with the global cleanup horizon: how PostgreSQL decides
> that no snapshot or retention requirement needs an old version. Use one
> small example, explain one step at a time, and adapt to my questions.
> Keep answers concise unless I ask for detail. Verify implementation claims
> against the recorded source revision. Do not repeat the whole course.
> Preserve corrections, and do not mark modules validated without exercises.

## Teaching agreement and current status

- Goal: in-depth understanding of logical replication, not just patch summaries.
- Use concrete examples, state ownership/lifetime, then actual source functions.
- "Next" means continue the explanation, not start an experiment or code change.
- Let questions change the order. Explain one point rather than the whole module.
- Use full absolute local paths when citing files in replies; resolve the new
  checkout root instead of assuming the original machine's path.
- Keep proposal revisions distinct from released features. Recheck live status.
- Update this notebook at meaningful checkpoints; preserve earlier corrections.

Module 01's ordinary INSERT flow was discussed end to end. Module 02 is in
progress through MVCC, snapshots, isolation, SSI, row locking, and HOT pruning.
Modules 03-06 and 09-11 also received substantial discussion along that path.
All remain **Partial**, not Validated. No new course labs were executed.
The next topic is a proposed continuation, not a completed lesson.

### Source and evidence baseline

The December source reads used the documentation checkout at
`ba99791b99f6b8d5bb25eb88d3f9f15d5bb3fa18`. That commit only added documentation;
its PostgreSQL source baseline is
[`ad33a140c76f53d66f37330edfa47c5d96e2d6ce`](https://github.com/maheshk114/postgres/tree/ad33a140c76f53d66f37330edfa47c5d96e2d6ce).
This is a development checkout, **not a selected PostgreSQL 18 release baseline**.
The course began source reading before choosing the released experimental
baseline originally planned. Select and record that baseline before any lab.

Earlier patch investigations used a separate patched review tree. The published
review commit is
[`1fedf6d6cf789a49b0a12da28f26d8bdb74dee39`](https://github.com/maheshk114/postgres/commit/1fedf6d6cf789a49b0a12da28f26d8bdb74dee39).
It contains the twelve applied v28 patches and reproduction evidence.
Seven defects were reproduced: premature origin advancement, streamed UPDATE
loss after memory suspension, stale STABLE-default snapshot, unchanged-TOAST FK
assertion, numeric dependency-key mismatch, incomplete child-only FK-trigger
dependencies, and UPDATE overtaking a trigger-generated INSERT.
Six of nine review assignments produced valid coverage; the overall review gate
remained BLOCKED. No fixes or upstream submission were made. Do not repeat that
expensive review merely to resume the course.

## 1. One ordinary INSERT: complete process flow

Working example: synchronized `orders(id integer PRIMARY KEY, amount integer)`,
unfiltered publication, ordinary one-phase transaction, streaming and two-phase
decoding explicitly disabled. Do not confuse these settings with version defaults.

```text
Publisher SQL backend:
  INSERT -> local heap/index changes -> WAL records -> COMMIT record
Publisher WAL sender:
  read WAL -> decode and buffer -> reach COMMIT -> pgoutput messages
Replication connection:
  BEGIN -> RELATION when needed -> INSERT -> COMMIT
Subscriber apply worker:
  parse -> map relation/columns -> construct local values -> heap/index work
  -> local commit -> local WAL durability -> publisher-coordinate feedback
```

The publisher creates row changes and WAL before commit. With streaming off,
decoding can start before commit but row output waits for the COMMIT WAL record.
Decoder lag can delay this until much later than the application's commit.
An ordinary asynchronous publisher COMMIT does not wait for subscriber apply.

### WAL memory, writes, and flushes

- WAL first enters PostgreSQL shared WAL buffers, a fixed-size circular area.
- A backend or WAL writer writes it to WAL files. Typically writes enter the OS
  page cache. A file read can hit that cache rather than physical storage.
- The OS controls cache residency. Recent writes, reads, memory pressure,
  checkpoint activity, and other processes affect it. Flush does not evict cache.
- A written buffer page can be reused before durable flush. The shared memory
  allocation is reused, not freed per transaction.
- With `fsync=on`, PostgreSQL uses `wal_sync_method` to ensure durability,
  typically via successful `fsync`/`fdatasync`, or synchronous file writes.
- Process failure alone does not normally erase OS cache. OS/power failure can
  lose unflushed writes. Normal synchronous commit waits for durable commit WAL.
- Logical decoding reads WAL files, not shared WAL buffers directly. On the
  primary it waits for sufficient flushed WAL; WAL can flush before commit.
- Each active logical slot normally has its own WAL sender/decoding context.
  Parsing, buffering, filtering, and serialization are repeated per consumer.
  The OS cache and retained WAL files are shared, not the decoding work.
- Inactive slots retain resources but do not continuously decode.

`logical_decoding_work_mem` controls decoding memory per connection (default
64 MB in the referenced release docs), not shared WAL-buffer size. With streaming
off, memory pressure spills decoded changes to publisher disk. With streaming
enabled, eligible large transactions can stream before commit; this does not
mean every row is sent immediately or all buffering disappears.

### Physical WAL to logical message

Heap INSERT WAL includes operation, XID, relation-file identity, page/position,
and tuple data. Logical logging retains needed tuple data even with a full-page
image. `DecodeInsert()` and `DecodeXLogTuple()` reconstruct an internal tuple
without fetching the inserted row from the live table in this simple example.

The reorder buffer groups changes by transaction. At ordinary commit processing,
historical catalog lookups map relation identity and tuple layout, and pgoutput
filters and serializes. The buffered tuple is not yet a wire-format message.
There is no second "logical WAL file" or re-created INSERT SQL string.

Catalog history is MVCC history in catalogs such as pg_class/pg_attribute.
The snapshot builder tracks WAL transaction information and catalog command
ordering; old catalog tuples let decoding interpret old row layouts correctly.
There is no complete schema version attached to every row WAL record.
`catalog_xmin` protects required catalog history.

Heap INSERT, UPDATE/HOT_UPDATE, DELETE, TRUNCATE and MULTI_INSERT have decoding
handlers; MULTI_INSERT yields individual insert changes. Speculative insertion
needs confirmation handling. Commit/abort, prepared-transaction, subtransaction,
running-XID, command-ID, invalidation, and selected control records maintain
decoding state. Custom logical messages have a separate handler. Physical index
changes, pruning, and row-lock WAL do not become logical row changes.

Pgoutput uses PostgreSQL's documented logical replication wire protocol, not
JSON/Avro/Protobuf. Binary message framing carries relation IDs and per-column
format/length/value information. Values default to type-output text; requested
binary values use type-specific send functions. NULL has a separate marker.

### Savepoints and transaction outcomes

SAVEPOINT starts a subtransaction; an XID is assigned lazily when needed.
Child WAL XIDs are associated with a parent. RELEASE SAVEPOINT retains work but
does not independently commit it. ROLLBACK TO aborts work after the savepoint
and starts a replacement subtransaction so the savepoint can be reused.
Outer COMMIT includes successful children, including unreleased savepoints;
outer ROLLBACK discards all. The decoder discards **aborted**, not merely
"uncommitted", child work. Separate outcome WAL records do not retroactively
rewrite earlier row WAL. Successful release need not emit an independent COMMIT.

Active transaction entries are not a permanent history. The decoder builds its
own bookkeeping from WAL and cannot depend on the publisher's current active
transaction list surviving or matching its delayed position.

### Subscriber execution

`logicalrep_read_insert()` parses; relation mapping opens the local table;
`slot_store_data()` uses local type input/receive functions; missing local
columns can get defaults. The apply worker uses executor helpers, not SQL
parsing/planning and not physical WAL redo.

`TupleTableSlot` is an in-memory row container: tuple descriptor, Datum values,
NULL flags, valid-value count, and implementation operations. A Datum holds a
small pass-by-value value or a pointer. The apply INSERT path creates a virtual
slot, later converted to physical heap storage.

`ExecSimpleRelationInsert()` is replication-oriented, unlike ordinary SQL's
`ExecInsert()`. Both reuse underlying executor/storage code.
`simple_table_tuple_insert()` handles table insertion and
`ExecInsertIndexTuples()` is shared executor index-maintenance machinery.
The subscriber has its own XIDs, heap locations, indexes, and WAL.

Apply can run enabled BEFORE/AFTER row triggers, compute stored generated
columns, and check NOT NULL, CHECK, partition, unique, and exclusion constraints.
Under replica role, ordinary triggers, including normal FK enforcement
triggers, are suppressed; REPLICA/ALWAYS triggers can run. Do not claim every
constraint/trigger behaves exactly like ordinary SQL execution.

## 2. Durability, restart, and retention

A subscription defaults to `synchronous_commit=off`: local commit can precede
durable flush. The commit path reports an async WAL target; the WAL writer wakes
on timer/notification and uses delay/volume rules to write/flush. The default
`wal_writer_delay` is 200 ms, not an exact transaction durability deadline.
Another backend's flush through a later LSN also makes earlier WAL durable.

The process completing a flush updates shared local flush progress.
The apply worker keeps `(publisher end P, local commit end S)` mappings and
checks `GetFlushRecPtr() >= S` before acknowledging P as durable.
Logical feedback's protocol **write field is received progress**, not proof of
a subscriber file write. The flush field is the durable acknowledgement.

The subscription's replication origin is a persistent identity, not a socket.
Shared state tracks remote/local progress. The local commit WAL has optional
origin-ID metadata plus origin LSN/timestamp in its payload; its own record end
provides the local LSN. Recovery's `replorigin_advance()` restores progress for
that origin. Origin state is checkpointed and recovered through WAL.

After a crash following durable commit but before feedback, the restarted apply
worker requests the recovered publisher position. It does not add one to the
LSN. If a commit did not survive, its applied progress must not survive either.
This is not an exactly-once guarantee for external side effects.

Safe progress is a completed prefix in publisher **commit/end order**, not
transaction-start order or the maximum completed worker position. A starts first
but B commits first: applying B first is valid. Skipping unfinished earlier
commits by recording a later completed commit is unsafe.

### Where the decoder restarts

- `confirmed_flush_lsn`: consumer-confirmed position.
- `restart_lsn`: older WAL needed to reconstruct transactions/decoding state.
- An open A with early changes can hold restart back while later B commits and
  is acknowledged. Reading earlier WAL does not imply resending completed B.
- Safe restart candidates use unfinished transactions and serialized decoding
  snapshots. Advancement also waits for sufficient consumer acknowledgement.
- On reconnect, read from restart_lsn; output starts according to the requested
  position, moved forward to confirmed_flush_lsn if needed.

Unneeded WAL segments are removed/recycled, normally at checkpoints, subject to
recovery, slot, archive, and other retention requirements. All slots share files.
A stalled slot can retain lots of WAL; retention limits can cause invalidation.

The inspected development source scans the shared slot array to recompute the
minimum required LSN and caches it for cleanup. It is not a sorted minimum tree.
Logical acknowledgement-only updates need not scan; actual safe restart
advancement does. Reservation, drop, invalidation, startup restore, and saved
restart changes can also trigger recomputation. Persistent slots can require
their older saved restart position for crash safety. Recheck version-specific
details before applying this implementation description to a released branch.

Earlier snapshot/export/initial-copy explanations remain in [NOTES.md](NOTES.md):
slot release is not slot drop or snapshot release; imported snapshots protect
readers independently; ordinary COPY does not inherit publication filters.

## 3. MVCC, snapshots, and transaction-status storage

UPDATE creates a new heap version. For a simple replacement, old `xmin` identifies
the inserter, old `xmax` identifies the updater, and new `xmin` is the updater.
`xmax` can instead encode a lock-only XID or a MultiXact; interpret header flags.
A SELECT FOR UPDATE can set lock information without changing the row's values.

An ordinary MVCC snapshot has xmin/xmax boundaries and in-progress XIDs, not
copies of rows. For other transactions, insertion must be committed and visible
to the snapshot. A deleting/updating transaction outside that snapshot does not
hide the old version. A transaction committing later does not retroactively
enter an existing snapshot. Use wraparound-aware XID comparisons.

No valid tuple xmax means no deletion to consider, not automatic visibility.
Insertion status still matters. Committed/aborted hint bits can avoid pg_xact
lookups, but committed status alone does not override snapshot exclusion.

Own-transaction visibility uses command order. Earlier commands' changes are
visible; ordinary scans do not feed their current command's new rows back into
the same scan. The backend has a command counter, the snapshot has `curcid`,
and the tuple has `t_cid`. Logical cmin/cmax share that physical field.
A combo CID maps to both values in backend-local state when necessary.
Command IDs are not simply a globally numbered sequence of SQL strings.

### pg_xact

pg_xact is a data-directory subdirectory, not a catalog table. Status is packed
at two bits per XID: 00 in progress, 01 committed, 10 aborted, 11 subcommitted.
SUB_COMMITTED is an internal state; do not equate every RELEASE SAVEPOINT with
an immediate persistent status of 11. Final parent outcome still matters.

With 8 KB pages and 32 pages per segment:

```text
4 statuses per byte
32,768 statuses per page
1,048,576 statuses per full 256 KB segment

page             = XID / 32768
segment          = page / 32
page_in_segment  = page % 32
byte_in_page     = (XID % 32768) / 4
bit_shift        = (XID % 4) * 2
status           = (byte >> bit_shift) & 3
```

Divisions are integer divisions; offsets are zero-based. Filenames encode the
segment number in hexadecimal (0000, 0001, ...), not explicit XID/status pairs.
For XID 1,100,005: page 33, segment 1, page-in-segment 1, byte 4665, shift 2.
An SLRU shared-memory cache serves pages, loading files on misses.
The all-zero state is not by itself proof that an arbitrary XID is active.

Retention has no fixed time limit. Vacuum removes obsolete versions and freezes
old survivors so old insertion status is no longer required. Cluster-wide
database freezing horizons govern safe status-file truncation. XIDs wrap around;
the files are not an unlimited, permanent history of every transaction.

## 4. Isolation, write conflicts, and SSI

READ UNCOMMITTED acts as READ COMMITTED. READ COMMITTED takes fresh statement
snapshots. REPEATABLE READ takes a transaction snapshot at the first relevant
statement, not merely BEGIN. Both see their own earlier commands' changes.
SERIALIZABLE uses snapshot isolation plus SSI dependency checks; it does not
serialize all execution or block every conflicting writer.

Ordinary SELECT does not row-lock its input. UPDATE locks target rows as it
processes them; SELECT FOR UPDATE requests locks earlier. Under REPEATABLE READ,
if another transaction actually updates a target version after the snapshot,
the updater waits if necessary, then fails if that conflicting update committed.
An aborted update or released lock-only holder can allow it to proceed.
Checks use tuple flags, XID outcomes, and current tuple state, not simply
`tuple.xmax > snapshot.xmax`.

In `UPDATE orders ... FROM prices`, orders are targets; prices are read inputs.
A concurrent prices change alone need not abort the REPEATABLE READ update.
A can use old snapshot prices. That can violate a business invariant even though
the database permits both transactions to commit.

### Serializable dependency tracking

Two on-call doctors each read that the other is available, then update their own
row to off-call. REPEATABLE READ can commit both: stable views do not ensure that
concurrent decisions preserve the at-least-one-doctor rule.

`A --rw--> B` means A read a state that excludes B's conflicting write; an
equivalent serial order requires A before B. This direction is unchanged if B
wrote first but A read the old version. Reading B's visible new value is a
different write-to-read dependency, not the SSI rw anti-dependency.

Shared-memory SIREAD target hash entries identify row/page/relation read regions
and their readers. Writers check these targets; readers can also discover
conflicting writers via visibility checks. Each SERIALIZABLEXACT has incoming
and outgoing conflict lists. An RWConflictData links reader A's outConflicts to
writer B's inConflicts. Dependencies are incremental, not a graph rebuilt from
all active transactions at commit.

SSI checks dangerous patterns `A --rw--> B --rw--> C`, where B is the pivot,
using overlap and commit-order conditions. It need not prove a complete cycle,
so conservative aborts are possible. In a two-transaction cycle A and C can be
the same transaction. Being a pivot alone does not force an abort.
Checks occur during conflict discovery and before commit; recently committed
transactions can remain tracked while overlapping transactions finish.

SIREAD entries do not block writers. Fine-grained entries can be promoted to
page/relation entries; sequential scans take relation-level tracking directly.
This bounds tracking overhead at the cost of precision and possible extra
serialization failures. Not every read/write conflict is a serialization error.
After such an error, retry the whole transaction.

## 5. HOT chains and pruning: exact stopping point

For the simple table with only an index on id, changing unindexed amount can use
HOT if the new version fits on the same heap page. HOT creates a new version,
preserves MVCC, and generates WAL; it is not an in-place value overwrite.
More generally, columns used by HOT-blocking indexes must not change;
summarizing indexes such as BRIN are a special case and can still need updates.

The old tuple has HEAP_HOT_UPDATED and t_ctid points to its successor.
The new tuple has HEAP_ONLY_TUPLE and no direct tuple-addressing index entry.
An index references `(heap block, line-pointer number)`, not tuple bytes.
Index scans follow the chain and check visibility; sequential scans inspect the
heap versions directly. Logical decoding emits an ordinary UPDATE, not a HOT
instruction; the subscriber decides its own physical update strategy.

Three different meanings of "slot" must remain separate:

| Object | Meaning |
|---|---|
| Replication slot | Consumer retention and decoding state |
| TupleTableSlot | Executor's in-memory row container |
| Heap-page slot / line pointer | Four-byte item identifier on a heap page |

A line pointer (ItemIdData) has 15-bit lp_off, 2-bit lp_flags, 15-bit lp_len.
NORMAL means offset/length locate tuple storage. REDIRECT uses lp_off as another
line-pointer number, with length zero. UNUSED permits reuse. DEAD preserves an
identity pending cleanup. xmin/xmax/t_ctid belong to the tuple, not the pointer.

```text
Before:
  index -> slot 1 / version 1 -> slot 2 / version 2 -> slot 3 / version 3

After versions 1 and 2 are safe to prune:
  index -> slot 1 REDIRECT ------------------------> slot 3 / version 3
           slot 2 UNUSED
```

The root can have direct index references, so pruning conservatively preserves it.
The HEAP_ONLY_TUPLE invariant proves an intermediate child has none; pruning
does not search indexes to establish that fact. Pruning bypasses removed
children and frees their slots under page cleanup locking, not by leaving an
UNUSED slot for an index scan to repair later.

When the last surviving version becomes removable:

```text
  index -> slot 1 DEAD
           child slots UNUSED
```

There is no dangling redirect to a removed child. Index scans find no live tuple.
With index references still possible, VACUUM must clean them before the root
slot becomes reusable. Index-free cases can permit immediate reuse.
A redirect needs no XIDs because its removed tuple is no longer needed, but
destination tuples still require snapshot visibility checks.

### Continue here

Explain how the global cleanup horizon makes "safe to prune" conservative:
active snapshots and transactions, replication-slot data/catalog requirements,
deletion XID versus horizon, and why "not visible to my query" is insufficient.
Then connect pruning, VACUUM, freezing, and index cleanup. Do not restart at
basic INSERT decoding unless requested.

## Source navigation

Paths below are repository-relative for portability. Resolve them under the
new checkout. For immutable code, use the source baseline linked above or
`git show ad33a140c76f53d66f37330edfa47c5d96e2d6ce:<path>`.

| File | Functions or concepts |
|---|---|
| `src/backend/access/heap/heapam.c` | heap_update, heap_lock_tuple, WAL generation and HOT eligibility |
| `src/backend/access/heap/heapam_visibility.c` | HeapTupleSatisfiesMVCC, HeapTupleSatisfiesUpdate, historic visibility |
| `src/backend/access/heap/pruneheap.c` | heap_prune_chain, redirects, DEAD/UNUSED transitions |
| `src/backend/access/heap/README.HOT` | HOT invariants and pruning diagrams |
| `src/include/access/htup_details.h` | xmin/xmax, command IDs, HOT flags and t_ctid |
| `src/include/storage/itemid.h` | ItemIdData and line-pointer states |
| `src/backend/access/transam/clog.c` | XID-to-status arithmetic, TransactionIdGetStatus |
| `src/backend/access/transam/xact.c` | savepoints, commit WAL, origin progress and recovery |
| `src/backend/access/transam/xlog.c` | WAL buffer reuse, XLogWrite, XLogFlush, shared flush position |
| `src/backend/postmaster/walwriter.c` | WAL writer main loop and wakeups |
| `src/backend/storage/lmgr/predicate.c` | SetRWConflict, conflict checks and precommit SSI checks |
| `src/include/storage/predicate_internals.h` | SERIALIZABLEXACT, RWConflictData, SIREAD structures |
| `src/backend/replication/logical/decode.c` | DecodeInsert, DecodeXLogTuple and WAL dispatch |
| `src/backend/replication/logical/reorderbuffer.c` | transaction buffering and historical relation lookup |
| `src/backend/replication/logical/snapbuild.c` | catalog snapshots and safe restart candidates |
| `src/backend/replication/pgoutput/pgoutput.c` | publication filtering and output callbacks |
| `src/backend/replication/logical/proto.c` | logical wire serialization/parsing |
| `src/backend/replication/logical/worker.c` | apply_handle_insert, slot_store_data, get_flush_position, send_feedback |
| `src/backend/executor/execReplication.c` | ExecSimpleRelationInsert |
| `src/backend/executor/nodeModifyTable.c` | ordinary ExecInsert/ExecUpdate and isolation-specific responses |
| `src/include/executor/tuptable.h` | TupleTableSlot |
| `src/backend/replication/logical/origin.c` | origin state, persistence, recovery |
| `src/backend/replication/logical/logical.c` | decoding start and confirmed/restart progress |
| `src/backend/replication/slot.c` | global retention minimum and persistent slot state |
| `src/backend/replication/walsender.c` | WAL reading and subscriber feedback handling |
| `src/backend/storage/ipc/procarray.c` | transaction/snapshot cleanup horizons |
| `src/backend/commands/vacuum.c` | freezing horizons and pg_xact truncation |

## Remaining boundaries

The existing twenty-module roadmap is still authoritative for breadth. Do not
claim the side discussions finish modules on 2PC, streaming/parallel apply,
failover/upgrades, monitoring, security, or topologies. Detailed experiments,
released-baseline selection, and several proposal-revision walkthroughs remain
pending. Preserve the older patch-specific corrections in PATCHES.md.

This handoff contains public PostgreSQL technical context, not machine state,
secrets, unrelated work, or raw session logs. The remote repository contains
the notebook and the separately published review evidence; new experiments
must provision their own isolated environment.
