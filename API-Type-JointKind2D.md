# Type Alias: JointKind2D

```ts
type JointKind2D = "fixed" | "revolute" | "prismatic" | "rope" | "spring";
```

Defined in: [src/plugins/physics/runtime/backend.ts:71](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L71)

Joints between two bodies: `body1` is the connected body (or a fixed one standing in for the world), `body2` the joint's own.
