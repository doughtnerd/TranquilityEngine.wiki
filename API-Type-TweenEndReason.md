# Type Alias: TweenEndReason

```ts
type TweenEndReason = "finished" | "stopped" | "destroyed";
```

Defined in: [src/plugins/animation/runtime/types.ts:233](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/types.ts#L233)

Why a tween (or a sequence or parallel group) ended (ADR 0372): `destroyed` when its target node or component was destroyed.
