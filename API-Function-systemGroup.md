# Function: systemGroup()

```ts
function systemGroup(id, options?): <T>(value, context) => void;
```

Defined in: [src/engine/core/systemDecorators.ts:70](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/systemDecorators.ts#L70)

Class decorator: register a group (a `SystemGroup` subclass) under a stable id (ADR 0679).

## Parameters

### id

`string`

### options?

[`SystemOptions`](API-Interface-SystemOptions) = `{}`

## Returns

\<`T`\>(`value`, `context`) => `void`
