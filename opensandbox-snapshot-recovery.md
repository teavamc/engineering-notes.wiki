# Snapshot Recovery and Retry Eligibility in OpenSandbox

I released a SQLite writer lock as soon as it blocked the first update. That gave OpenSandbox just enough time to save the wrong answer.

The runtime had reported a ready image. On the next recovery pass, I counted **zero calls to inspect that image**. The database was writable again, the service was running, and the recovery loop was doing exactly what its query asked it to do.

I traced this behavior in [OpenSandbox #3726](https://github.com/opensandbox-group/OpenSandbox/pull/3726). While working with the snapshot repository, I also found that a fresh Python interpreter could fail before it opened a database. I fixed that separately in [#3730](https://github.com/opensandbox-group/OpenSandbox/pull/3730). Both changes merged on December 15, 2026. To check what landed, I replayed the regression tests against each merge and its first parent.

## The recovery query defines what can be retried

I started at the read side. The [unfinished snapshot filters](https://github.com/opensandbox-group/OpenSandbox/blob/10daf76c68c7655af08bbac5f97d3817604a364d/server/opensandbox_server/services/snapshot_service.py#L462-L466) select two sets of rows. Written as a single predicate, they amount to this.

```sql
state IN ('Creating', 'Deleting')
OR (state = 'Ready' AND reason = 'snapshot_runtime_publishing')
```

That second clause matters. A snapshot can already be marked `Ready` while the runtime is still publishing it. The reason keeps it visible to recovery. An ordinary `Ready` row drops out of the scan. So does every `Failed` row.

For this loop, writing a state also decides whether the service will ask the runtime another question. Once the service commits `Failed`, another restart runs the same query against the same row and gets the same empty result. The image can still exist.

## How a second write made the failure permanent

In the reproduction, the repository starts with a single `Creating` row. A stub runtime returns `Ready` and the image reference `registry/test:snap-a`. I used the real SQLite repository and held a writer lock from a second connection with `BEGIN IMMEDIATE`. Setting the busy timeout to zero made the first blocked write observable without a sleep.

The [completion routine](https://github.com/opensandbox-group/OpenSandbox/blob/10daf76c68c7655af08bbac5f97d3817604a364d/server/opensandbox_server/services/snapshot_service.py#L712-L762) reads the current row and prepares a conditional update. SQLite rejects the write with `SQLITE_BUSY`. I release the lock **before re-raising the exception**. At that precise point, the runtime has reported success and the database still says `Creating`.

![After the blocked Ready write, the old handler saves Failed. The merged handler keeps Creating eligible for a second inspection that saves Ready.](https://raw.githubusercontent.com/teavamc/engineering-notes/main/docs/figures/opensandbox-retry-960x666.svg)

*Figure 1. Each box shows the persisted state. Both branches start with the same runtime observation and the same lock release. The inspection counts refer to the second scan only.*

The [old exception handler](https://github.com/opensandbox-group/OpenSandbox/blob/1ff87f47cdd1cefca365c51709f777b0759e7570/server/opensandbox_server/services/snapshot_service.py#L783-L796) built a new `SnapshotRuntimeStatus` with state `Failed` and reason `snapshot_recovery_failed`. It passed that value back to `_complete_snapshot`. The second write succeeded because I had released the lock.

Why did the conditional update allow the fallback to succeed? The [SQLite predicate](https://github.com/opensandbox-group/OpenSandbox/blob/10daf76c68c7655af08bbac5f97d3817604a364d/server/opensandbox_server/repositories/snapshots/sqlite.py#L210-L241) checks the ID and expected state, with an optional reason. The first write never committed, so the row still matched `Creating`. The check correctly protected against a competing state transition. It had no way to tell that the caller had manufactured the second outcome from a storage exception.

That distinction determined the size of the patch. In [the merged loop](https://github.com/opensandbox-group/OpenSandbox/blob/10daf76c68c7655af08bbac5f97d3817604a364d/server/opensandbox_server/services/snapshot_service.py#L764-L828), I kept the warning and removed the fallback completion. The scan continues to the next record. In this lock case the last durable state survives, and a later pass can inspect the runtime again.

## What the second scan actually did

I added a [diagnostic probe](https://github.com/teavamc/engineering-notes/blob/8a4c96c1620ce3dcc2d42ac5da5c4edbc9235aa5/docs/evidence/snapshot_trace.py) outside the upstream patch. It wraps the real conditional update, counts calls to the stub's `inspect_snapshot`, and reads the row back after each scan. Service construction runs the first scan. I invoke the second one explicitly and reset the counters between them.

| Revision and pass | Inspections | Writes in order | Stored state |
| --- | ---: | --- | --- |
| Parent, first | 1 | `Ready` blocked, `Failed` saved | `Failed` |
| Parent, second | 0 | None | `Failed` |
| Merge, first | 1 | `Ready` blocked | `Creating` |
| Merge, second | 1 | `Ready` saved | `Ready` |

The parent left the image field empty on both passes. The merged service stored `registry/test:snap-a` on pass two. I also checked the runtime's create and delete call lists. Both stayed empty. The service recovered the reference to the existing artifact without rebuilding it.

For a control, I inserted the upstream test's `snap-missing` row. This time the stub explicitly returned `Failed` with reason `snapshot_recovery_missing_image`. Both revisions persisted that reason. The source of the failure is what matters here. The runtime can report that the artifact is missing. A blocked database write cannot establish that fact.

## Two more ways the fallback could hurt

The [three upstream regression cases](https://github.com/opensandbox-group/OpenSandbox/blob/10daf76c68c7655af08bbac5f97d3817604a364d/server/tests/test_snapshot_service.py#L950-L1018) cover more than the single-row trace. The lock tests use two rows so a failure on one can expose what happens to the rest of the scan.

| Fault | Before #3726 | After #3726 |
| --- | --- | --- |
| Release the lock after one blocked update | The handler saves `Failed` for that row. | It stays `Creating`. The other row reaches `Ready` in the same pass. |
| Hold the lock through the scan | The fallback write also raises. The exception escapes service construction. | Both rows encounter the lock. The next unlocked scan saves both image references. |
| Raise an error deleting metadata after runtime cleanup | Completion enters the delete branch again. The metadata error escapes. | One runtime delete occurs in that pass. The row stays `Deleting` until the next pass removes it. |

The third case changed how I read the name `_complete_snapshot`. The function re-reads the row. If it finds `Deleting`, it performs runtime cleanup before deleting metadata. Calling it from a generic exception handler can therefore repeat an external operation even when all I meant to do was record an error.

The test asserts one runtime delete **during the first pass**. A later pass may call cleanup again. Any design that needs exactly-once deletion would have to address the gap between external cleanup and the metadata commit separately.

## A fresh interpreter exposed a second problem

My recovery test imports the repository inside an already initialized server test process. That is a poor place to check whether the repository can load on its own. The [test setup](https://github.com/opensandbox-group/OpenSandbox/blob/32b7f878f360f64f4e334bcc6eb4a788810067c6/server/tests/conftest.py#L25-L32) imports the application before the test runs. Python can satisfy imports from modules that are already in memory.

I started a new interpreter with the SQLite repository as the first OpenSandbox import. The traceback followed the backend into the service models. Python initialized the services package, which loaded the Docker service, snapshot restore, and finally the repository factory. The factory tried to import `SQLiteSnapshotRepository` from the module that was still defining it.

![The factory closes an import cycle by requesting SQLite too early. After the fix it resolves the backend only when constructing the repository.](https://raw.githubusercontent.com/teavamc/engineering-notes/main/docs/figures/opensandbox-cold-import-960x488.svg)

*Figure 2. The upper path compresses service initialization into one box. The lower path runs when a caller asks for a repository.*

In [#3730](https://github.com/opensandbox-group/OpenSandbox/blob/32b7f878f360f64f4e334bcc6eb4a788810067c6/server/opensandbox_server/repositories/snapshots/factory.py#L19-L52), I moved each backend import into the branch that constructs it. I put the repository protocol behind `TYPE_CHECKING` because the factory only uses it in annotations. The [regression test](https://github.com/opensandbox-group/OpenSandbox/blob/32b7f878f360f64f4e334bcc6eb4a788810067c6/server/tests/test_module_imports.py#L26-L55) launches a separate process for each entry point. Before the merge, those processes failed on three different names.

| First module imported under `repositories.snapshots` | Name unavailable during initialization | After #3730 |
| --- | --- | --- |
| `sqlite` | `SQLiteSnapshotRepository` | Exit 0 |
| `postgresql` | `PostgreSQLSnapshotRepository` | Exit 0 |
| `factory` | `get_snapshot_repository` | Exit 0 |

The import cycle did not cause the lost retry. The connection between the two fixes is how I tested them. To see what the database remembered, I had to let the lock go and run another scan. To see what Python had been remembering for me, I had to start another interpreter.

## Merge records and reproducible evidence

I ran both comparisons on Linux with CPython 3.12.14. For each PR I took the test file from the merge and used it on both revisions. Running the parent’s original suite alone would leave out the very cases I wanted to measure.

| Upstream merge, UTC | First parent | Merged commit | Focused tests |
| --- | --- | --- | --- |
| [#3726](https://github.com/opensandbox-group/OpenSandbox/pull/3726) · Dec 15, 2026 10:03 | [1ff87f4](https://github.com/opensandbox-group/OpenSandbox/commit/1ff87f47cdd1cefca365c51709f777b0759e7570) | [10daf76](https://github.com/opensandbox-group/OpenSandbox/commit/10daf76c68c7655af08bbac5f97d3817604a364d) | 3 failed → 3 passed |
| [#3730](https://github.com/opensandbox-group/OpenSandbox/pull/3730) · Dec 15, 2026 10:09 | [a110bed](https://github.com/opensandbox-group/OpenSandbox/commit/a110beda84470045ff4e261d656928eb335dfeb0) | [32b7f87](https://github.com/opensandbox-group/OpenSandbox/commit/32b7f878f360f64f4e334bcc6eb4a788810067c6) | 3 failed → 3 passed |

I ran both complete test files together at `32b7f87` and recorded [77 passes and 113 warnings](https://github.com/teavamc/engineering-notes/blob/8a4c96c1620ce3dcc2d42ac5da5c4edbc9235aa5/docs/evidence/opensandbox-results.txt). This run used a real SQLite file, stubbed runtime responses and mocked Docker initialization. It did not exercise live Docker, Kubernetes or PostgreSQL.

To repeat the comparison, I use Git, Bash, tar and uv with Python 3.12. The [replay script](https://github.com/teavamc/engineering-notes/blob/8a4c96c1620ce3dcc2d42ac5da5c4edbc9235aa5/docs/evidence/replay-opensandbox.sh) extracts temporary trees and prints the directory containing the logs. It leaves the OpenSandbox checkout untouched.

```sh
git clone https://github.com/teavamc/engineering-notes.git
git clone --filter=blob:none --no-checkout https://github.com/opensandbox-group/OpenSandbox.git
bash engineering-notes/docs/evidence/replay-opensandbox.sh OpenSandbox
```

## What still has to happen for recovery to work

Leaving a row eligible buys the service another chance. A caller still has to run the scan. The [persisted service](https://github.com/opensandbox-group/OpenSandbox/blob/10daf76c68c7655af08bbac5f97d3817604a364d/server/opensandbox_server/services/snapshot_service.py#L127-L154) scans at construction by default. The [PostgreSQL and Kubernetes combination](https://github.com/opensandbox-group/OpenSandbox/blob/10daf76c68c7655af08bbac5f97d3817604a364d/server/opensandbox_server/services/snapshot_service.py#L1083-L1119) also has a periodic recovery loop. A deployment that only scans at startup may need another restart. The patch adds no timer, changes no creation-worker retry policy and cannot recover rows already excluded as `Failed`.

The measurement I would keep is the inspection count after the fault clears. Checking that the service survived the lock would have missed the shorter, more damaging failure. I want to know whether the next healthy pass can still find the work.
