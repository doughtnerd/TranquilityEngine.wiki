# Type Alias: DataView\<S\>

```ts
type DataView<S> = { -readonly [K in keyof S]: DataFieldValue<S[K]> };
```

Defined in: [src/engine/core/layout/types.ts:217](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/layout/types.ts#L217)

The object you get from `node.getData(Def)` or a system row: live accessors over storage.

## Type Parameters

### S

`S` *extends* [`Schema`](API-Type-Schema)
