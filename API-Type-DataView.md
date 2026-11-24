# Type Alias: DataView\<S\>

```ts
type DataView<S> = { [K in keyof S]: number };
```

Defined in: [src/engine/core/data.ts:32](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/data.ts#L32)

The object you get from `node.getData(Def)` or a system row: live accessors over storage.

## Type Parameters

### S

`S` *extends* [`Schema`](API-Type-Schema)
