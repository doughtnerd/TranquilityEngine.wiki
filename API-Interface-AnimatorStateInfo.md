# Interface: AnimatorStateInfo

Defined in: [src/plugins/animation/runtime/types.ts:159](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/types.ts#L159)

What `Animator.state(layer)` reports (ADR 0372).

## Properties

### name

```ts
readonly name: string;
```

Defined in: [src/plugins/animation/runtime/types.ts:161](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/types.ts#L161)

The active state's name ("" when the layer has none).

***

### normalizedTime

```ts
readonly normalizedTime: number;
```

Defined in: [src/plugins/animation/runtime/types.ts:165](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/types.ts#L165)

The state's playhead in its main clip, 0–1 per cycle (it passes 1 for looping clips).

***

### time

```ts
readonly time: number;
```

Defined in: [src/plugins/animation/runtime/types.ts:163](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/types.ts#L163)

Seconds since the state was entered.

***

### transitioningTo

```ts
readonly transitioningTo: string | null;
```

Defined in: [src/plugins/animation/runtime/types.ts:169](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/types.ts#L169)

The state a transition is blending to, or null.

***

### weight

```ts
readonly weight: number;
```

Defined in: [src/plugins/animation/runtime/types.ts:167](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/types.ts#L167)

The state's weight in the layer's output (below 1 while a transition blends it out).
