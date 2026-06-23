# propertySize over virtual elements returns 0

Status: done - `VirtualPropertySize` helper + virtual-node/edge arms in `src/query/interpret/awesome_memgraph_functions.cpp` (`PropertySize`); reads the value binding-aware via `GetProperty(view, key)`, re-encodes in a `storage::PropertyStore` to match the real accessor's metric. Live-confirmed: `propertySize(virtualNode(1,["L"],{name:"hello"}),"name")` now returns 8, equal to the real node; absent key returns 0.

Tests:
- Unit: `FunctionTest.PropertySizeOverVirtualElements` in `tests/unit/query_expression_evaluator.cpp` - asserts synthetic == real, overlay read-through == origin, hidden key == 0, absent key == 0, and virtual edge == real edge. The edge arm is exercised here via `VirtualEdge::SetProperty` (the `virtualEdge()` constructor takes only 3 args, no props map, so a synthetic edge otherwise carries properties only when produced by `derive()`).
- e2e: `test_property_size_matches_real_node` in `tests/e2e/write_procedures/virtual_graph.py` - synthetic node == real node over the wire.

## Parent

`.scratch/projections/function-audit.md` (issue 15)

## What to build

`propertySize(element, key)` handles only real accessors:

```cpp
// src/query/interpret/awesome_memgraph_functions.cpp:540
if (graph_entity.IsVertex()) {
  property_size = graph_entity.ValueVertex().GetPropertySize(*maybe_property_id, ctx.view).value();
} else if (graph_entity.IsEdge()) {
  property_size = graph_entity.ValueEdge().GetPropertySize(*maybe_property_id, ctx.view).value();
}
```

A `VirtualNode`/`VirtualEdge` matches neither branch, so `property_size` stays
its `0` initial value and the function silently returns `0` - a wrong answer, not
an error. Confirmed live: `propertySize(virtualNode(1,["L"],{name:"hello"}),
"name")` returns `0`, where the same property on a real node returns `8`.

Add a virtual arm honouring the binding:

- **Synthetic node / overlay-bound key / virtual edge**: the value lives in the
  overlay store. Compute the encoded size of that `PropertyValue` (the same
  metric `storage::*::GetPropertySize` reports), not a copy cost.
- **Origin-bound key on an overlay node**: read through to the origin -
  `origin->GetPropertySize(key, ctx.view)` - so it matches `propertySize` on the
  real node.
- **Hidden key**: invisible; return `0` (consistent with `properties`/`keys`
  omitting it).

Decide where the overlay-value size helper lives (likely next to `VirtualNode`'s
property accessors, mirroring `GetProperty`), so both the node and edge paths
share it.

## Acceptance criteria

- [x] `propertySize` over a synthetic node returns the overlay value's size, not 0
- [x] `propertySize` over an overlay node's origin-bound key equals the real node's `propertySize` (read-through via `VirtualNode::GetProperty`)
- [x] `propertySize` over a hidden key returns 0 (`GetProperty` returns null for a hidden key)
- [x] e2e assertion in `tests/e2e/write_procedures/virtual_graph.py`

## Blocked by

- none (model in place: `VirtualNode::GetProperty`, `IsHidden`, `IsOverlayBound`)
