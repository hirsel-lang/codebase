# Codebase

Codebase is a standalone Hirsel library for editing, reviewing and building immutable source revisions. A local program can create a project, write a change, close Store, reopen it and use the exact saved revision without a checkout or network service.

## Boundaries

- The shared source tree library defines content identity, directory encoding, guarded edits, comparison and merge. Codebase stores its nodes and uses its operations directly.
- Store makes immutable content, editions, conflicts, proposals and guarded references durable. Codebase owns the transactions that relate them.
- The application decides who may act. No user interface, login system, transport or hosted service is required to use the library.
- A build consumer supplies the compiler with one pinned root and the content it requests. The compiler owns dependency tracking, proofs, test reuse, lowering and linking. Opening or editing a project never requires a compiler.

## Observable guarantees

1. A source root identifies content. A generation identifies a particular update to a reference. Reverting to earlier content cannot authorize an obsolete write or a stale proposal.
2. A successful durable edit survives reopening with the same root and complete content. Losing a reply and retrying an edit cannot apply it twice. Competing edits cannot silently replace each other.
3. Invalid source is a valid draft. Diagnostics belong to the revision that produced them. A successful result for a different revision cannot turn a failed build into a success.
4. A reader can finish against a pinned revision while another writer advances a change. The compiler and external work run outside Store transactions. Retain referenced content while readers and proposals depend on it.
5. Saving a leaf updates its containing directories and their ancestors. Unchanged subtrees are reused. Resource exhaustion is explicit and cannot expose a partial revision.
6. A build result identifies its source, resolved inputs, toolchain, target, configuration and output. Equal observations allow compiler reuse. The right to advance a change or target still depends on the exact proposal and expected generation.

## Two changes on one target

A change is a line of work. Each save produces an edition. A proposal names one edition and the exact target observed when proposing. A target records both the edition it points to and a generation. Replacing the target, then reverting its contents, still changes the generation.

A three-way merge compares the common base, the proposed edition and the current target. Equal subtrees require no traversal. Keep unresolved paths with the original entries from all three inputs, including absence. The resulting draft can be edited. A review of either parent alone cannot stand in for testing the combined edition.

An old compiler reply may be useful for the edition that requested it. It cannot replace the diagnostics of the current draft. Restoring a previous file can reuse its checked facts. If a function now reads a different dependency with the same value, the compiler must record the new dependency so its next edit reaches the function.

## Optional export

The export boundary takes a pinned target and reads accepted history. Preserve parent order, exact file bytes, executable bits and symbolic links. Exporting twice with the same inputs must give the same Git commit. A failed export leaves the native target untouched. An independently advanced Git reference requires an explicit decision before replacement.

A team can work with no Git object database, running Git process or external hosting service. The standalone library has no obligation to sync an exported repository back into its own history.
