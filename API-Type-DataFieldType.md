# Type Alias: DataFieldType

```ts
type DataFieldType = 
  | ScalarType
  | FixedStringType
  | ListType
  | RefType
  | Schema;
```

Defined in: [src/engine/core/layout/types.ts:78](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/layout/types.ts#L78)

Any field type: a scalar, a string, a list, or a nested schema.
