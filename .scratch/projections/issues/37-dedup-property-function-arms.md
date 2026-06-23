# Share one binding-aware read across keys/values/propertySize

Status: done - `properties`/`keys`/`values` now read through one binding-aware,
view-honoring helper `ForEachElementProperty(value, view, fn, count_hint, f)` in
`src/query/interpret/awesome_memgraph_functions.cpp` (replaces the removed
`VirtualProperties` and the three duplicated real-accessor error-switch lambdas).
Overlay read-through now uses `ctx.view` instead of the pinned `View::NEW`.
Covered by `FunctionTest.OverlayPropertyReadHonoursCallerView` (an uncommitted
NEW-only origin change no longer leaks through an overlay read under OLD); the
existing `Properties`/`Keys`/`Values`/`PropertySizeOverVirtualElements` tests are
the regression net (all green).

The helper is a **callback** iterating each source directly, not an intermediate
map. Two rounds of high-effort review shaped it.

Round 1 caught three regressions from a first cut that used a `pmr::unordered_map`:
(1) real-element `keys()`/`values()` shifted from stored PropertyId order to hash
order; (2) an extra deep-copy of every value on the hot read path (worst for
`keys()`, which copied values it discards - against the PRD's don't-materialize-
embeddings goal); (3) the projection-specific origin-failure diagnostic was lost.
The callback form fixed all three: real sources iterate in stored order, no extra
copy is made, and the virtual-node branch restores the projected-origin message.
Order is guarded by `FunctionTest.KeysValuesPreserveStoredOrderOnRealElements`.

Round 2 (confirming round 1 held) caught three more: (a) the restored origin-
failure message hardcoded "properties" instead of naming the caller - now
`"Reading {} of a projected node's origin failed."`, guarded by
`FunctionTest.VirtualOriginReadFailureNamesCallingFunction`; (b) the per-property
loop was triplicated across the real/virtual-node/virtual-edge branches - now a
single `run` lambda; (c) the virtual path's `reserve()` was dropped - restored via
a `count_hint` callback the helper invokes once with the property count. (A
fourth was pre-existing: `properties()` rejects a map argument - filed as issue
39, not in scope here.)

Deviation from the literal AC: `propertySize` does **not** join the shared
all-properties helper. It reads a single key lazily via `GetProperty(view, key)`
(already view-correct, issue 34); routing it through an all-properties read would
materialize every property - including unread embeddings - which is exactly the
memory behaviour the PRD's lazy read-through exists to avoid. It shares the
binding-aware, view-honoring *philosophy*, not the literal function.

## Parent

`.scratch/projections/issues/16-unify-node-kinds-reduce-special-cases.md`
(concrete slice; found while auditing issue 15)

## What to build

`Keys`, `Values`, and `PropertySize` in
`src/query/interpret/awesome_memgraph_functions.cpp` each re-implement the same
three-way fork - real accessor vs virtual node/edge vs map - to reach a property
set. The virtual arm is already unified through the `VirtualProperties` helper,
but the real-accessor arms are duplicated across the three, and the map arm
across two.

Collapse them onto one helper that yields a property view as `(PropertyId,
PropertyValue)` pairs honouring the binding (real accessor, overlay read-through
with overlay shadow, hidden omitted, synthetic overlay store), so each function
becomes "get the pairs, then project to names / values / size".

### Fold in the view-consistency fix

While introducing the shared helper, fix the read-view inconsistency the audit
flagged: `VirtualProperties` reads virtual nodes through the **bare**
`Properties()` / `GetProperty()` overloads, which pin `storage::View::NEW`, while
the real-accessor arm reads at `ctx.view`. Inside a transaction with uncommitted
changes on an origin, `properties(overlay_node)` can therefore disagree with
`properties(real_node)`. Thread `ctx.view` through the shared helper so overlay
read-through honours the caller's view - a single fix site once the arms are
unified, which is why it rides here rather than as its own issue.

## Acceptance criteria

- [x] `keys`/`values`/`properties` share one binding-aware `(id, value)` read helper (`propertySize` stays single-key lazy - see deviation above)
- [x] Overlay read-through uses `ctx.view`, not a pinned `View::NEW`
- [x] Behaviour unchanged for real, synthetic, overlay (incl. hidden), and map inputs (existing tests stay green)
- [x] A test asserting an overlay read-through reflects an uncommitted origin change under the caller's view

## Blocked by

- none (helpers `VirtualNode::GetProperty(view, key)`, `VirtualProperties` exist)

## Note

Depends in spirit on issue 36 (the `Values` label fix) touching the same
function - land 36 first or fold its wording fix in here to avoid a conflict.
