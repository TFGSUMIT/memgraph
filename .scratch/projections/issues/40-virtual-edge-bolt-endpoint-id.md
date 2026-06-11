# virtualEdge Bolt endpoint ids don't match id() of the endpoint nodes

Status: ready-for-human (pre-existing; design needed) - surfaced by the e2e sweep, not the rebase.

## Parent

`.scratch/projections/PRD.md` (virtual entities / synthetic id mapping)

## Symptom

`tests/e2e/write_procedures/virtual_graph.py::TestVirtualEdgeConstructor`
`test_construct_between_virtual_nodes` and `test_mixed_node_and_handle_endpoints`
fail: a virtual edge's Bolt `start_id`/`end_id` do not equal `id()` of its
endpoint nodes.

```
WITH virtualNode(1,'A',{}) AS a, virtualNode(2,'B',{}) AS b
WITH a, b, virtualEdge('KNOWS', a, b) AS e
RETURN e, id(a) AS aid, id(b) AS bid;
-- e.start_id = -20  but  id(a) = -1   (mismatch)
```

## Root cause

`ToBoltEdge(const query::VirtualEdge &, ...)` in `src/glue/communication.cpp`
derives the Bolt endpoint ids from the raw synthetic gids
(`ve.FromGid()`/`ve.ToGid()` -> `Id::FromUint(gid.AsUint())`). It does not go
through the query-local `SyntheticIdMapper` that `id()`/`virtual_id()` use (see
the "give virtual entities query-local external ids" work). So the edge's
endpoint ids are on the raw-gid axis while `id(node)` is on the external-mapper
axis, and they disagree.

The same raw-vs-mapper split exists for **nodes**: `ToBoltVertex(VirtualNode)`
also serializes the raw gid, not the external id. So this is the general
"externalize synthetic ids at the Bolt boundary" gap, of which the edge
endpoints are one instance.

## Not a rebase regression

The base delta (`8dd42fc449..699123d7d5`) did not touch `synthetic_gid.hpp` or
`glue/communication.{cpp,hpp}`, and the test is unchanged vs the pre-rebase
backup `feat/projection-presquash`. This failed identically before the rebase;
the exhaustive e2e run merely surfaced it (e2e had not been run this session).

## Why human-in-the-loop

The `SyntheticIdMapper` is query-local (lives in the execution/eval context). It
is not obviously available at Bolt-serialization time in `glue/communication`,
which is why both node and edge Bolt ids currently use the raw gid. Making Bolt
ids match `id()` requires deciding how (and whether) to thread the query's
external-id mapping into result serialization - a design task, not a mechanical
fix. Resolve node and edge endpoint ids together.

## Acceptance criteria

- [ ] A virtual edge's Bolt `start_id`/`end_id` equal `id()` of its endpoint nodes
- [ ] A virtual node's Bolt id is consistent with `id()` (same axis)
- [ ] `TestVirtualEdgeConstructor` e2e tests pass
