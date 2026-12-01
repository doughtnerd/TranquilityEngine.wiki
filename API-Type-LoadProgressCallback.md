# Type Alias: LoadProgressCallback

```ts
type LoadProgressCallback = (progress, detail) => void;
```

Defined in: [src/engine/core/loadProgress.ts:22](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/loadProgress.ts#L22)

`onProgress`'s shape: the overall fraction first, so one-argument callbacks keep working.

## Parameters

### progress

`number`

### detail

[`LoadProgress`](API-Interface-LoadProgress)

## Returns

`void`
