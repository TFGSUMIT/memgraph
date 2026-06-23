# values() reports itself as 'keys' in errors

Status: done - `Values()` now passes `"values"` to `FType` and its four error strings say "values". Covered by `FunctionTest.Values` in `tests/unit/query_expression_evaluator.cpp` (asserts a 0-arg `values()` error names `values`, not `keys`; also the previously-absent happy-path coverage for `values()`).

## Parent

`.scratch/projections/function-audit.md` (found while auditing issue 15)

## What to build

`Values()` in `src/query/interpret/awesome_memgraph_functions.cpp` was copy-pasted
from `Keys()` and never re-labelled:

```cpp
TypedValue Values(const TypedValue *args, int64_t nargs, const FunctionContext &ctx) {
  FType<Or<Null, Vertex, Edge, Map>>("keys", args, nargs);   // <- names itself "keys"
  auto get_values = [&](const auto &record_accessor) {
    ...
        case storage::Error::DELETED_OBJECT:
          throw QueryRuntimeException("Trying to get keys from a deleted object.");        // <- "keys"
        case storage::Error::NONEXISTENT_OBJECT:
          throw query::QueryRuntimeException("Trying to get keys from an object that doesn't exist.");  // <- "keys"
        ...
          throw QueryRuntimeException("Unexpected error when getting keys.");              // <- "keys"
```

Consequences:

- An arg-count / type error on `values(...)` reports the function as `'keys'`
  (the `FType` name argument is used in those messages), misleading the user.
- Runtime errors reading a deleted/nonexistent element say "keys" instead of
  "values".

Fix: pass `"values"` to `FType` and correct the four error strings to say
"values". Pure wording/label fix; no behavioural change to the happy path.

## Acceptance criteria

- [ ] `FType` for `Values` names the function `"values"`
- [ ] The four error strings in `get_values` say "values", not "keys"
- [ ] A unit assertion that a `values()` arg/type error message names `values`

## Blocked by

- none
