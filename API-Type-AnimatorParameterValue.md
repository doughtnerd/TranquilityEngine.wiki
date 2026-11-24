# Type Alias: AnimatorParameterValue

```ts
type AnimatorParameterValue = 
  | number
  | boolean
  | Vector2
  | Vector3
  | Quaternion
  | GameObject
  | null;
```

Defined in: [src/plugins/animation/runtime/types.ts:53](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/types.ts#L53)

A graph parameter's value (ADR 0372): `float`/`int` (number), `bool`, `vec2`, `vec3`, `quat` or `node` (a GameObject,
or null for none). `set` checks the value against the parameter's declared kind.
