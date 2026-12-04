# Type Alias: DataInit\<S\>

```ts
type DataInit<S> = { readonly [K in keyof S]?: DataFieldInit<S[K]> };
```

Defined in: [src/engine/core/layout/types.ts:214](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/layout/types.ts#L214)

A data component's fields as plain JSON, every one optional (missing ones take their defaults).

## Type Parameters

### S

`S` *extends* [`Schema`](API-Type-Schema)
