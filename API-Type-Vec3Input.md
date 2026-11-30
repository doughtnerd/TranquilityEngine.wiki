# Type Alias: Vec3Input

```ts
type Vec3Input = 
  | Vec3Like
  | readonly [number, number, number]
  | readonly number[];
```

Defined in: [src/engine/core/vector.ts:25](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/vector.ts#L25)

Accepts `[x, y, z]`, `{x, y, z}` or a Vector3.
