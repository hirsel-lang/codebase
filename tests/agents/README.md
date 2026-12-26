# Two agents editing hjq

Run from the Codebase repository on Linux with Hirsel installed, the
workspace dependencies available, and an hjq Git repository at `$HJQ`.
Set `KIT` to a directory containing a Hirsel executable with the
`hirsel/merge` snapshots request and source-tree compilation. The fixture
reads one commit with `git archive`. The current hjq checkout is unused.

```sh
work=$(mktemp -d)
git -C "$HJQ" archive 9f868d58ae8a7a72d2745658082ca6ae6e5f2342 > "$work/hjq.tar"
hirsel build cli --release --frozen --grant Exec=host -o "$work/codebase"
hirsel build tests/agents --release --frozen --grant Exec=host -o "$work/agents"
(cd "$work" && ./agents "$KIT")
```

The driver checks the archive digest and imported root, removes the import,
then drives ordinary Codebase processes against one isolated disk Store.
Agent B's exact test must still be running when A's guarded landing returns.
This tests overlapping client lifetimes and a stale proposal. It makes no
claim about simultaneous writer transactions.

The HTML and URI edits touch distinct definitions of the same file.
Competing HTML edits must report line sites. An added assertion in another
file passes on its own and fails with the HTML change. A changed URI
signature conflicts with a new call. The test checks the actual compiler
report, executed test outcomes, retained receipts, old editions, draft tips
and guarded target. Reviewers in this isolated fixture are scripted.

See the printed run directory. `commands.tsv` records process times, exit
codes and arguments. `elapsed.tsv` measures integration through checked
draft and through native build return, then direct edit through build return.
`summary.tsv` compares reuse counters and executable digests after warming
each history on edition 3. Both executables must print the same HTML and
URI output. These are individual observations on a shared host. The test
removes the Store after success and keeps the receipts in the run directory.
Remove the temporary directory when you no longer need them.
