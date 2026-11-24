# Type Alias: SkinnedBoundsMode

```ts
type SkinnedBoundsMode = "bones" | "fixed";
```

Defined in: [src/plugins/animation/runtime/types.ts:42](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/types.ts#L42)

How a `SkinnedMeshRenderer`'s culling bounds are found (ADR 0370): from the animated bones each frame, or the fixed
box `boundsCenter` / `boundsSize` (cheaper; for meshes whose motion stays inside a known box).
