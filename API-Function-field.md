# Function: field()

```ts
function field(type, options?): (_value, context) => void;
```

Defined in: [src/engine/core/registry.ts:300](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/registry.ts#L300)

Field decorator: declare a serializable field and its type (and, for netcode, how it replicates).

## Parameters

### type

[`FieldType`](API-Type-FieldType)

### options?

[`FieldOptions`](API-Interface-FieldOptions)

## Returns

(`_value`, `context`) => `void`
