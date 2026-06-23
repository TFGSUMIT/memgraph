# valueType over virtual elements: keep explicit (by design)

Status: closed - by design. `valueType` deliberately reports `"VIRTUAL_NODE"` /
`"VIRTUAL_RELATIONSHIP"` / `"VIRTUAL_GRAPH"` and stays that way.

## Parent

`.scratch/projections/function-audit.md` (issue 15)

## Decision

The function audit flagged `valueType` as a transparency violation under the
transparency-by-default oracle. On review, **keep it explicit** - this is not a
defect.

Rationale:

- `valueType` is an **introspection** function: its contract is to report what a
  value *is*. The transparency oracle targets the **data surface**
  (`properties`, `id`, `labels`, `element_id`) - the things a client consumes
  structurally and that must match what rides over Bolt. `valueType` is meta, not
  data.
- **Nobody receives `"VIRTUAL_NODE"` unexpectedly.** The string only ever appears
  because a query author explicitly wrote `valueType(x)`; it never lands in a
  structural slot a driver decodes (unlike `id`, which sits in the node's
  identity). So there is no Bolt contradiction in practice.
- The reveal is **redundant with a better-designed channel** - `virtual_id` and
  the projection-schema table (issue 33) are the sanctioned way to detect
  virtualness - which is exactly why we can afford to keep `valueType` honest
  rather than make it the detection mechanism.
- The one genuine wart is that `"VIRTUAL_NODE"` is a non-standard openCypher type
  name; accepted as the cost of truthful introspection. Renaming buys nothing.

When a query legitimately needs real-vs-virtual (e.g. partitioning a mixed
`MATCH` + `virtualNode()` result set), `valueType(x) = 'VIRTUAL_NODE'` is a fine,
discoverable predicate. Writes do not need it - a `SET` on a synthetic node
writes its overlay and never errors.

## No action

Code unchanged (`src/query/interpret/awesome_memgraph_functions.cpp`,
`ValueType`). Recorded so the deliberate choice is not re-flagged by a future
audit pass.
