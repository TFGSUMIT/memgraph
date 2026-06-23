# Function audit: built-ins over non-native elements

Status: done - table below; follow-on issues 34 (`propertySize`), 35 (`valueType`) filed.

Source: issue 15 (`ready-for-human`). Closes its acceptance criteria: the
behaviour table, the hidden-key/read-through check, and the drafted follow-on
issues.

## Oracle

**Transparency-by-default.** A non-native element (overlay node, synthetic node,
virtual edge) must be observationally indistinguishable from a real one to every
built-in, honouring the binding: reads are lazy read-through to origin, an
overlay key shadows the origin, hidden keys are invisible. This matches the Bolt
contract (an overlay node serialises at its origin's `element_id`, values are
never wrapped) - a function that reveals virtualness contradicts the wire.

Closed exception list (transparency is impossible or the function exists to
reveal virtualness):

- `roles` - not an element function (takes an optional db-name string; reports
  the current user's roles). Out of scope.
- `virtual_id` / projection-schema channel - deliberately reveal the overlay
  identity. Out of scope.
- A **standalone** `virtualEdge(type, gid, gid)` with unresolved import-handle
  endpoints - its endpoints genuinely do not exist until the edge is assembled
  into a projection from node+edge lists; `startNode`/`endNode` throw a clear,
  actionable error. By design (issues 04/05), not a transparency defect.

Method: code-read every arm to build the table; live-confirmed the flagged
candidates against a `feat/projection` binary (`build/memgraph`, v3.11.0+86) via
`mgconsole`.

## Table

Columns: behaviour over an **overlay** node (derive, has origin), a **synthetic**
node (`virtualNode`, no origin), and a **virtual edge**. "real" = observationally
identical to the real-accessor path.

| Function | Overlay node | Synthetic node | Virtual edge | Verdict |
|---|---|---|---|---|
| `properties` | merged, hidden omitted, read-through | overlay store | overlay store | ok (`VirtualProperties` -> `Properties()` is hidden-aware) |
| `keys` | keys of merged/filtered map | overlay keys | overlay keys | ok (routes through `VirtualProperties`) |
| `values` | values of merged/filtered map | overlay values | overlay values | ok (routes through `VirtualProperties`) |
| `labels` | materialised label list | materialised label list | n/a | ok - labels are fixed at construction (`sourceNodeLabels`/`targetNodeLabels`), not read-through by design |
| `id` | origin's real id | external synthetic id | external synthetic id | ok (issue: split `id()`/`virtual_id()`) |
| `virtual_id` | external synthetic id | external synthetic id | external synthetic id | ok - deliberately reveals overlay identity (exception) |
| `type` | n/a | n/a | edge type name | ok (line 781) |
| `startNode`/`endNode` | n/a | n/a | returns the endpoint `VirtualNode`; standalone import-handle endpoint throws a clear error | ok (exception for unresolved handles) |
| `degree`/`inDegree`/`outDegree` | projection edge count inside `USE`; `{0}` for a standalone node with no bound view | same | n/a | ok (issue 27); `{0}` outside a scope is the "no ambient topology" ruling |
| `propertySize` | read-through, encoded size | overlay value's encoded size | overlay value's encoded size (derive-only; ctor takes no props) | fixed, issue 34 done (`VirtualPropertySize`) |
| `valueType` | `"VIRTUAL_NODE"` | `"VIRTUAL_NODE"` | `"VIRTUAL_RELATIONSHIP"` | by design (issue 35 closed) - introspection, not the data surface; `virtual_id` is the sanctioned reveal |
| `nodes`/`relationships` | passthrough of the path's stored elements | - | - | ok - path functions return whatever the path holds; transparent passthrough. Forward-looking: revisit if a path is ever built to carry virtual elements. |
| `size` | rejects a node arg (List/String/Map/Path only) | same | same | ok - same type error as for a real node |

## Live confirmation (mgconsole, port 7699)

```
propertySize(real :L {name:"hello"}, "name")            -> 8
propertySize(virtualNode(1,["L"],{name:"hello"}),"name")-> 0     # defect
valueType(real :L node)                                 -> "NODE"
valueType(virtualNode(1,["L"],{name:"hello"}))          -> "VIRTUAL_NODE"          # defect
valueType(virtualEdge("REL",1,2))                       -> "VIRTUAL_RELATIONSHIP"  # defect
keys(virtualNode(1,["L"],{name:"hello",age:42}))        -> ["age","name"]          # ok
values(virtualNode(1,["L"],{name:"hello",age:42}))      -> [42,"hello"]            # ok
properties(virtualNode(1,["L"],{name:"hello",age:42}))  -> {age:42,name:"hello"}   # ok
labels(virtualNode(1,["A","B"],{}))                     -> ["A","B"]               # ok
startNode(virtualEdge("REL",1,2))  -> error: unresolved import-handle endpoint     # by design
```

## Minor note (not filed)

`keys`/`values`/`properties` read a virtual node at `View::NEW` (the bare
`Properties()` overload) while the real-accessor arm reads at `ctx.view`. Within
a transaction with uncommitted changes on the origin this could differ from the
real-node path. Low impact (overlay reads are the common case); recorded here,
not filed.
