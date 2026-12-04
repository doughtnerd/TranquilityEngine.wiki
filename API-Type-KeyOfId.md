# Type Alias: KeyOfId\<Id\>

```ts
type KeyOfId<Id> = Id extends `${string}.${infer Rest}` ? KeyOfId<Rest> : Uncapitalize<Id>;
```

Defined in: [src/engine/core/data.ts:55](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/data.ts#L55)

The row key `defineComponent` derives from an id, as a type (ADR 0682): the last dot-separated segment with its first
letter lower-cased (`"pirates.HudPlayer"` → `"hudPlayer"`).

## Type Parameters

### Id

`Id` *extends* `string`
