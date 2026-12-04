# Type Alias: Columns\<S\>

```ts
type Columns<S> = (string extends keyof S ? object : ColumnsOfSchema<S, "">) & ColumnChanges;
```

Defined in: [src/engine/core/layout/types.ts:257](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/layout/types.ts#L257)

A data component's leaves as their typed arrays, indexed by node slot (`query.column`, ADR 0064, 0680): numbers
and booleans by path (`"hull.hp"`), list lengths at `"<list>.$length"` and list elements `capacity` per row,
strings as `{ bytes, stride }`.

## Type Parameters

### S

`S` *extends* [`Schema`](API-Type-Schema)
