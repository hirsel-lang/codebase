# Editing by name

Use `hirsel.ai/codebase_definitions@0` with the Store and schema of
`hirsel.ai/codebase@0`. Core saves exact bytes. This optional library uses
the compiler parser to index an edition in memory. Examples use dependency
aliases `source` for this package and `codebase` for core. Inside a write
transaction with a bound Codebase schema you can edit directly.

```hirsel
let mut work = source.definitions.draft(tx, codebase.reads(schema), "events", "capacity")?
let item = source.definitions.get(source.definitions.current(work), "calendar/store.rsvp")?
let answer = source.definitions.edit(mut tx, schema, mut work,
    [Replace(clone(item.version), b"limit = 10", b"limit = 12")],
    "Ada", "Raise the limit")?
let saved = source.definitions.tip(work)
```

The host commits the transaction. Only publish the reply or cache the
updated draft after commit. Discard both if the host rolls back. The
library rolls back its own writes on refusal, so a handler may return the
refusal as text while committing other work.

## Read and search

- Workspace addresses use `package/module.name`, with the package’s last
  component. Single packages use `module.name`. Nested modules use slashes.
  A unique short name works too. `Ambiguous` lists the usable choices.
- Directly preceding comments belong to the item. A blank line separates
  comments, and `//!` belongs to the module. `module#before:name` and
  `module#end` name intervening text. `pieces(index, entry)` gives the
  ordered partition, including gaps. Whole entries are readable by name.
- `load(tx, access, root)` and `index(entries)` also give an index. `problems`
  locates parse failures. An unsplittable entry stays readable and can be
  repaired with `Set` or `Replace`. `read` accepts multiple requests with
  optional half-open byte ranges. Every digest covers the entire target.
- `find` takes `Name`, `Exact` bytes or a UTF-8 regex `Pattern`. A match
  spanning pieces belongs to the whole entry. Hit offsets are target-relative.

## Save

All edits refer to the same input. `Replace` requires one exact match.
`Set`, `Delete` and `Create` support binary entries. `Add(anchor, Before,
text)` and `Move(item, anchor, After)` insert with one separating newline.
Anchors and items are versions. Overlaps and malformed changed sources
refuse the batch. Syntax errors include entry-relative byte offsets.

`edit` refreshes a moved tip before comparing the target versions. An
`Outdated` reply carries the current reading. A missing target gives
`Missing`. Success writes one guarded edition with the original entry
modes and returns changed versions, removed addresses and renames.
`preview(index, edits)` returns a new index and the same report in memory.

Editing a definition reparses the touched entries. A moved tip, changes
to the entry list or edits to package manifests rebuild the index.
Type errors can be saved. Use the ordinary check or build receipt for
the saved edition to show diagnostics. Reads and saves run no type check.

## Rename

Only `Rename(version, new_name, Resolver(workspace: resolve))` requests
compiler references. The caller’s `resolve` accepts a
`workspace_analysis.workspace.WorkspaceSnapshot` and returns a
`workspace_analysis.workspace.Workspace` for exactly that input. Supply
the toolchain and verified dependency contents there. The library requests
references before and after the batch to guard against capture. It qualifies
calls at risk of local capture and refuses incomplete resolution.
`renames(edition)` reads the structured edition message trailer.

Rename supports functions and constants. Compiler reference queries omit
type annotation sites, so type rename is refused.

## Register the tools

Register `find`, `read` and `edit` without any compiler capabilities.
Use each tool’s `name`, `description` and generated JSON `input_schema`.
A call needs only the transaction, the host’s project and change names,
the author for writes and the original JSON arguments. Return the text
unchanged. No session survives between calls.

```hirsel
for take tool in source.definitions.tools() {
    register(take tool)
}
```

Dispatch on `tool.call` in the matching host handler. For example, in
a read transaction, including one opened on a snapshot by
`codebase.inspect`, use the supplied `codebase.Reads`.

```hirsel
if let Query(run) = view tool.call {
    return run(tx, access, project, change, arguments)
}
```

In a Place transaction handler with the full schema use the write variant.

```hirsel
if let Write(run) = view tool.call {
    return run(mut tx, schema, project, change, author, arguments)
}
```

Use `source.definitions.tools_with(rename, tests)` for optional operations.
Both arguments default to `None` in `tools()`. Supply
`Some(source.definitions.RenameProvider(create: new_resolver))` to include
`RenameItem` in the edit schema. The factory returns the resolver above
only when requested and must run without waiting.

For `affected_tests`, supply a callback using the
[compiler client](../client/README.md#affected-tests) and its `test_host`.

```hirsel
let tests = source.definitions.TestProvider(
    query: fn(pin: codebase.Pin, work: codebase.Change) -> Result[(List[String], bool), codebase.Error] {
        let answer = client.affected_tests(pin, work, test_host)?
        Ok((clone(answer.tests), answer.complete))
    },
)
let tools = source.definitions.tools_with(None, Some(take tests))
```

Run `Explain(run)` outside transactions as
`run(pin, project, change, arguments)`. Supply a `codebase.Pin` from
`codebase.pin_snapshot` so the change and its compiler inputs agree.

For example, call `read` with
`{"items":[{"address":"calendar/store.rsvp"}]}`. Copy the address and
version from the result into the target of an edit.

```json
{"message":"Raise the limit","edits":[{"ReplaceText":{"target":{"address":"calendar/store.rsvp","version":"<version from read>"},"old":"limit = 10","text":"limit = 12"}}]}
```

Call `affected_tests` with `{}` to ask about the saved draft. The typed
library call is `definitions.affected_tests(db, schema, work, test_host)`.
