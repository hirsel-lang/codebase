# Codebase Public API (`hirsel.ai/codebase`)

This document defines the standalone public library surface of `hirsel.ai/codebase` (workspace member `core/`), including the pinned read API designed for external consumers such as checkout-free build drivers and optional one-way exporters (`export/`).

## Package & Workspace Layout

- **Repository:** `https://github.com/hirsel-lang/codebase`
- **Workspace root:** `hirsel.hdata` (`core`, `client`, `cli`, `export` and `tests/agents`)
- **Core library package:** `core/hirsel.hdata`
  - Package name: `"hirsel.ai/codebase"` (version `"0.1.0"`, `major: 0`)
  - Module: `codebase`
  - Dependencies:
    - `("std", Toolchain(package: "std", major: 1, authority: []))`
    - `("store", Toolchain(package: "store", major: 1, authority: []))`
    - `("source_tree", Published(...))` pinned from `git+https://github.com/hirsel-lang/git?dir=source_tree#554fbcfde9564cc2a99d84cd70a3d837253dee4a`
  - Zero Git, OS, UI, auth, network, or compiler-process dependencies.
- **CLI and optional exporter:** Both use `Path(package: "hirsel.ai/codebase", major: 0, path: "../core", authority: [Dir, Clock, Tasks])` and the same pinned `source_tree`. Codebase core has no Git dependency.
- **[Optional compiler and integration client](../client/README.md)** uses the same core schema and takes compiler processes from the host.

## Content Identity & Storage Model

- **Directory nodes** are immutable canonical `hirsel.codebase.directory.v1` bytes keyed by SHA-256 `Digest` in Store.
- **File and symlink payloads** are stored directly in `store.Blobs[Digest]`, keyed strictly by the SHA-256 `Digest` of their exact raw bytes, including empty content. Content that the Store already has is not written again. The digest that Store itself reports for a blob depends on its chunks and is not used.
- **File mode / kind (`Regular | Executable | Link`) lives solely on `source_tree.directory.Entry` (`Leaf(kind, id, size)`), never on blob metadata.** Identical bytes can simultaneously be a regular file, an executable, and a symlink target without collision.

Everything below is in the module `codebase`. The declarations are those of the source, with the bodies of functions left out.

## Core Types

```hirsel
/// The SHA-256 of exact bytes, or the ID of a directory.
pub type Digest = source_tree.directory.Digest

/// Counts from 1 over the whole Store. An edition's parents have lower IDs than it.
pub type EditionId = u64

pub type ProposalId = u64

pub type ConflictId = u64

pub type ReceiptId = u64

/// Where a target or a change stands. Each update adds 1 to the generation, also one that goes back
/// to an earlier root, so a Ref read before an update never equals one read after it.
pub type Ref: codec + key + shareable + cross {
    edition: EditionId,
    root: Digest,
    generation: u64,
}

/// An immutable revision of a project.
pub type Edition: shareable + send {
    id: EditionId,
    project: String,
    /// The change it was saved in, or None for one made on a target.
    change: Option[String],
    /// Empty for the first of a project. A merge has the side it was merged into first.
    parents: List[EditionId],
    /// The edition its change started from or was last rebased onto.
    base: Option[EditionId],
    root: Digest,
    summary: source_tree.directory.Summary,
    author: String,
    message: String,
    created_ms: u64,
}

/// What one operation accepts. Crossing a limit is an error and never cuts a result short.
pub type Limits: shareable + send {
    tree: source_tree.directory.Limits,
}

/// Sized for a repository of some ten thousand files, with room to grow.
pub fn default_limits() -> Limits
```

`Digest` is `Inline[u8, 32]`. `default_limits()` has these values in `tree`:

| Field | Limit |
| --- | --- |
| `path`, `link` | 4,096 bytes |
| `file` | 67,108,864 bytes (64 MiB) |
| `directory` | 4,194,304 bytes (4 MiB) |
| `charge` | 16,777,216 |
| `edits`, `folders` | 65,536 |
| `held` | 67,108,864 bytes |

64 MiB is also the most that `contents` takes, whatever `file` says. Names of projects, targets, changes and request keys have 1 to 255 bytes and no control characters. Authors, messages and notes have at most 64 KiB.

## Errors

```hirsel
pub type Error: send =
    Store(store.Error)
    /// The transaction was cut short by a fault, which this describes. Nothing was written.
    | Failed(String)
    | OutOfTime
    /// A batch of edits or a merge was refused.
    | Tree(source_tree.tree.Refusal)
    /// Bytes under a directory's ID are not that directory, or exceed a limit.
    | Directory(id: Digest, why: source_tree.directory.Refusal)
    | NoProject(String)
    | NoTarget(String)
    | NoEdition(EditionId)
    | NoChange(String)
    | NoProposal(ProposalId)
    | NoConflict(ConflictId)
    | NoDirectory(Digest)
    | NoContent(Digest)
    /// The project, target or change is already there. Names are never used again.
    | Exists(String)
    | InvalidName(String)
    | InvalidPath(String)
    | InvalidLink(source_tree.directory.Refusal)
    /// The bytes under this ID are not its content.
    | WrongContent(Digest)
    /// An edit gives content another size than it has.
    | WrongSize(id: Digest, stored: u64, named: u64)
    | TooLarge(what: Bounded, size: u64, limit: u64)
    /// A page of no entries would never end.
    | ZeroLimit
    /// The edition belongs to another project.
    | Foreign(EditionId)
    /// The change or target has moved on from the Ref that the request names.
    | StaleRef(current: Ref)
    /// The target was reverted after the proposal observed it.
    | ObsoleteProposal(ProposalId)
    /// The proposal has landed, or a resolution took its place.
    | ProposalClosed(ProposalId)
    | NothingToLand(EditionId)
    /// The edition is not the target's head or one that led to it.
    | NotInHistory(EditionId)
    | ConflictClosed(ConflictId)
    /// No choice, or more than one, for this path of the conflict.
    | Unresolved(path: String)
    | NoClash(path: String)
    /// The receipt is for another root than its edition has.
    | WrongRoot(edition: EditionId, root: Digest)
    /// The receipt is for another edition, root, job, lock or toolchain.
    | ReceiptMismatch(ReceiptId)
    /// The key was used in this project for a different request.
    | KeyReused(String)
    | Protocol(ProtocolError)

pub type Bounded: codec + key + shareable + send =
    FileBytes
    | LinkBytes
    | DirectoryBytes
    | HeldBytes
    | TextBytes
    | DiagnosticBytes
    | Reviews
    | History
```

## Opening and Transactions

```hirsel
/// Read access to all Codebase projects in one Store.
pub opaque type Reads: shareable + send

/// Full Codebase access, including the writer's request log and ID counters.
pub opaque type Schema: shareable + send

pub fn reads(schema: Schema) -> Reads

/// Declares the collections, all named `codebase.*`, next to those of the application. Fits
/// `store.bind_declaration`, `store.bind_read_only` and `store.bind_snapshot`.
pub fn declare_schema(mut d: store.Declare) -> Result[Schema, store.Error]

/// Choose a part width of 1 through 1,048,576 bytes for new uploads.
pub fn declare_chunked(mut d: store.Declare, chunk: u32) -> Result[Schema, store.Error]

/// Creates the collections in a new Store and finds them again in one that has them.
pub fn open_schema(mut db: store.Db) -> Result[Schema, Error] waits

/// Runs `body` in one transaction and returns once its writes are durable. An error undoes them.
/// `body` can run more than once. It must not hash or compile: do that before.
pub fn commit[R](
    mut db: store.Db,
    body: scoped[view] fn(mut store.Tx) -> Result[R, Error],
) -> Result[R, Error] waits

/// Runs `body` against the Store as it is now.
pub fn look[R](
    db: store.Db,
    body: scoped[view] fn(store.Tx) -> Result[R, Error],
) -> Result[R, Error] waits

pub opaque type Pin

pub fn pin_snapshot(
    take reader: store.Reader,
    take snapshot: store.Snapshot,
    access: Reads,
) -> Pin

pub fn pinned(d: Dir, c: Clock, pin_bytes: u64) -> Result[Pin, Error] waits

pub fn inspect[R](
    pin: Pin,
    steps: u64,
    body: scoped[view] fn(store.Tx, Reads) -> Result[R, Error],
) -> Result[R, Error] waits

pub fn look_at[R](
    reader: store.Reader,
    snapshot: store.Snapshot,
    steps: u64,
    body: scoped[view] fn(store.Tx) -> R,
) -> Result[R, Error] waits
```

Open a read-only directory once with `pinned`. It binds the existing schema
and captures one Store snapshot. Each `inspect` starts a short transaction
on that snapshot. Separate reads see the same targets, editions and receipts
across writer commits. Open a new pin for later writes.
Use `pinned` for a directory containing only Codebase collections. Store
checks every declared collection, including row codecs, and refuses an
incomplete declaration. If your application has its own tables, bind its
full declaration with `store.bind_declaration`, `store.bind_read_only` or
`store.bind_snapshot`. Pass the bound read access, reader and snapshot
from the same Store to `pin_snapshot`. This constructs a pin without
reopening the directory or declaring a subset of its tables.

```hirsel
let tables = store.bind_declaration(mut db, Open, declare_host) ?=> Store
let access = codebase.reads(tables.writer)
let pin = codebase.pin_snapshot(store.reader(db) ?=> Store, store.snapshot(db), access)
```

For a standalone directory, the equivalent read starts with `pinned`.

```hirsel
let pin = codebase.pinned(dir, clock, 67108864)?
let steps = 1099511627776u64
let head = codebase.inspect(
    pin, steps,
    scoped fn(tx: store.Tx, s: codebase.Reads) -> Result[codebase.Ref, codebase.Error] {
        codebase.resolve_target(tx, s, project, "main")
    },
)?
let page = codebase.inspect(
    pin, steps,
    scoped fn(tx: store.Tx, s: codebase.Reads) -> Result[codebase.ReceiptPage, codebase.Error] {
        codebase.list_receipts_page(tx, s, head.edition, None, 8)
    },
)?
```

`pin_bytes` bounds pinned cold pages. `steps` limits each transaction.
File, page and receipt limits still belong to the individual operations.
An exhausted step budget returns `OutOfTime`. A Store refusal becomes
`Store(Full(...))`. The callback's own error passes through unchanged.
An error leaves the pin reusable.

Applications with a Store reader and snapshot can use `look_at`. Its outer
result covers the read transaction and the callback value can carry the
application's own errors.

### Sharing read access in a write transaction

A host with its own tables calls `declare_schema` inside its Store declaration.
Otherwise `open_schema` binds a writer. Keep the resulting `Schema` in the
host and call `let access = codebase.reads(schema)` once. Pass the consumer
only `access`, a transaction and its own table handles. The consumer can
read Codebase and update its own rows atomically. For example, inside a
`commit` callback the host can call `index_latest(mut tx, access, own, id)`.

```hirsel
fn index_latest(
    mut tx: store.Tx,
    access: codebase.Reads,
    own: store.Table[u64, u64],
    id: codebase.EditionId,
) -> Result[(), codebase.Error] {
    let edition = codebase.read_edition(tx, access, id)?
    let page = codebase.list_receipts_page(tx, access, edition.id, None, 1)?
    for receipt in page.receipts {
        store.put(mut tx, own, edition.id, receipt.id) ?=> Store
    }
    Ok(())
}
```

`Reads` is opaque. It exposes neither raw handles nor a way back to
`Schema`. Even with a mutable transaction, operations such as
`record_receipt` and `edit_change` require `Schema`. A `Pin` keeps only
read access and gives it to each `inspect` callback.

**Read access covers all Codebase projects in the Store.** It includes
drafts, reviews, receipts and content addressed by digest. Selecting a
project or checking `edition.project` filters an operation. It does not
restrict what the holder can read. A host that needs to restrict visibility
must keep `Reads` and return only the selected data. Other authority stays
with its holder, including a writer schema, a database or the ability to
bind declarations, raw Store handles and directory access.

The host keeps `Reads`. The compiler child receives only protocol replies
for objects reachable from the selected root, even when the host can read
other projects or supplies a base edition for cache reuse.

Writes that take a `mut tx` belong inside `commit`. When one returns an error, the transaction must be given up, which `commit` does if its body returns that error. An application that runs its own transactions must wait for the ticket before it reports success.

A transaction writes at most about 16 MiB. `stage_blob` and `import_tree` use several. Any other operation that would write more fails with `Store(Full(_))` or another Store error and changes nothing.

The memory for content that is read or written comes from the caller's process and the Store's share, so both need room for the largest file they are to handle.

## Pinned Read API (for Exporters, Compilers, and Read-Only Tools)

Each read takes a `store.Tx` and `Reads`. It sees the transaction's view, including earlier writes in the same transaction. Use `inspect` for repeated reads on a pinned snapshot.

```hirsel
/// Where a target stands.
pub fn resolve_target(
    tx: store.Tx,
    schema: Reads,
    project: String,
    target: String,
) -> Result[Ref, Error]

pub fn read_edition(tx: store.Tx, schema: Reads, edition_id: EditionId) -> Result[Edition, Error]

/// The edition and those that led to it, each once and from the highest ID down, so each comes
/// before its parents. At most `limit` of them: start again from the parents of the last few to go
/// on.
pub fn walk_history(
    tx: store.Tx,
    schema: Reads,
    start_edition: EditionId,
    limit: u64,
) -> Result[List[Edition], Error]

/// The encoding of a directory as stored, unchecked.
pub fn read_directory_bytes(tx: store.Tx, schema: Reads, dir_id: Digest) -> Result[Bytes, Error]

/// A directory, checked against its ID.
pub fn read_directory(
    tx: store.Tx,
    schema: Reads,
    dir_id: Digest,
    limits: Limits,
) -> Result[source_tree.directory.Directory, Error]

pub fn read_blob_size(tx: store.Tx, schema: Reads, blob_id: Digest) -> Result[u64, Error]

/// Reads only overlapping chunks of a sealed file. The result stops at the end of the file.
pub fn read_blob_range(
    tx: store.Tx,
    schema: Reads,
    blob_id: Digest,
    offset: u64,
    length: u64,
    limits: Limits,
) -> Result[Bytes, Error]

/// The bytes of a file or of a link's target, checked against their ID. Whether they are a file, an
/// executable or a link is said by the directory entry.
pub fn read_blob_bytes(
    tx: store.Tx,
    schema: Reads,
    blob_id: Digest,
    limits: Limits,
) -> Result[Bytes, Error]

/// The entry at a path below a root, or None. Reads one directory for each name in the path.
pub fn read_path(
    tx: store.Tx,
    schema: Reads,
    root: Digest,
    path: String,
    limits: Limits,
) -> Result[Option[source_tree.directory.Entry], Error]

/// The files and links of a tree in the byte order of their paths.
pub type TreePage: shareable + send {
    entries: List[(String, source_tree.directory.Entry)],
    /// Give this as `after_path` for the next page. None after the last entry.
    next_cursor: Option[String],
}

/// Up to `limit` files and links after a path, which need not exist. Folders wholly before it are
/// not read. A page ends early once it has read `limits.tree.held` bytes of directories.
pub fn list_tree_page(
    tx: store.Tx,
    schema: Reads,
    root: Digest,
    after_path: Option[String],
    limit: u64,
    limits: Limits,
) -> Result[TreePage, Error]

/// Where two trees differ, in the byte order of the paths. Folders that are equal are not read.
pub fn diff_roots(
    tx: store.Tx,
    schema: Reads,
    left_root: Digest,
    right_root: Digest,
    limits: Limits,
) -> Result[List[source_tree.tree.Difference], Error]
```

`list_tree_page` and `diff_roots` order whole paths by their bytes, so `a.txt` comes before `a/b`.

## Content

For a service handling one transaction per call, choose a chunk width when declaring the schema.
Keep an opaque `Upload` per active transfer in the service's own Store rows. Part zero starts a
transfer or restarts it from the beginning. Send consecutive parts of that width, with a possibly
shorter last part. Retrying a subsequent part with identical bytes leaves it unchanged. At the end
pass the expected content ID and size to `seal_upload` and remove the cursor in the same transaction.
For empty files pass `None`. Sealing checks the full SHA-256 before attaching the staged chunks.
Abandoning a transfer leaves its chunks for `sweep_uploads`. A range read touches only the chunks
that intersect the request. Use `read_blob_bytes` for full-file digest verification on read.

```hirsel
pub opaque type Upload: codec + shareable + send

pub fn stage_part(
    mut tx: store.Tx,
    schema: Schema,
    previous: Option[Upload],
    index: u64,
    data: Bytes,
    limits: Limits,
) -> Result[Upload, Error]

pub fn seal_upload(
    mut tx: store.Tx,
    schema: Schema,
    upload: Option[Upload],
    content: Content,
    limits: Limits,
) -> Result[Content, Error]
```

```hirsel
/// Content that the Store holds, as an edit names it.
pub type Content: codec + key + shareable + send {
    id: Digest,
    size: u64,
}

/// Stores the bytes of a file under their SHA-256, unless the Store has them. Several transactions
/// write large content. It is durable with the first durable commit that follows, which includes
/// that of any edit that names it.
pub fn stage_blob(
    mut db: store.Db,
    schema: Schema,
    data: Bytes,
    limits: Limits,
) -> Result[Content, Error] waits

/// Stores the target of a symbolic link, as `stage_blob` does for a file. Edits store the targets
/// they name themselves.
pub fn stage_link(
    mut db: store.Db,
    schema: Schema,
    target: Bytes,
    limits: Limits,
) -> Result[Content, Error] waits

/// As `stage_blob`, in the caller's transaction. The Store refuses a transaction of more than about
/// 16 MiB.
pub fn put_blob(
    mut tx: store.Tx,
    schema: Schema,
    data: Bytes,
    limits: Limits,
) -> Result[Content, Error]

/// Removes up to `limit` rows of uploads that began before `stale_before_ms` and never became
/// content, and returns how many it removed. Zero means that none are left.
pub fn sweep_uploads(
    mut tx: store.Tx,
    schema: Schema,
    stale_before_ms: u64,
    limit: u64,
) -> Result[u64, Error]
```

A link in an edit carries its own target, so only files must be staged before an edit names them.

## Team Workflow

### Requests that are sent again

Every request has a `request_key`. With a key, the answer is kept in the same transaction as the work. The same request with the same key returns that answer and does nothing more. Another request with that key fails with `KeyReused`. Keys are per project. A request that failed keeps nothing, so its key is still free.

### Types

```hirsel
/// A line of work of its own, such as that of one author or agent.
pub type Change: codec + shareable + send {
    project: String,
    name: String,
    /// The edition it started from or was last rebased onto.
    base: EditionId,
    tip: Ref,
    author: String,
    created_ms: u64,
}

/// A change's edition put forward for a target.
pub type Proposal: codec + key + shareable + send {
    id: ProposalId,
    project: String,
    change: String,
    target: String,
    /// Stays as proposed when the change goes on.
    edition: EditionId,
    root: Digest,
    /// The target when this was proposed.
    observed: Ref,
    author: String,
    message: String,
    created_ms: u64,
    state: ProposalState,
    /// In the order they were given. Whether they allow a landing is for the application to say.
    reviews: List[Review],
    /// The last conflict of an attempt to land it.
    conflict: Option[ConflictId],
}

pub type ProposalState: codec + key + shareable + send =
    Open
    /// The target as the landing left it.
    | Landed(Ref)
    /// A resolution made this edition of the change, which needs a proposal of its own.
    | Superseded(EditionId)

pub type Verdict: codec + key + shareable + send = Approve | Reject | Comment

pub type Review: codec + key + shareable + send {
    reviewer: String,
    verdict: Verdict,
    note: String,
    at_ms: u64,
}

pub type ConflictKind: codec + key + shareable + send =
/// An edit named an older Ref of its change, or guarded a path by what is no longer there.
    StaleWrite
    /// A landing or a rebase found edits that a three-way merge can't decide.
    | MergeConflict

pub type ClashReason: codec + key + shareable + send =
/// Both sides changed the file or link, each in its own way.
    BothChanged
    /// One side has a file or link where the other has a folder.
    | FileAgainstFolder
    /// The edit's guard names another entry than `ours`.
    | WrongGuard

/// A path to be decided, with what each side has there.
pub type Clash: send {
    path: String,
    why: ClashReason,
    base: Option[source_tree.directory.Entry],
    ours: Option[source_tree.directory.Entry],
    theirs: Option[source_tree.directory.Entry],
}

/// Two competing edits, both kept whole. Nothing was overwritten or marked up.
pub type Conflict: send {
    id: ConflictId,
    project: String,
    change: String,
    kind: ConflictKind,
    /// For a merge, the target.
    target: Option[String],
    /// For a landing, its proposal.
    proposal: Option[ProposalId],
    base_root: Digest,
    /// What stands: the change's tip for a stale write, or the target's head for a merge.
    ours: Ref,
    /// The tree of the edit that lost, or of the change.
    theirs_root: Digest,
    /// For a merge, the change's edition.
    theirs_edition: Option[EditionId],
    /// The merged tree. At the path of each clash it has what `ours` has.
    draft_root: Digest,
    clashes: List[Clash],
    author: String,
    message: String,
    created_ms: u64,
    /// The edition that settled it.
    resolved: Option[EditionId],
}

pub type Saved: codec + shareable + send = Saved(Ref) | Stale(ConflictId)

pub type Landing: codec + shareable + send = Landed(Ref) | Conflicted(ConflictId)

pub type Rebase: codec + shareable + send = Rebased(Ref) | Conflicted(ConflictId)

pub type RebaseDraft: send {
    base: EditionId,
    head: Ref,
    root: Digest,
    clashes: List[Clash],
}

pub type CreateProject: send {
    project: String,
    target: String,
    author: String,
    message: String,
    request_key: Option[String],
}

pub type ImportFile: send {
    path: String,
    /// `File` names content that is staged. `Remove` is refused.
    next: source_tree.tree.Next,
}

pub type ImportTree: send {
    project: String,
    target: String,
    /// The target as the importer knows it.
    expected: Ref,
    /// The whole new tree, in any order.
    files: List[ImportFile],
    author: String,
    message: String,
    request_key: Option[String],
}

pub type ChangeStart: codec + shareable + send = Target(String) | At(EditionId)

pub type OpenChange: send {
    project: String,
    change: String,
    from: ChangeStart,
    author: String,
    request_key: Option[String],
}

pub type EditChange: send {
    project: String,
    change: String,
    /// The tip that the edits were made on.
    expected: Ref,
    /// Guarded by the entries in the tree of `expected`. All take effect together.
    edits: List[source_tree.tree.Change],
    author: String,
    message: String,
    request_key: Option[String],
}

pub type ProposeChange: send {
    project: String,
    change: String,
    /// The tip to propose.
    expected: Ref,
    target: String,
    author: String,
    message: String,
    request_key: Option[String],
}

pub type ReviewProposal: send {
    project: String,
    proposal: ProposalId,
    /// The edition that was reviewed, which must be the proposed one.
    edition: EditionId,
    reviewer: String,
    verdict: Verdict,
    note: String,
    request_key: Option[String],
}

pub type LandProposal: send {
    project: String,
    proposal: ProposalId,
    /// Lands only on this head, such as the one whose merge was tested. None takes any.
    expected: Option[Ref],
    author: String,
    message: String,
    request_key: Option[String],
}

pub type RebaseChange: send {
    project: String,
    change: String,
    expected: Ref,
    target: String,
    author: String,
    message: String,
    request_key: Option[String],
}

pub type Settle: send = Ours | Theirs | Put(source_tree.tree.Next)

pub type Choice: send {
    path: String,
    settle: Settle,
}

pub type ResolveConflict: send {
    project: String,
    conflict: ConflictId,
    /// One for each clash.
    choices: List[Choice],
    /// Further edits, guarded by the entries in the conflict's draft.
    edits: List[source_tree.tree.Change],
    author: String,
    message: String,
    request_key: Option[String],
}

pub type RevertTarget: send {
    project: String,
    target: String,
    expected: Ref,
    /// An edition that led to the target's head, whose tree the target gets back.
    to: EditionId,
    author: String,
    message: String,
    request_key: Option[String],
}
```

### Operations

```hirsel
/// Creates a project with one target, at an edition without files.
pub fn create_project(
    mut tx: store.Tx,
    schema: Schema,
    request: CreateProject,
) -> Result[Ref, Error]

/// Gives a target an edition of exactly these files. The directories are written over several
/// transactions and the edition last, so an import that stops half way leaves the target as it was
/// and can be run again. Returns once the import is durable.
pub fn import_tree(
    mut db: store.Db,
    schema: Schema,
    request: ImportTree,
    limits: Limits,
) -> Result[Ref, Error] waits

/// Starts a change from a target's head or from any edition of the project. Its generation starts
/// at 1.
pub fn open_change(mut tx: store.Tx, schema: Schema, request: OpenChange) -> Result[Ref, Error]

pub fn read_change(
    tx: store.Tx,
    schema: Reads,
    project: String,
    change: String,
) -> Result[Change, Error]

/// Saves edits as a new edition of the change. The tree need not build. An edit that was made on
/// another tip, or whose guard doesn't hold, is kept whole as a `StaleWrite` conflict, and the tip
/// stays. Edits that change nothing leave the tip too.
pub fn edit_change(
    mut tx: store.Tx,
    schema: Schema,
    request: EditChange,
    limits: Limits,
) -> Result[Saved, Error]

/// A deliberate save makes a new edition even for identical bytes.
/// With (target, observed), apply the batch to observed.root and guard both that target and
/// request.expected. Either move leaves the change untouched and keeps a StaleWrite conflict.
/// Both refs participate in the request fingerprint.
pub fn save_draft(
    mut tx: store.Tx,
    schema: Schema,
    request: EditChange,
    onto: Option[(String, Ref)],
    limits: Limits,
) -> Result[Saved, Error]

/// Puts the change's tip forward for a target.
pub fn propose_change(
    mut tx: store.Tx,
    schema: Schema,
    request: ProposeChange,
) -> Result[ProposalId, Error]

/// Adds a review of the proposed edition and returns the number of reviews.
pub fn review_proposal(
    mut tx: store.Tx,
    schema: Schema,
    request: ReviewProposal,
) -> Result[u64, Error]

/// Lands a proposal. The target takes the proposed edition if that descends from its head, and else
/// a merge of the two. If they conflict, a `MergeConflict` is kept and the target stays.
pub fn land_proposal(
    mut tx: store.Tx,
    schema: Schema,
    request: LandProposal,
    limits: Limits,
) -> Result[Landing, Error]

/// Prepare against one pinned snapshot. Inspect the result with rebase_draft and diff_rebase.
/// resolve_files takes merged bytes in clash order before the guarded write.
pub fn prepare_rebase(tx: store.Tx, schema: Reads, request: RebaseChange, limits: Limits) -> Result[PreparedRebase, Error]
pub fn apply_prepared_rebase(mut tx: store.Tx, schema: Schema, plan: PreparedRebase) -> Result[Rebase, Error]
pub fn prepare_land(tx: store.Tx, schema: Reads, request: LandProposal, limits: Limits) -> Result[PreparedLand, Error]
pub fn apply_prepared_land(mut tx: store.Tx, schema: Schema, plan: PreparedLand) -> Result[Landing, Error]
pub fn prepare_edit(tx: store.Tx, schema: Reads, request: EditChange, limits: Limits) -> Result[PreparedEdit, Error]
pub fn apply_prepared_edit(mut tx: store.Tx, schema: Schema, plan: PreparedEdit) -> Result[Ref, Error]
pub fn prepare_blob(take data: Bytes, limits: Limits) -> Result[PreparedBlob, Error]
pub fn put_prepared_blob(mut tx: store.Tx, schema: Schema, blob: PreparedBlob) -> Result[Content, Error]

/// Brings a target's head into a change. The tip stays if the head already led to it, or if the two
/// conflict, which keeps a `MergeConflict`.
pub fn rebase_change(
    mut tx: store.Tx,
    schema: Schema,
    request: RebaseChange,
    limits: Limits,
) -> Result[Rebase, Error]

/// Settles every clash of a conflict and saves the result as a new edition of its change, to be
/// tested and proposed like any other. A target never moves by this. The change must still be where
/// the conflict found it.
pub fn resolve_conflict(
    mut tx: store.Tx,
    schema: Schema,
    request: ResolveConflict,
    limits: Limits,
) -> Result[Ref, Error]

pub fn read_proposal(
    tx: store.Tx,
    schema: Reads,
    proposal: ProposalId,
) -> Result[Proposal, Error]

pub fn read_conflict(
    tx: store.Tx,
    schema: Reads,
    conflict: ConflictId,
) -> Result[Conflict, Error]

/// Gives a target the tree of an earlier edition back, as a new edition with the next generation.
/// Proposals that observed the target before this no longer land, and Refs read before it no longer
/// match. The editions between stay in the history.
pub fn revert_target(
    mut tx: store.Tx,
    schema: Schema,
    request: RevertTarget,
) -> Result[Ref, Error]
```

- **Parents of an edition.** None for a project's first edition. One for an edit, an import or a revert. A merge has the side it was merged into first. The resolution of a `MergeConflict` is a merge. The resolution of a `StaleWrite` has one parent.
- **Reviews do not gate a landing.** The application reads `reviews` and decides.
- **A conflict can be resolved while its change is where the conflict found it.** After that, `resolve_conflict` fails with `StaleRef`. The trees `theirs_root` and `draft_root` stay readable.
- **A revert ends every proposal that observed the target before it.** Landing one fails with `ObsoleteProposal`. Propose the change again to land it.
- **A file and a folder of the same name can't be in one tree.**

## Build and Test Receipts

```hirsel
/// What was asked of a build. Receipts of the same job on different editions can be compared.
pub type BuildJob: codec + key + shareable + send {
    /// Such as `check`, `build` or `test`.
    command: String,
    /// The package's folder below the root, or `.`.
    member: String,
    platform: String,
    profile: String,
    flags: List[String],
}

/// The outcome of a job on one edition, with all it depended on.
pub type Receipt: codec + shareable + send {
    id: ReceiptId,
    edition: EditionId,
    root: Digest,
    job: BuildJob,
    /// The SHA-256 of the lock file that was used.
    lock: Option[Digest],
    toolchain: String,
    passed: bool,
    /// The SHA-256 of what was built. The Store need not have its bytes.
    output: Option[Digest],
    diagnostics: String,
    created_ms: u64,
}

pub type RecordReceipt: send {
    edition: EditionId,
    /// The root that the compiler was given.
    root: Digest,
    job: BuildJob,
    lock: Option[Digest],
    toolchain: String,
    passed: bool,
    output: Option[Digest],
    diagnostics: String,
    request_key: Option[String],
}

/// What a receipt must be for to count.
pub type ReceiptInputs: send {
    edition: EditionId,
    root: Digest,
    job: BuildJob,
    lock: Option[Digest],
    toolchain: String,
}

/// Adds a receipt to those of its edition. None is ever replaced. Refuses one whose root is not
/// that of the edition.
pub fn record_receipt(
    mut tx: store.Tx,
    schema: Schema,
    request: RecordReceipt,
) -> Result[ReceiptId, Error]

pub type ReceiptPage: shareable + send {
    receipts: List[Receipt],
    next_cursor: Option[ReceiptId],
}

/// Up to limit receipts of one edition, newest first. Start with None and pass
/// next_cursor as after for each later call. A returned None means exhausted.
/// The exclusive ID bound skips newer rows. The index reads at most limit + 1
/// records, including the lookahead. ZeroLimit rejects a zero page size.
pub fn list_receipts_page(
    tx: store.Tx,
    schema: Reads,
    edition: EditionId,
    after: Option[ReceiptId],
    limit: u64,
) -> Result[ReceiptPage, Error]

/// The newest passing receipt of a job for an edition or, if it has none, for the nearest of up to
/// `limit` editions that led to it. It speaks for its own edition only: compare `edition` before
/// taking it for `start_edition`'s.
pub fn latest_good_receipt(
    tx: store.Tx,
    schema: Reads,
    start_edition: EditionId,
    job: BuildJob,
    limit: u64,
) -> Result[Option[Receipt], Error]

/// Returns the receipt if it is for exactly these inputs, passed or not. Any difference is an error,
/// also if the receipt's edition has the same root.
pub fn verify_receipt_matches(
    tx: store.Tx,
    schema: Reads,
    receipt: ReceiptId,
    inputs: ReceiptInputs,
) -> Result[Receipt, Error]
```

Diagnostics have at most 4 MiB. A failed receipt never replaces a passing one.

## Compiler Demand Protocol

Start one `compiler_tree(build.head.root)` per run and pass it with the same
pin to every `serve_request`. Each verified directory adds its children by
kind. A compiler can cache any subset of the parents. On an unfamiliar ID,
the host searches the remaining directories in batches and remembers the
results. A run with no demands reads no directories. A request outside the
tree or for the wrong kind fails the whole batch with `Protocol(OutsideTree(id))`.
Only a reachable ID absent from the Store gets a `Missing` item.

A frame is a tag byte, the payload's length as a little-endian `u32`, and the payload. A payload has at most `MAX_FRAME_PAYLOAD` bytes (65 MiB).

| Tag | Frame | Payload |
| --- | --- | --- |
| `0x01` | `NeedDirs` | count, then that many IDs of 32 bytes |
| `0x02` | `NeedFiles` | count, then that many IDs of 32 bytes |
| `0x03` | `Finished` | exit code in one byte, then the output |
| `0x81` | `Dirs`, answers `NeedDirs` | count, then the items |
| `0x82` | `Files`, answers `NeedFiles` | count, then the items |

Counts are little-endian `u32`s, and a request names at least one ID. An item is a status byte and what follows from it:

| Status | Item | Followed by |
| --- | --- | --- |
| `0x00` | `Missing` | nothing |
| `0x01` | `Found` | the length as a little-endian `u32`, then the bytes |
| `0x02` | `TooLarge` | the actual size as a little-endian `u64` |

```hirsel
/// The bytes before a payload.
pub const FRAME_HEADER: u64 = 5

/// A file of 64 MiB and room for its framing.
pub const MAX_FRAME_PAYLOAD: u64 = 68157440

pub type ProtocolError: codec + key + shareable + send =
/// The bytes end before the frame does.
    Truncated
    | TrailingBytes
    | UnknownTag(u8)
    | UnknownStatus(u8)
    /// The payload is, or would be, larger than `MAX_FRAME_PAYLOAD`.
    | Oversize(u64)
    /// A request names nothing.
    | NoItems
    /// The requested kind and digest are not reachable from this run's root.
    | OutsideTree(Digest)

pub type FrameHeader: plain {
    tag: u8,
    payload: u64,
}

/// What a compiler sends.
pub type Request: send =
    NeedDirs(List[Digest])
    | NeedFiles(List[Digest])
    /// The last frame, with the command's own output.
    | Finished(exit_code: u8, output: Bytes)

pub type Item: send + key =
    Missing
    | Found(Bytes)
    /// There, but larger than is served.
    | TooLarge(u64)

/// What a compiler gets, with one item for each ID it asked for, in that order.
pub type Reply: send = Dirs(List[Item]) | Files(List[Item])

/// Reads the first `FRAME_HEADER` bytes of a frame. Refuses a payload that is too large, so that no
/// room is made for one.
pub fn decode_header(header: Bytes) -> Result[FrameHeader, Error]

pub fn encode_request(request: Request) -> Result[Bytes, Error]

/// Reads one whole frame from a compiler.
pub fn decode_request(frame: Bytes) -> Result[Request, Error]

pub fn encode_reply(reply: Reply) -> Result[Bytes, Error]

/// Reads one whole frame sent to a compiler.
pub fn decode_reply(frame: Bytes) -> Result[Reply, Error]

pub fn compiler_tree(root: Digest) -> CompilerTree

/// Answers only for the selected tree. Missing denotes a reachable object absent
/// from the Store. File payloads are sized before any file is read.
pub fn serve_request(
    pin: Pin,
    steps: u64,
    mut tree: CompilerTree,
    request: Request,
    limits: Limits,
) -> Result[Option[Reply], Error] waits
```
