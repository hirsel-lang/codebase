# Codebase Local Git Export (`hirsel.ai/codebase_export`)

Optional, standalone one-way exporter that projects a Codebase `(project, target)` and its complete reachable accepted history from Store into a local Git repository on disk using pure Hirsel (`hirsel.ai/git`).

`core/` (`hirsel.ai/codebase`) has zero Git dependencies. This package lives alongside `core/` as an independent workspace member that depends on `hirsel.ai/codebase`, `hirsel.ai/source_tree`, and `hirsel.ai/git`.

## Layout

- `export/hirsel.hdata` — package manifest (`hirsel.ai/codebase_export`, library module `codebase_export` and CLI module `main`)
- `export/types.hirsel` — `Config`, `RefOutcome`, `Exported`, `TargetSnapshot`, `Error`
- `export/identity.hirsel` — deterministic author/committer signature and commit message mapping
- `export/export.hirsel` — pinned read-only history walk, topological DAG export, blob/tree memoization, and safe ref updates
- `export/main.hirsel` — read-only Store CLI entry point
- `export/laws.hirsel` — unit and integration tests

## Public API (`codebase_export`)

Pass `codebase.Reads` as `schema` to the read operations below.
Call `codebase.reads` once on the bound schema. The CLI does this after
`store.bind_read_only`.

- `default_config() -> Config` — SHA-1, non-bare initialization, `refs/heads/<target>`, `codebase.default_limits()`, 256-edition history pages.
- `export_target(reader, snapshot, schema, project, target, destination, config) -> Result[Exported, Error] waits` — streams from a pinned read-only `(store.Reader, store.Snapshot)` using short `store.look_scoped` calls against `codebase`'s pinned read API (`resolve_target`, `walk_history`, `read_directory`, `read_blob_bytes`).
- `export_from_db(db, schema, project, target, destination, config)` — pins `(store.reader(db), store.snapshot(db))` once and calls `export_target`.
- `export_from_read_only(ro, schema, project, target, destination, config)` — pins a `store.ReadOnly` handle and calls `export_target`.
- `collect_target(tx, schema, project, target, config) -> Result[TargetSnapshot, Error]` and `write_snapshot(snapshot, destination, config) -> Result[Exported, Error] waits` — two-step API for callers already inside a read-only `store.Tx`.

### CLI

```sh
hirsel run export -- --store STORE_DIR --project NAME --target NAME --out GIT_DIR [--ref REF] [--bare] [--sha256]
```

The CLI opens the Store strictly read-only (`store.open_read_only` + `store.bind_read_only`).

## Deterministic Mapping

- **Parent topology:** Every edition reachable from the target head is collected across all `walk_history` pages and exported in strict topological order (parents before children), preserving exact `Edition.parents` order (0 parents for root, 1 for linear edits/imports/reverts, N in exact order for merges with first-parent = merged-into target side).
- **Author & committer:** Both author and committer signatures are derived deterministically from `Edition.author` and `Edition.created_ms`:
  - `Name <email>` is parsed and sanitized for Git (`<`, `>`, NUL, control characters, and disallowed edge punctuation stripped).
  - Bare names/handles derive `<slug>@codebase.local` (or `author-<sha256-prefix>@codebase.local` when no ASCII slug characters exist). Empty authors map to `unknown <unknown@codebase.local>`.
  - Timestamps map to `created_ms / 1000` in UTC (`+0000`).
- **Modes & content:**
  - `Leaf(Regular, ..)` → `100644` with exact blob bytes
  - `Leaf(Executable, ..)` → `100755` with exact blob bytes
  - `Leaf(Link, ..)` → `120000` with exact link target bytes
  - `Folder(..)` → `040000` (`40000` in Git tree encoding) with canonical Git tree ordering
  - Blob and directory `Digest -> git.object.Id` maps are memoized across editions so unchanged content is written once.
- **Bit-for-bit stability:** Exporting the same accepted editions twice (into the same repository or two fresh repositories) yields identical Git blob, tree, and commit OIDs.

## Idempotency & Ref Safety

- **Fresh or existing repository:** Opens an existing bare (`HEAD` + `objects/`) or standard (`.git/`) repository, or initializes a new repository when absent.
- **Idempotent repeat:** If the destination ref already points to the exported tip commit, the ref is left untouched and `Exported.outcome` is `Unchanged`.
- **Safe fast-forward:** If the destination ref points to a strict ancestor of the new exported tip, it advances atomically using compare-and-swap (`At(previous)`) and returns `FastForwarded(previous)`.
- **Diverged-ref refusal:** If the destination ref points to a commit that is neither equal to nor an ancestor of the exported tip, export fails with `Error::DivergedRef`, leaving both the existing Git ref and the Codebase target untouched. Symbolic and non-commit refs are similarly refused (`SymbolicRef`, `NonCommitRef`).

## Limits

- Strictly **one-way local export**: no remote pushes, no network transport, and no sync-back from Git into Codebase.
- Draft changes, unlanded proposals, conflicts, reviews, and build receipts remain in Codebase and are not exported.
- Commit messages containing NUL bytes are rejected because Git commit objects do not permit NUL bytes.
