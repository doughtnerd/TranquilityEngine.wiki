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

Defined in: [src/engine/core/worlds.ts:217](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/worlds.ts#L217)

`WorldHandle.load`'s options (ADR 0615).
