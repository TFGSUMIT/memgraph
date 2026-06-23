# Repo housekeeping after the function audit

Status: done

## Parent

`.scratch/projections/function-audit.md`

## What this covers

Trivial hygiene surfaced while auditing issue 15. Bundled into one record rather
than a ticket each.

- [x] **Stale comment removed.** `// TODO: How is Keys different from Properties
      function?` above `Keys()` in
      `src/query/interpret/awesome_memgraph_functions.cpp` - a dangling,
      answered question (keys returns the names, properties returns the map).
      Deleted. The broader keys/values overlap it hinted at is tracked properly
      in issue 37.
- [x] **Transient test artifacts removed.** `.scratch/mg_run.log`,
      `.scratch/mg_run2.log`, `.scratch/build_memgraph.log`, and the scratchpad
      `mgdata*` data dirs from the audit's live-testing.
- [x] **Untracked repo-root files ignored locally.** The Notion export
      `f6b5be5c-...-ExportBlock-.../` (the source spec) and
      `pokec_medium_import.cypher` were cluttering every `git status`. Added to
      the git common-dir `info/exclude` (local, uncommitted - not a tracked
      `.gitignore`, so no rule is imposed on teammates). Files kept, not deleted:
      the ExportBlock is the source spec and deleting user files is
      irreversible. Note: this repo is a worktree, and git consults the
      common-dir `info/exclude`, not the per-worktree one.

## Not done here

Deliberately excluded from housekeeping and tracked separately:

- `values()` mislabelled as `keys` in errors -> issue 36.
- keys/values/propertySize dedup + read-view consistency -> issue 37.
