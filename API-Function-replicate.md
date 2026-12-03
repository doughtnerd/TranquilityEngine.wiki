# Function: replicate()

```ts
function replicate(def, options?): void;
```

Defined in: [src/engine/net/replication.ts:73](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/replication.ts#L73)

Mark a data component as replicated. Both ends must call it the same way (it's part of the
game's code, like the component itself).

```ts
export const Health = defineComponent("game.Health", { current: f32, max: f32 });
replicate(Health, { encoding: { current: { quantize: 0.1 } } });
```

## Parameters

### def

[`DataComponentDef`](API-Interface-DataComponentDef)

### options?

[`DataReplication`](API-Interface-DataReplication) = `{}`

## Returns

`void`
