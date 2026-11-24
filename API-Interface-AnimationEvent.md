# Interface: AnimationEvent

Defined in: [src/plugins/animation/runtime/buffers.ts:18](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/buffers.ts#L18)

One notify (an `event` track key or notify state, ADR 0371, 0372). The behaviours of the Animator's node that define
`method` get `method(e)`; systems read the same records from `AnimationEvents`.

## Properties

### animator

```ts
readonly animator: Animator;
```

Defined in: [src/plugins/animation/runtime/buffers.ts:21](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/buffers.ts#L21)

***

### args

```ts
readonly args: readonly (string | number | boolean | null)[];
```

Defined in: [src/plugins/animation/runtime/buffers.ts:26](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/buffers.ts#L26)

The key's arguments, as written in the clip.

***

### clip

```ts
readonly clip: string;
```

Defined in: [src/plugins/animation/runtime/buffers.ts:28](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/buffers.ts#L28)

The clip the key belongs to (its asset reference).

***

### method

```ts
readonly method: string;
```

Defined in: [src/plugins/animation/runtime/buffers.ts:23](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/buffers.ts#L23)

The method the track names.

***

### node

```ts
readonly node: GameObject;
```

Defined in: [src/plugins/animation/runtime/buffers.ts:20](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/buffers.ts#L20)

The Animator's node (whose behaviours got the call).

***

### phase

```ts
readonly phase: AnimationEventPhase;
```

Defined in: [src/plugins/animation/runtime/buffers.ts:24](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/buffers.ts#L24)

***

### time

```ts
readonly time: number;
```

Defined in: [src/plugins/animation/runtime/buffers.ts:30](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/buffers.ts#L30)

The key's time in the clip, in seconds.
