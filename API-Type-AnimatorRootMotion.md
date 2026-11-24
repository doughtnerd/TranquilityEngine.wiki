# Type Alias: AnimatorRootMotion

```ts
type AnimatorRootMotion = "none" | "transform" | "characterController" | "rigidBody";
```

Defined in: [src/plugins/animation/runtime/types.ts:27](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/types.ts#L27)

Where root motion goes (ADR 0372): nowhere (it is still written to the `RootMotion` buffer), the node's Transform,
its `CharacterController` or its kinematic `RigidBody` (the last two need the physics plugin).
