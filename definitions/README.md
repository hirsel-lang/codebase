# Editing by name

Use `hirsel.ai/codebase_definitions@0` with the Store and schema of
`hirsel.ai/codebase@0`. Core saves exact bytes. This optional library uses
the compiler parser to index a pinned edition in memory. Keep one draft
per open change and reuse it across reads and edits.

```hirsel
let mut work = definitions.draft(db, schema, "events", "capacity")?
let item = definitions.get(definitions.current(work), "calendar/store.rsvp")?
let answer = definitions.edit(mut db, schema, mut work,
    [definitions.Replace(clone(item.version), b"limit = 10", b"limit = 12")],
    "Ada", "Raise the limit")?
let saved = definitions.tip(work)
```

## Read and search

- Workspace addresses use `package/module.name`, with the package’s last
  component. Single packages use `module.name`. Nested modules use slashes.
  A unique short name works too. `Ambiguous` lists the usable choices.
- Directly preceding comments belong to the item. A blank line separates
  comments, and `//!` belongs to the module. `module#before:name` and
  `module#end` name intervening text. `pieces(index, entry)` gives the
  ordered partition, including gaps. Whole entries are readable by name.
- `load(pin, root)` and `index(entries)` also give an index. `problems`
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

`edit` refreshes a moved tip and retries against the latest bytes. An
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

`definitions.tools()` returns `find`, `read`, `edit` and `affected_tests`.
Each tool carries its name, model description, generated JSON Schema and
callable. Store the tool with its registration. Pass the original JSON
arguments and return the resulting text unchanged. One session owns the
draft for this change. The author and compiler capabilities stay with the
host.

```hirsel
let mut session = definitions.Session(
    schema, draft: take work, author: "Ada",
    tests: test_host, resolver: new_resolver,
)
for take tool in definitions.tools() {
    register(take tool)
}
// On a call, look up the registered tool by name.
let answer = tool.call(mut db, mut session, arguments)
```

Here `register` is the host's registry. Use `tool.name`, `tool.description`
and `tool.input_schema` when advertising it. `new_resolver()` supplies the
`Resolver` above only when a batch requests a rename. `test_host` is the
[compiler client's TestHost](../client/README.md#affected-tests).
The schema and the decoder share a single `std.json.interop` format.
Unknown fields are refused.

For example, call `read` with
`{"items":[{"address":"calendar/store.rsvp"}]}`. Copy the address and
version from the result into the target of an edit.

```json
{"message":"Raise the limit","edits":[{"ReplaceText":{"target":{"address":"calendar/store.rsvp","version":"<version from read>"},"old":"limit = 10","text":"limit = 12"}}]}
```

Call `affected_tests` with `{}` to ask about the saved draft. The typed
library call is `definitions.affected_tests(db, schema, work, test_host)`.
