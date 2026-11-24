# Type Alias: Columns\<S\>

```ts
type Columns<S> = { readonly [K in keyof S]: ColumnArray<S[K]> };
```

Defined in: [src/engine/core/data.ts:29](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/data.ts#L29)

A data component's fields as their typed arrays, indexed by node slot (`rows.column`, ADR 0064).

## Type Parameters

### S

`S` *extends* [`Schema`](API-Type-Schema)
