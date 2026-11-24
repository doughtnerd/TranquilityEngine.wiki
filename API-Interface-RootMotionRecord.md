# Interface: RootMotionRecord

Defined in: [src/plugins/animation/runtime/buffers.ts:48](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/buffers.ts#L48)

One frame's (or fixed step's) root motion of an Animator's node (ADR 0372), in the character's frame at the step's
start. Pushed in every `rootMotion` mode, `"none"` included, so systems can apply it themselves.

## Properties

### delta

```ts
readonly delta: object;
```

Defined in: [src/plugins/animation/runtime/buffers.ts:50](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/buffers.ts#L50)

#### position

```ts
readonly position: Vector3;
```

#### rotation

```ts
readonly rotation: Quaternion;
```

***

### node

```ts
readonly node: GameObject;
```

Defined in: [src/plugins/animation/runtime/buffers.ts:49](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/buffers.ts#L49)
