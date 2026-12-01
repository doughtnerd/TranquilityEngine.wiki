# Type Alias: TriggerFactory\<P\>

```ts
type TriggerFactory<P> = (params) => CustomTrigger;
```

Defined in: [src/engine/input/triggers.ts:232](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/triggers.ts#L232)

Makes a custom trigger from the value its spec gives under its name (`{ "game.doubleHold": params }`).

## Type Parameters

### P

`P` = `unknown`

## Parameters

### params

`P`

## Returns

[`CustomTrigger`](API-Interface-CustomTrigger)
