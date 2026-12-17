# Type Alias: TextureWrap

```ts
type TextureWrap = "auto" | "clamp" | "repeat" | "mirror";
```

Defined in: [src/engine/scene/importSettings.ts:94](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L94)

How an image wraps past its edge; `"auto"` (the default, ADR 0787) repeats where a 3D surface reads it and clamps where a quad does.
