# Function: field()

```ts
function field(type, options?): {
  (_value, context): void;
  <This, V>(value, context): ClassAccessorDecoratorResult<This, V>;
};
```

Defined in: [src/engine/core/registry.ts:315](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/registry.ts#L315)

Field decorator: declare a serializable field and its type (and, for netcode, how it replicates). On an auto-accessor
(`@field(Number) accessor gap = 0`, ADR 0667) the field is the same to scenes, the inspector and scripts, and a write
that changes it calls the component's `_fieldChanged(name, before, after)` when it has one.

## Parameters

### type

[`FieldType`](API-Type-FieldType)

### options?

[`FieldOptions`](API-Interface-FieldOptions)

## Returns

\{
  (`_value`, `context`): `void`;
  \<`This`, `V`\>(`value`, `context`): `ClassAccessorDecoratorResult`\<`This`, `V`\>;
\}
