# Type Alias: DecalBlend

```ts
type DecalBlend = "alpha" | "multiply" | "additive";
```

Defined in: [src/engine/render/decals.ts:13](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/decals.ts#L13)

How a decal changes what is under it. ADR 0785 §6.7: `alpha` writes the DBuffer over the surface before it is lit;
`multiply` writes the DBuffer's tint plane, darkening the surface's albedo before light; `additive` is an emissive
decal, adding light after the opaque pass (§6.8).
