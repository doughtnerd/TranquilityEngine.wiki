# Interface: AnimationPlayResult

Defined in: [src/plugins/animation/runtime/types.ts:59](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/types.ts#L59)

What the promise of `Animator.play`, `Animator.crossfade` and `TimelineDirector.play` resolves with: it never rejects, and never hangs.

## Properties

### reason

```ts
readonly reason: AnimationPlayEndReason;
```

Defined in: [src/plugins/animation/runtime/types.ts:60](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/types.ts#L60)
