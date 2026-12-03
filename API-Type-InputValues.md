# Type Alias: InputValues\<S\>

```ts
type InputValues<S> = { [K in keyof S]: number };
```

Defined in: [src/engine/net/messages.ts:89](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/messages.ts#L89)

An input's values: numbers, booleans as 0 or 1 (ADR 0680: inputs hold numbers and booleans only).

## Type Parameters

### S

`S` *extends* [`ScalarSchema`](API-Type-ScalarSchema)
