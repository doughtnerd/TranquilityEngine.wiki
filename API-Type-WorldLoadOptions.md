# Type Alias: WorldLoadOptions

```ts
type WorldLoadOptions = 
  | {
  additive?: false;
  hold?: boolean;
  onProgress?: LoadProgressCallback;
  signal?: AbortSignal;
}
  | {
  additive: true;
  hold?: false;
  onProgress?: LoadProgressCallback;
  signal?: AbortSignal;
};
```

Defined in: [src/engine/core/worlds.ts:222](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/worlds.ts#L222)

`WorldHandle.load`'s options (ADR 0615).
