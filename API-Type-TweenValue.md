# Type Alias: TweenValue

```ts
type TweenValue = 
  | number
  | boolean
  | Vector2
  | Vector3
  | Quaternion
  | Color
  | readonly number[];
```

Defined in: [src/plugins/animation/runtime/types.ts:244](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/types.ts#L244)

A field value a tween can drive: numbers, booleans and the engine's vector, quaternion and colour types (or their numbers).
