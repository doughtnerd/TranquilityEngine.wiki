# Type Alias: MaterialShader

```ts
type MaterialShader = 
  | "lit"
  | "unlit"
  | "physical"
  | "hair"
  | "skin"
  | "eye"
  | "subsurface"
  | "sprite-lit"
  | "sprite-unlit"
  | string & object;
```

Defined in: [src/engine/scene/material.ts:85](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L85)

`lit`, `unlit`, `physical`, the 2D sprite shaders `sprite-lit` and `sprite-unlit` (ADR 0399: for layered 2D draws;
a mesh draws them unlit), or the path of a shader graph or shader asset (`asset:shaders/water.shadergraph.json`, `asset:shaders/rim.shader.json`).
