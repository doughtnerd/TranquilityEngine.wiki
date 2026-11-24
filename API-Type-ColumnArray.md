# Type Alias: ColumnArray\<T\>

```ts
type ColumnArray<T> = T["kind"] extends "f32" ? Float32Array : T["kind"] extends "i32" ? Int32Array : Uint8Array;
```

Defined in: [src/engine/core/data.ts:26](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/data.ts#L26)

The typed array a field is stored in.

## Type Parameters

### T

`T` *extends* [`ScalarType`](API-Interface-ScalarType)
