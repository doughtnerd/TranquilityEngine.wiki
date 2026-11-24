# Type Alias: BindingSpec

```ts
type BindingSpec = 
  | string
| Omit<MappingSpec, "action">;
```

Defined in: [src/engine/input/actions.ts:56](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/actions.ts#L56)

A default mapping given inline: a control path, or a mapping without its action.
