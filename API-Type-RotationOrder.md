# Type Alias: RotationOrder

```ts
type RotationOrder = "XYZ" | "XZY" | "YXZ" | "YZX" | "ZXY" | "ZYX";
```

Defined in: [src/engine/core/quaternion.ts:12](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/quaternion.ts#L12)

The order Euler angles are applied in, as in Unity.Mathematics' `RotationOrder`: `"ZXY"` turns about Z,
then X, then Y, each about the parent's (fixed) axes, so `q = qY · qX · qZ`. `"ZXY"` (yaw outermost) is
the default everywhere (ADR 0163). Angles are radians (ADR 0164).
