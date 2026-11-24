# Variable: SKY\_FORMAT

```ts
const SKY_FORMAT: "myco.sky@1" = "myco.sky@1";
```

Defined in: [src/engine/sky/skyFormat.ts:11](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/sky/skyFormat.ts#L11)

The sky asset format (ADR 0112): `*.sky.json` files describing a procedural sky in layers — a
physically based atmosphere or a simple gradient, sun and moon discs, cloud layers, stars, a
horizon blend towards the World's fog, exposure, and how the sky lights the scene.

Plain data only (no Babylon types; ADR 0010). Colours are `#rrggbb` sRGB strings, angles are
degrees, times are hours. Parsing is lenient like the other JSON assets: a bad or missing value
reads as its default and is reported, never thrown.
