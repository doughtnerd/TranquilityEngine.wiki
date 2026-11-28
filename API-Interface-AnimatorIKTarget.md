# Interface: AnimatorIKTarget

Defined in: [src/plugins/animation/runtime/types.ts:185](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/types.ts#L185)

One IK goal of an Animator's rig stack, by its name in the graph (`anim.ik("LeftHand")`, ADR 0372).

## Properties

### name

```ts
readonly name: string;
```

Defined in: [src/plugins/animation/runtime/types.ts:187](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/types.ts#L187)

The goal's name in the graph.

## Methods

### target()

```ts
target(target, options?): this;
```

Defined in: [src/plugins/animation/runtime/types.ts:192](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/types.ts#L192)

Aim the goal at a node (followed every frame at its world transform) or a world position; null releases it back to
the graph's own target or binding. Returns this handle.

#### Parameters

##### target

  \| [`GameObject`](API-Class-GameObject)
  \| [`Vector3`](API-Class-Vector3)
  \| `null`

##### options?

[`AnimatorIKOptions`](API-Interface-AnimatorIKOptions)

#### Returns

`this`
