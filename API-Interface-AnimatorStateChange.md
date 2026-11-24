# Interface: AnimatorStateChange

Defined in: [src/plugins/animation/runtime/buffers.ts:34](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/buffers.ts#L34)

One state change of an Animator's state machine (ADR 0372).

## Properties

### animator

```ts
readonly animator: Animator;
```

Defined in: [src/plugins/animation/runtime/buffers.ts:35](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/buffers.ts#L35)

***

### from

```ts
readonly from: string | null;
```

Defined in: [src/plugins/animation/runtime/buffers.ts:39](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/buffers.ts#L39)

The state left, or null on the layer's first entry.

***

### layer

```ts
readonly layer: string;
```

Defined in: [src/plugins/animation/runtime/buffers.ts:37](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/buffers.ts#L37)

The layer's name.

***

### to

```ts
readonly to: string;
```

Defined in: [src/plugins/animation/runtime/buffers.ts:41](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/buffers.ts#L41)

The state entered.
