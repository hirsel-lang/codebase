# Editing by name

Use `hirsel.ai/codebase_definitions@0` with the same Store and schema as
`hirsel.ai/codebase@0`. Core stores exact bytes. This optional package builds
a disposable index from a pinned edition using `source.syntax.read_document_tokens`.
It runs the compiler outside write transactions and has no filesystem or
network requirements of its own.

Pass a `workspace_analysis.workspace.new()` populated with the edition’s
toolchain inputs (`set_toolchain`, including the standard library capture)
and verified dependencies (`set_published_content` or `set_published_hpkg`).
The host controls access to the project, writable change and compiler inputs.
Keep the returned draft for that change.

```hirsel
let mut work = definitions.draft(db, schema, "events", "capacity", take compiler)?
let item = definitions.get(definitions.names(definitions.current(work)), "calendar/store.rsvp")?
let answer = definitions.edit(mut db, schema, mut work,
    [definitions.Replace(clone(item.version), b"limit = 10", b"limit = 12")],
    "Ada", "Raise the limit")?
let saved = definitions.tip(work)
```

- A workspace address is `package/module.name` using the package’s last
  component. A single package uses `module.name`. Nested modules use slashes.
  A unique short name works too. `Ambiguous` returns the usable choices.
  Directly preceding comments belong to the item. A blank line separates
  comments, and `//!` belongs to the module. `module#before:name` and
  `module#end` name intervening text. `pieces(index, entry)` gives the
  ordered partition, including gaps. Entries are also readable whole by name.
- `load(pin, root)` or `index(entries)` works without a checker. `problems`
  locates parse failures. An unsplittable entry stays readable and can be
  repaired with `Set` or `Replace`. `read` accepts multiple requests with
  optional half-open byte ranges. Every digest covers the entire target.
  `find` takes `Name`, `Exact` bytes or a UTF-8 regex `Pattern`. A match
  spanning pieces belongs to the whole entry. Hit offsets are target-relative.
  `uses(project, address)` looks up compiler-resolved references.
- `open(index, compiler)` and `preview(project, edits)` work in memory.
  All edits refer to the same input. `Replace` requires one exact match.
  `Set`, `Delete` and `Create` support binary entries. `Add(anchor, Before,
  text)` and `Move(item, anchor, After)` insert with one separating newline.
  Anchors and items are versions. Overlaps and malformed changed sources
  refuse the batch. Syntax errors include entry-relative byte offsets.
- `edit` refreshes a moved tip and retries against the latest bytes. An
  `Outdated` reply carries the current reading. A missing target gives
  `Missing`. Success writes one guarded edition with the original entry
  modes. `Rename` checks the declaration and every resolved use again after
  editing. It qualifies calls at risk of local capture and refuses unresolved
  changes. `renames(edition)` reads the structured edition message trailer.
  Rename supports functions and constants. Compiler reference queries omit
  annotation sites. For types, `uses` includes the referencing definitions
  in `owners` and marks the exact `hits` incomplete. Type rename is refused.
- The report lists new versions, removals, renames, affected callers, reachable
  tests and export permission changes. It subtracts old diagnostics by entry,
  owning item, rule, message and compared types, preserving multiplicity across
  line shifts. Type errors are saved. Always surface `incomplete` from reports
  and references. When it contains reasons, empty results prove nothing.
  A draft retains its dependency graph and permission summaries for the next
  edit. Opening a workspace still checks every declared member with tests.
