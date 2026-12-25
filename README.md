# Codebase

Codebase is a standalone Hirsel library for teams to work on a shared project. The project keeps its own history in Store. Git is optional.

## How a team works

Suppose Ada and Ben both start changes from the same edition of `main`.

1. Ada saves an unfinished function. Ben can keep building the earlier edition. Ada can close her editor and recover her draft later, including its errors.
2. Ada fixes the function and proposes the exact edition she tested. Reviewers see that edition even if she keeps editing.
3. Ben lands a change first. Ada's proposal still describes the old target. She merges the two changes and tests the combined result. Conflicts preserve the base and both sides.
4. An accepted proposal advances `main` once. If a reply is lost, the caller can recover the outcome without creating a second landing.
5. A team that needs Git can export the accepted history to a local repository. Drafts and review evidence stay in Codebase.

This is the design for the workflow under development. The [architecture](docs/architecture.md) defines the guarantees for each operation.

## Where the work happens

The [source tree library](https://github.com/hirsel-lang/git/tree/main/source_tree) gives files and directories stable identities. An edit replaces the affected directories up to the root. Unchanged subtrees keep their identities.

Store persists the content, editions and decisions. Codebase guards updates to shared references. A compiler can ask for the files it needs from an immutable root while other users continue saving changes. Only the compiler decides which previous checks, tests and native code are still valid.
