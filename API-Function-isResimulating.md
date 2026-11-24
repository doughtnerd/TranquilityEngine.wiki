# Function: isResimulating()

```ts
function isResimulating(world?): boolean;
```

Defined in: [src/engine/net/prediction.ts:432](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/prediction.ts#L432)

True while a client re-simulates ticks it already predicted, after a correction. Predicted
systems can skip one-off effects (sounds, particles) then.

## Parameters

### world?

`World` = `...`

## Returns

`boolean`
