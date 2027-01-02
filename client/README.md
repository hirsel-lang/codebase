# Compiler and merge client

`hirsel.ai/codebase_client@0` is optional. The examples use the dependency
name `client` alongside `codebase`, `store` and `std`. Use the same Codebase
root as the client package. The [CLI manifest](../cli/hirsel.hdata) shows
the dependency authorities. The pipe operations reach `Net` and waiting
for a child reaches `Exec`. Supply `tasks: Tasks` and `c: Clock` for concurrent
stderr reads and child cleanup. The host chooses how to launch the children.
The library needs neither a Codebase executable nor a Store directory.

## Check and record one edition

The host can resolve a target, a change tip or a saved edition inside its
own transaction. `prepare` checks the project and root, resolves the optional
base edition and constructs the compiler arguments. Use `compiler("build")`
or `compiler("test")` for other jobs. JSON is on by default. Keep it enabled
for root, exit and demand validation. The plain output mode used
by the CLI has no structured compiler identity or root to verify.

This example uses an existing `db`, bound `schema` and an `Exec` profile
named `hirsel`. The host sets `deadline_ns` to an absolute monotonic time
in nanoseconds, or passes `None` to allow a compile of any duration.
The pin supplies `codebase.Reads` to `prepare`. The host keeps its
`codebase.Schema` to record the receipt alongside its own rows.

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
    io: Streams(stdin: Piped, stdout: Piped, stderr: Piped),
)) ?=> |_| Failed("cannot launch compiler")
let done = match client.communicate(pin, steps, limits, build, take child, tasks, c, deadline_ns) {
    Ok(take completed) => take completed,
    Error(client.CompilerError(cause: take why, stderr: take diagnostics)) => {
        let _ = stderr.write_bytes(err, diagnostics.data)
        return Error(take why)
    },
}
let client.Completed(receipt: take checked, ..) = take done
let receipt = checked?
let id = codebase.commit(
    mut db,
    scoped fn(mut tx: store.Tx) -> Result[u64, codebase.Error] {
        codebase.record_receipt(mut tx, schema, receipt)
    },
)?
```

`communicate` serves only `build.head.root` and its descendants. Protocol
I/O and the exit wait share the supplied deadline. Expiry returns
`CompilerError` with `cause: OutOfTime`. On failure or cancellation the
client sends SIGKILL to the process group and waits up to five seconds
for the direct child to exit. The runtime reaps it on release. The original
protocol or Store error remains in `cause` if cleanup also fails.

With `stderr: Piped`, a concurrent task keeps the first 65,536 bytes, then
drains the rest. Both `Completed.stderr` and `CompilerError.stderr` are
`std.exec.Capture` values with `data` and `truncated`. Unpiped stderr
yields an empty capture. The example forwards failure diagnostics to
`err: Stderr`. Waits for the compiler happen outside Store transactions.

`Completed` also returns stdout, status, demand counts and a separate receipt
result. A failed check can yield a valid negative receipt. A mismatched
compiler reply yields an error in
`receipt`. If the target advances, the receipt still names the original
edition. A host updating another target-specific row can compare the current
ref with `build.head` inside the same transaction before that update.

## Check or build a shader

Start with `let mut options = client.compiler("check")`. Set `options.member`
to the stored shader directory and `options.gpu` to `Some("plan.json")`.
Leave `options.output` unset. A successful check reports the product's
SHA-256 and byte count in JSON and records no artifact. To write a file,
start with `client.compiler("build")` and set `options.output` to
`Some("triple.spv")`.

Both commands take the plan's product by default. To select a different
product, set `options.emit` to e.g. `Some("wgsl")`. Use `options.product_store` to
select a GPU product cache directory. For remote execution set
`options.remote = true`. Leave `grants` empty and `platform` and
`package_store` unset. Set `options.self_profile` or `options.no_cache_write`
as needed. Use separate file paths in `options.metrics` and `options.trace`
to capture measurements and a Trace Event report.

To capture an input for replay, use `build`, set `options.emit = Some("job")` and
`options.output = Some("triple.job")`. Leave remote, product store,
frozen, cache and profiling options at their defaults.

`prepare` sets `build.job.platform` to `"gpu"` and keeps the plan path
in the job flags. Hirsel requests the [plan and sources](../README.md#check-or-build-a-shader-from-a-stored-edition)
through the same pinned tree connection. In JSON mode, `communicate`
checks `source_tree.gpu` against the requested plan, rejects a lock digest
and requires an output digest exactly when a build succeeds. Checks and
builds share validation of the compiler pin, selected product, GPU edition
and cache origin. Checked products require a read observation with no
effect, a null artifact and a positive size. Builds require the requested
artifact path and matching digest. Captured jobs must also match the
compiler's GPU edition digest.

## Integrate a change

1. Pin a snapshot in a bounded caller Unit. Inside `codebase.inspect`, call
   `client.preview(tx, reads, take request, limits)` with a `RebaseChange`
   naming the expected draft ref. The preview owns the structural merge,
   line replacements and compiler input. Nothing has been written.
2. When `client.needs_analysis(preview)` is false, inspect the clashes with
   `client.report(preview)`. Use `client.record_clashes(mut tx, schema, preview)`
   to persist that draft and obtain a conflict ID if needed.
3. Otherwise launch `hirsel lsp` with piped stdin and stdout and inherited
   or discarded stderr. Call `client.analyze(mut preview, take server)`
   outside the transaction. The report includes both refs, the base edition,
   analysis status and the compiler's JSON-RPC response.
4. For a clean report, call `client.finish_merge(mut tx, schema, preview)`
   in a write transaction. It rechecks both refs, installs the prepared
   directories and blobs, and advances only the draft. Abort on error.
   The [CLI](../cli/integrate.hirsel) returns the current ref on `StaleRef`
   and leaves the decision to start over to its caller.
5. Test the returned edition, propose it and guard its landing separately.

The [consumer laws](../cli/laws.hirsel) use a live writer, pin before a
target move, record the old build, and check both stale completion paths
around a real language-server comparison.

## Affected tests

`client.affected_tests(pin, change, test_host)` asks the compiler which
tests the change affects since `change.base`. It returns `tests` and
`complete` from the explanation. An incomplete list can omit tests.
A failed command returns an error. This query runs no test bodies, writes
no pass receipt and never runs on save.

```hirsel
let test_host = client.TestHost(
    scratch: dir, compiler: x, tasks, package_store: Some("packages"),
)
let answer = client.affected_tests(pin, change, test_host)?
```

Bind the `hirsel` Exec profile's `work` directory to the same writable
directory as `scratch`. Supply `CreateLink` or `CreateExecutable` rights
when the editions contain those kinds of entries. Use `None` for the
compiler's default package store. Dependencies must be available offline.

Hirsel's `--source-tree` transport rejects `--workspace` and `--affected`.
The digest accepted by `--since` identifies a compiler selection snapshot.
The client therefore stages both pinned editions in a fresh temporary
directory and runs `hirsel test --workspace HEAD --affected --since BASE
--explain --json --offline`. It removes the inputs on success and error.
Cancellation can leave a temporary directory in the host's scratch space.
