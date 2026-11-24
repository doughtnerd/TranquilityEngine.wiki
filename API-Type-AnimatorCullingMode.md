# Type Alias: AnimatorCullingMode

```ts
type AnimatorCullingMode = "always" | "whenVisible" | "rootMotionOnly";
```

Defined in: [src/plugins/animation/runtime/types.ts:21](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/types.ts#L21)

What an Animator does while it can't be seen (ADR 0370): keep animating, freeze its pose while playheads advance
(`whenVisible`), or keep only root motion.
