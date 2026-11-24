# Function: defineActions()

```ts
function defineActions<Spec>(
   id, 
   spec, 
   options?
): ActionSetDef<Spec>;
```

Defined in: [src/engine/input/actions.ts:221](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/actions.ts#L221)

Declare an action set: a data component with one value, phase and time per action (ADR 0336).
Players get every defined set; pawns get their player's (ADR 0337).

## Type Parameters

### Spec

`Spec` *extends* `ActionSpec`

## Parameters

### id

`string`

### spec

`Spec`

### options?

[`ActionSetOptions`](API-Interface-ActionSetOptions) = `{}`

## Returns

[`ActionSetDef`](API-Interface-ActionSetDef)\<`Spec`\>
