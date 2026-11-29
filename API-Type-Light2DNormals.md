# Type Alias: Light2DNormals

```ts
type Light2DNormals = "off" | "fast" | "accurate";
```

Defined in: [src/engine/render/components.ts:46](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L46)

How a 2D light lights normal maps (ADR 0415): not at all, by its batch's averaged direction, or per light (point lights, high tier).
