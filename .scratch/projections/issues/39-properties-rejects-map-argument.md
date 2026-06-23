# properties() rejects a map argument

Status: deferred - not a standalone fix. This is one instance of a broader
Neo4j-signature alignment for the built-in functions (argument types accepted,
map handling, identity semantics), to be done as one coherent delivery rather
than piecemeal. Kept open as a captured symptom; do not fix in isolation.

## Parent

`.scratch/projections/function-audit.md` (surfaced by the issue-37 code review;
pre-existing, not introduced by 37)

## What to build

`properties()` type-checks `Or<Null, Vertex, Edge>` and has no map arm, so
`RETURN properties({name: 'x'})` raises a type-mismatch error. Its siblings
`keys()` and `values()` accept `Or<Null, Vertex, Edge, Map>` and short-circuit on
`IsMap()`. openCypher/Neo4j define `properties(map)` to return the map unchanged,
so this is a real compatibility gap and an inconsistency across the three
sibling functions.

This is **pre-existing** - issue 37 rewrote the bodies of all three but did not
touch `properties()`'s `FType`, which never listed `Map`. Filed separately rather
than folded into 37 to keep that refactor scoped.

Fix: add `Map` to `properties()`'s `FType` and a map arm that returns the map
unchanged (mirroring `keys()`/`values()`).

## Acceptance criteria

- [ ] `RETURN properties({a: 1, b: 2})` returns `{a: 1, b: 2}`
- [ ] `properties()` `FType` accepts `Map`, consistent with `keys`/`values`
- [ ] Unit coverage in `tests/unit/query_expression_evaluator.cpp` (the `Properties` test)

## Blocked by

- none
