# Function: defineInputContext()

```ts
function defineInputContext(spec): InputContextSpec;
```

Defined in: [src/engine/input/contexts.ts:44](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/contexts.ts#L44)

Register a context in code, under its name. `InputContext.context` names it (or names a
`*.input.json` asset path). Registering a name again replaces it.

## Parameters

### spec

[`InputContextSpec`](API-Interface-InputContextSpec)

## Returns

[`InputContextSpec`](API-Interface-InputContextSpec)
