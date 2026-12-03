# Type Alias: DataFieldValue\<T\>

```ts
type DataFieldValue<T> = T extends ScalarType<"bool"> ? boolean : T extends ScalarType ? number : T extends FixedStringType ? string : T extends ListType<infer E> ? ListView<E> : T extends Schema ? DataView<T> : never;
```

Defined in: [src/engine/core/layout/types.ts:151](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/layout/types.ts#L151)

A field's value as views read it.

## Type Parameters

### T

`T`
