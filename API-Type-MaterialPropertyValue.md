# Type Alias: MaterialPropertyValue

```ts
type MaterialPropertyValue = 
  | number
  | Vector2
  | Vector3
  | Color
  | readonly number[]
  | string;
```

Defined in: [src/engine/render/meshRenderer.ts:333](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/meshRenderer.ts#L333)

A value for `MeshRenderer.setMaterialProperty`: a number, vector, colour, 2–4 numbers, or a texture's asset path.
