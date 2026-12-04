# Type Alias: DataValues\<S\>

```ts
type DataValues<S> = { readonly [K in keyof S]: PlainFieldValue<S[K]> };
```

Defined in: [src/engine/core/layout/types.ts:235](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/layout/types.ts#L235)

A data component's fields as plain data (ADR 0681): `$hudPlayer.hp` in a UI view bound to `HudPlayer`.

## Type Parameters

### S

`S` *extends* [`Schema`](API-Type-Schema)
