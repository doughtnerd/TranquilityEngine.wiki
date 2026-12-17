# Type Alias: TextureCompression

```ts
type TextureCompression = "none" | "low" | "normal" | "high";
```

Defined in: [src/engine/scene/importSettings.ts:95](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L95)

How hard a texture is compressed on its way to the GPU: `none` keeps it as authored; `high` is smallest and lowest quality (ADR 0115).
