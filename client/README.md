# Compiler and merge client

`hirsel.ai/codebase_client@0` is optional. The examples use the dependency
name `client` alongside `codebase`, `store` and `std`. Use the same Codebase
root as the client package. The [CLI manifest](../cli/hirsel.hdata) shows
the dependency authorities. The pipe operations reach `Net` and waiting
for a child reaches `Exec`. The host chooses how to launch the children.
The library needs neither a Codebase executable nor a Store directory.

## Check and record one edition

The host can resolve a target, a change tip or a saved edition inside its
own transaction. `prepare` checks the project and root, resolves the optional
base edition and constructs the compiler arguments. Use `compiler("build")`
or `compiler("test")` for other jobs. JSON is on by default. Keep it enabled
for root, profile, exit and demand validation. The plain output mode used
by the CLI has no structured compiler identity or root to verify.

This example uses an existing `db`, bound `schema` and an `Exec` profile
named `hirsel`. The pin supplies `codebase.Reads` to `prepare`. The host keeps
its `codebase.Schema` to record the receipt alongside its own rows.

```hirsel
let access = codebase.reads(schema)
let pin = codebase.pin_snapshot(store.reader(db) ?=> Store, store.snapshot(db), access)
let options = client.compiler("check")
let build = codebase.inspect(
    pin, steps,
    scoped fn(tx: store.Tx, s: codebase.Reads) -> Result[client.Build, codebase.Error] {
        let head = codebase.resolve_target(tx, s, project, "main")?
        client.prepare(tx, s, project, head, options)
    },
)?
let child = exec.spawn(x, Launch(
    program: "hirsel", args: clone(build.argv), env: [], dir: "work", path: "",
    io: Streams(stdin: Piped, stdout: Piped, stderr: Discard),
)) ?=> |_| Failed("cannot launch compiler")
let done = client.communicate(pin, steps, limits, build, take child)?
let client.Completed(receipt: take checked, ..) = take done
let receipt = checked?
let id = codebase.commit(
    mut db,
    scoped fn(mut tx: store.Tx) -> Result[u64, codebase.Error] {
        codebase.record_receipt(mut tx, schema, receipt)
    },
)?
```

`communicate` reads each request against the pin, closes both pipes and
waits for the child outside Store transactions. It returns stdout, status,
demand counts and a separate receipt result. A failed check can yield a
valid negative receipt. A mismatched compiler reply yields an error in
`receipt`. If the target advances, the receipt still names the original
edition. A host updating another target-specific row can compare the current
ref with `build.head` inside the same transaction before that update.

## Integrate a change

1. In a write transaction call `client.plan_merge(mut tx, schema, request, limits)`
   with a `codebase.RebaseChange` and the expected draft ref. Commit the
   candidate's structural rows. Neither ref moves.
2. Pin the committed snapshot as above. Call
   `client.preview(pin, steps, take candidate)`. The preview contains
   the source snapshots and any same-file replacements. When
   `client.needs_analysis(preview)` is false, read the structural
   clashes from `client.report(preview)`.
3. Otherwise launch `hirsel lsp` with piped stdin and stdout and inherited
   or discarded stderr. Call `client.analyze(mut preview, take server)`
   outside the transaction. The host can also supply the toolchain language
   server directly. `client.report(preview)` gives the status, original and
   target refs, base edition, conflict ID if any, JSON clash entries and
   the compiler's JSON-RPC response in `analysis`.
4. Only a clean preview can be staged. Call
   `client.stage_merge(mut db, schema, take preview)` to store any merged
   blobs, then `client.finish_merge(mut tx, schema, staged)` in a host write
   transaction. It rechecks both refs and advances only the draft. Abort
   the transaction on error. For a stale ref, start again with a new plan.
5. Test the returned edition, propose it and guard its landing separately.

The [consumer laws](../cli/laws.hirsel) use a live writer, pin before a
target move, record the old build, and check both stale completion paths
around a real language-server comparison.
