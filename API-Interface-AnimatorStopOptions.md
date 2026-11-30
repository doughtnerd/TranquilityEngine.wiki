# Interface: AnimatorStopOptions

Defined in: [src/plugins/animation/runtime/types.ts:116](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/types.ts#L116)

Options of `Animator.stop`. With neither `layer` nor `slot`, every play and slot stops.

## Properties

### fade?

```ts
readonly fade?: number;
```

Defined in: [src/plugins/animation/runtime/types.ts:122](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/types.ts#L122)

Seconds to fade out (default 0).

***

### layer?

```ts
readonly layer?: AnimatorLayer;
```

Defined in: [src/plugins/animation/runtime/types.ts:118](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/types.ts#L118)

Stop what plays on this layer of the implicit graph (on an Animator with a graph, without `slot`: ignored with a warning).

***

### slot?

```ts
readonly slot?: string;
```

Defined in: [src/plugins/animation/runtime/types.ts:120](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/types.ts#L120)

Stop the one-shot in this slot.
