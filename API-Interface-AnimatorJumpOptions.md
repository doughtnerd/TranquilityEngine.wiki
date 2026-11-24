# Interface: AnimatorJumpOptions

Defined in: [src/plugins/animation/runtime/types.ts:148](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/types.ts#L148)

Options of `Animator.jump`.

## Properties

### layer?

```ts
readonly layer?: AnimatorLayer;
```

Defined in: [src/plugins/animation/runtime/types.ts:150](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/types.ts#L150)

The layer whose state machine jumps (default 0).

***

### normalizedTime?

```ts
readonly normalizedTime?: number;
```

Defined in: [src/plugins/animation/runtime/types.ts:155](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/types.ts#L155)

Enter the state this far in: cycles of its clips (0.5 is halfway; a looping clip wraps past 1, a one-shot holds its
end), as Unity's `Play(state, layer, normalizedTime)`. Default 0, the state's start. Nothing fires for the skipped part.
