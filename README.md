# Codebase

Codebase keeps a team's source, drafts, reviews and compiler results in Hirsel Store. A target such as `main` points to an immutable edition. Each contributor can branch from that edition and save work, including a draft that fails to compile. A proposal freezes the edition for review. Later edits leave that proposal intact.

| Workspace member | Package | Purpose |
| --- | --- | --- |
| [core](core/) | `hirsel.ai/codebase` | Store schema, content, guarded updates, history, receipts and the compiler protocol |
| [definitions](definitions/README.md) | `hirsel.ai/codebase_definitions` | Read, search and edit definitions, gaps and entries by name |
| [client](client/README.md) | `hirsel.ai/codebase_client` | Optional compiler client and semantic integration for hosts with their own Store |
| [cli](cli/) | `hirsel.ai/codebase_cli` | Local team workflow and checkout-free `integrate`, `check`, `build` and `test` |
| [export](export/README.md) | `hirsel.ai/codebase_export` | Optional one-way export of accepted history to a local Git repository |

The native workflow needs no Git repository. Files and directories use the shared `hirsel.ai/source_tree` format. See the [API](docs/api.md) and [architecture](docs/architecture.md) for the library contracts.

Hosts can keep a writer `Schema` and pass `codebase.reads(schema)` to a
consumer that updates its own tables in the same transaction. This gives
the consumer [read access to every project in the Store](docs/api.md#sharing-read-access-in-a-write-transaction),
including drafts and receipts. The host keeps this access. The compiler
protocol serves only directories and files reachable from the selected
edition, even when the compiler has cached their parents.

## Build

Use an installed Hirsel with `--source-tree-stdio` support. From the workspace root, run

```sh
hirsel lock
hirsel check cli
hirsel build cli --grant Exec=host -o codebase
```

The executable can launch a compiler with the permissions of the user running it. Use a trusted `hirsel` on your `PATH` or pass `--hirsel-bin PATH`. The Store, import directory and local edit files are relative to the working directory. Keep the Store and build outputs outside the source directory.

## Save, review and land a change

Start with a Hirsel package in `app/` that includes a current `hirsel.lock`. These numbers assume a new Store and no other writers. On a shared Store, use the edition and generation returned by each command. Get the current pair with `log --limit 1` on the relevant target or change.

```sh
./codebase init data demo --author Ada
./codebase import data demo app --author Ada --key initial
./codebase ls data demo --limit 20
./codebase cat data demo hirsel.hdata
./codebase branch data demo docs --author Ada
printf 'Run hirsel test . --all\n' > instructions.txt
./codebase edit data demo docs --expected-edition 2 --expected-gen 1 \
  --put NOTES.md instructions.txt --author Ada --message 'Add test instructions' --key edit-1
./codebase diff data demo 2 3
./codebase check data demo --change docs --json
./codebase receipts data demo --edition 3
./codebase propose data demo docs --expected-edition 3 --expected-gen 2 --summary 'Document tests'
./codebase review data demo 1 --reviewer Ben --approve --note 'Checked the command'
./codebase land data demo 1 --expected-edition 2 --expected-gen 2 --author Ben --key land-1
./codebase log data demo
```

- `import` replaces the target tree. It skips `.git`, preserves executable bits and empty files, and stores link target bytes without following links. Empty directories have no entries in the tree.
- `ls`, `cat`, `log` and compiler commands select one of `--target NAME` (default `main`), `--change NAME` or `--edition N`. Page through `ls` with `--after PATH --limit N` using the last path printed. Pin the edition to keep pages consistent.
- `branch` starts at the target or `--base-edition N`. Its optional `--description` labels the command output. Use an edit message or proposal summary for durable text.
- Combine `--put PATH FILE`, `--put-exec PATH FILE`, `--link PATH TARGET`, `--rm PATH` and `--mv FROM TO` in one atomic edit. A retry key identifies one request in the project. Reuse it only with the same inputs.
- `edit`, `propose` and `rebase` guard the change tip. `land` and `revert` guard the **target**. The proposal output includes the observed target pair. `review` records either `--approve` or `--reject`. Review policy belongs to the team.
- A saved conflict prints its ID, change tip and affected paths and exits with status 3. Use `resolve` with that change tip and a decision for each clash, then propose the resolved edition. A revert creates a new edition with the earlier tree and keeps the intervening history.

```sh
./codebase rebase data demo docs --expected-edition "$tip" --expected-gen "$gen"
./codebase resolve data demo "$conflict" --expected-edition "$tip" --expected-gen "$gen" \
  --put NOTES.md resolved.txt
./codebase revert data demo --target main --expected-edition "$head" --expected-gen "$generation" \
  --to-edition 2 --message 'Restore imported sources'
```

## Integrate a change after another agent lands

Give each agent its own named change from the same `--base-edition`. Each
can read with `cat --change` and submit just its changed files with `edit`.
Keep the edition and generation returned by each write. If a guarded land
returns `stale`, keep the draft and integrate it with the current target.
These example numbers follow a draft at 4/2 and a target at 3/3.

```sh
./codebase integrate data demo uri --expected-edition 4 --expected-gen 2 --target main
# Use the returned tip and target pairs. Here the new tip is 5/3.
./codebase test data demo --edition 5 --base-edition 3 --exact "$selector" --json
./codebase receipts data demo --edition 5
./codebase propose data demo uri --expected-edition 5 --expected-gen 3 --summary 'Combine URI and HTML changes'
./codebase review data demo "$proposal" --reviewer Ben --approve
./codebase land data demo "$proposal" --expected-edition 3 --expected-gen 3 --json
```

`integrate` prints JSON. It stages the structural merge, tries a three-way
line merge on same-mode regular Hirsel sources, then sends the base, target
(`left`), change (`right`) and candidate to Hirsel's `hirsel/merge` snapshot
request. Use a compiler supporting that request or set `--hirsel-bin PATH`.
Sources, manifests and locks must be UTF-8 files. Linked sources and embedded
binary package archives are unsupported. The complete request must fit in
64 MiB. No project checkout is written. Both refs are checked again in the
transaction saving the combined draft.

- Exit 0 and `status: clean` return the change's `tip` and the observed `target`.
  The target stays put. Inspect `analysis.result.report` for `changes`,
  `impact`, `interactions`, `tests` and `checker_reuse`. Run the affected
  tests against that exact tip. A changed callee can break a newly added
  assertion even when the combination type checks.
- Exit 3 leaves both refs alone. Inspect `clashes[].kind` and `sites` for
  path and line clashes, or `analysis.result.report.conflicts` for semantic
  reasons and sites. An unchecked result includes the compiler's reason
  or RPC error. Edit the change and integrate again, or use `resolve` with
  a returned conflict ID and explicit choices for every clashing path.
- Exit 1 reports a refusal or a stale ref. Read the current refs before retrying.
  `land --json` also reports stale refs and structural conflicts. The CLI
  lands only the proposed edition. A divergent target requires integrating
  and proposing the combined edition. Reviews stay with their original proposal.

The [two-agent hjq consumer](tests/agents/README.md) runs this workflow
against a pinned archive and compares the result with a direct edit.

## Compile a stored edition

```sh
./codebase build data demo --edition 3 --base-edition 2 -o demo-app --json
./codebase test data demo --edition 3 --all --json
./codebase test data demo --change docs --exact local/tool@1/main/example --report-phases
```

The CLI pins a read-only snapshot, starts Hirsel and serves requested directories and blobs over pipes. The CLI inherits compiler stderr and sets no time limit. Hosts using the [compiler client](client/README.md) can set an absolute deadline and capture piped stderr. A writer can advance the target during compilation. After the child exits, the CLI opens a writer to append a receipt to the selected edition. Failed drafts retain their own diagnostics and leave earlier passing receipts intact.

`receipts --edition N` returns the newest 16 receipts by default. Choose a
positive `--limit` and, if the last line says `next=ID`, pass `--after ID`
for the next page. A new receipt cannot displace an older entry on later pages.

Use `--member PATH` for a workspace member. For package builds the compiler reads the stored lock and needs dependencies already in the package store. Pass `--package-store DIR` or `--frozen` as needed. The default compiler cache is `.codebase-cache`. `--code-store DIR` selects another directory under the working directory or user cache. `--base-edition N` is a reuse hint. The compiler decides which cached work remains valid.

For programs that take grants at build time, pass repeated `--grant KIND` to `codebase build`, for example `--grant Stdin --grant Stdout --grant Stderr --grant Dir=.`. Use `--grant Dir=PATH` for a directory because the compiler rejects `--dir` with `--source-tree`. These flags apply to the program being built. Codebase forwards them in order and includes them in the stored build job. The compiler still reads the source from the pinned edition.

Replace the example test selector with the full definition path from your package. Native builds accept `-o FILE` or `--emit recipe`. Native builds and tests accept `--target-triple TRIPLE`. With `--json`, the CLI checks the reported root, demand counts and exit status, and records the compiler identity and available lock and output digests. `--toolchain ID` requires JSON and checks that identity. Plain output records the compiler command name or path instead. The CLI forwards compiler stdout and exit status. Store retains up to 4 MiB of diagnostics per receipt and a digest for longer output.

`check`, `build` and `test` accept `--report-phases` and `--self-profile`.
Use `--metrics FILE` for JSON measurements and `--generate-trace FILE` for
a Trace Event report. Give each report its own path separate from the
build output. Pass `--no-cache-write` to reuse cached results without
saving new ones. Codebase still records the receipt.

### Check or build a shader from a stored edition

Use a Hirsel compiler with `check --gpu` and `build --gpu` support. A shader directory needs
only the plan and the sources it names. For example, store this plan in
`shaders/plan.json` and the function below in `shaders/triple.hirsel`.

```json
{"product":"spirv","stage":"map","entry":"triple","workgroup":[8,1,1],"sources":["triple.hirsel",["sub/helper.hirsel","factor"]]}
```

```hirsel
pub fn triple(i: u32) -> u32 { factor.scale(i) }
```

In `shaders/sub/helper.hirsel`, define the helper.

```hirsel
pub fn scale(i: u32) -> u32 { int.wrapping_mul(i, 3u32) }
```

```sh
./codebase check data demo --edition 3 --member shaders --gpu plan.json --json
./codebase check data demo --edition 3 --member shaders --gpu plan.json --emit wgsl \
  --store shader-cache --remote --no-cache-write --metrics check.metrics.json --json
./codebase build data demo --edition 3 --member shaders --gpu plan.json -o triple.spv \
  --store shader-cache --remote --report-phases --metrics triple.metrics.json --json
./codebase build data demo --edition 3 --member shaders --gpu plan.json --emit wgsl -o triple.wgsl --json
./codebase build data demo --edition 3 --member shaders --gpu plan.json --emit job -o triple.job --json
```

Hirsel reads the plan relative to the selected member and requests all
its sources from that same pinned tree. The shader needs no `hirsel.hdata`
or `hirsel.lock`. Use the edition number returned by `import`. To select
a ref instead, replace `--edition 3` with `--target NAME`.

A GPU check compiles the selected product without writing an artifact.
Omit `-o` and `--emit job`. In JSON, `result.accepted` is true on success,
`result.sha256` and `result.bytes` describe the product, and
`result.artifact` and `source_tree.output_sha256` are null. The check
records a receipt with no output digest, even on a cache hit.

To check a draft with a missing helper, branch from the complete edition
and remove the helper in the draft. Use the edition and generation from
`branch` as the edit guards.

```sh
./codebase branch data demo omit-helper --base-edition 3
./codebase edit data demo omit-helper --expected-edition 3 --expected-gen 1 \
  --rm shaders/sub/helper.hirsel
./codebase check data demo --change omit-helper --member shaders --gpu plan.json --json
```

The last command reports `missing GPU input: shaders/sub/helper.hirsel`.
The receipt belongs to the failed draft. A local copy of the helper cannot
supply the missing file. Checking `--edition 3` still uses the stored helper.

Use `--emit PRODUCT` to compile another target from the same plan. A
graphics pair with `"product":"web"` also builds a Hirsel host module with
`--emit native`. The pinned compiler checks stage compatibility. Codebase
records the selected product in the job flags and verifies it against
the compiler result, including on disk and remote hits.

A GPU build requires an output path. Checks and builds use `--store DIR` to choose a product
cache. On a miss, `--remote` runs the compiler on the configured pool.
Without it Hirsel compiles locally. Leave `--package-store`, `--target-triple`
and `--grant` off shader commands.

Use `--emit job` to save the exact captured input for replay. Capture
only reads the selected edition and writes the job. Omit compilation,
cache and profiling flags. In JSON mode, the job's SHA-256 must equal the
reported GPU edition.

Each receipt identifies the project edition, member and command flags.
With `--json`, Codebase checks the plan, requires a null lock digest and
verifies the product digest, shader compiler pin, source edition and execution
origin. For builds it also compares the artifact path and digest with the
requested output and reported output digest. The GPU edition identifies the captured job.
It is independent of the Codebase project edition. A remote result includes
`result.gpu.remote_cache` with `hit` or `miss` for the first signed lookup.
A local or disk result omits that field. Use `hirsel prof builds` on the
metrics file to inspect where time went. A failed GPU build must report a
null output digest.

## Run the laws

```sh
hirsel test core --all --local --grant Clock --grant Random --grant Tasks --grant Fs
hirsel fmt --check cli
```

The client laws run a real child that can flood stderr, stall or send a bad frame. From the workspace root, run

```sh
(
  set -eu
  root=$PWD
  h=$(realpath "$(command -v hirsel)")
  work=$(mktemp -d)
  trap 'rm -rf "$work"' EXIT
  "$h" build tests/compiler -o "$work/compiler"
  cd "$work"
  chmod a-w compiler
  cat > compiler.hdata <<EOF
exec_v1.Policy(profiles: [
  ("fixture", Profile(image: "$work/compiler", argv0: "compiler", args: [[Rest]],
    env: [], dirs: [("work", "$work")])),
])
EOF
  "$h" test "$root/client" --all --local --grant 'Exec=compiler.hdata fixture' \
    --grant Clock --grant Random --grant Tasks
)
```

The CLI laws launch Codebase, Hirsel and its language server through named test profiles. Run this from the workspace root after building `codebase`. Use a read-only installed compiler with snapshot merge support. The temporary directory holds the execution policy, import fixture and test outputs.

```sh
(
  set -eu
  root=$PWD
  h=$(realpath "$(command -v hirsel)")
  lsp=$(dirname "$h")/toolchain/lsp/hirsel-lsp
  cache=${HIRSEL_CACHE_DIR:-$HOME/.cache/hirsel}
  work=$(mktemp -d)
  trap 'rm -rf "$work"' EXIT
  cd "$work"
  cp "$root/codebase" codebase
  chmod a-w codebase
  mkdir -p fixture/sub fixture/.git
  printf same > fixture/normal
  cp fixture/normal fixture/sub/run
  chmod +x fixture/sub/run
  touch fixture/empty fixture/.git/hidden
  ln -s ../normal fixture/sub/link
  cat > compiler.hdata <<EOF
exec_v1.Policy(profiles: [
  ("hirsel", Profile(image: "$h", argv0: "hirsel", args: [[Rest]],
    env: [("PATH", Fixed("/usr/bin:/bin")), ("HOME", Fixed("$HOME")),
          ("HIRSEL_CACHE_DIR", Fixed("$cache")), ("HIRSEL_MAX_JOBS", Fixed("4"))],
    dirs: [("work", "$work")])),
  ("codebase", Profile(image: "$work/codebase", argv0: "codebase", args: [[Rest]],
    env: [], dirs: [("work", "$work")])),
  ("lsp", Profile(image: "$lsp", argv0: "hirsel-lsp", args: [[Rest]],
    env: [], dirs: [("work", "$work")])),
])
EOF
  "$h" test "$root/cli" --all --local --grant 'Exec=compiler.hdata hirsel,codebase,lsp' \
    --grant Clock --grant Random --grant Tasks --grant Fs
)
```

The scale law generates a 10,690-leaf tree with 904 directories, 168 executables, six links and a tree charge of 1,152,103 bytes. It checks the three new directory records after a one-byte edit, reopens Store, walks both trees and verifies the single-path diff. The fixture models tree shape and uses small shared payloads.
