# Function: predictedTick()

```ts
function predictedTick(world?): number;
```

Defined in: [src/engine/net/prediction.ts:426](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/prediction.ts#L426)

The tick predicted systems are simulating: on a network client, the replayed tick while they
catch up or re-simulate, else `time.network.serverTick`; on a server, its tick. -1 in a World
that isn't networked.

## Parameters

### world?

`World` = `...`

## Returns

`number`
