# Type Alias: DataFieldValue\<T\>

```ts
type DataFieldValue<T> = T extends ScalarType<"bool"> ? boolean : T extends ScalarType ? number : T extends FixedStringType ? string : T extends ListType<infer E> ? ListView<E> : T extends RefType<infer C> ? InstanceOf<C> | null : T extends Schema ? DataView<T> : never;
```

Defined in: [src/engine/core/layout/types.ts:182](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/layout/types.ts#L182)

A field's value as views read it.

## Type Parameters

### T

`T`
