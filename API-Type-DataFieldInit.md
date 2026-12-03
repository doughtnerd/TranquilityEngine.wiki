# Type Alias: DataFieldInit\<T\>

```ts
type DataFieldInit<T> = T extends ScalarType ? number | boolean : T extends FixedStringType ? string : T extends ListType<infer E> ? readonly FieldInit<E>[] : T extends Schema ? DataInit<T> : never;
```

Defined in: [src/engine/core/layout/types.ts:164](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/layout/types.ts#L164)

What a field accepts when written, or in `addData`'s init: plain JSON.

## Type Parameters

### T

`T`
