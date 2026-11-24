# Interface: AnimatorBone

Defined in: [src/plugins/animation/runtime/types.ts:203](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/types.ts#L203)

A bone of the Animator's skeleton for reading and overriding (`anim.bone("Head")`, ADR 0372). Reads give this frame's
evaluated local pose; writes override it for this frame only, applied after `lateUpdate()` and before attachments
follow and bones upload (write again each frame to keep an override).

## Properties

### localPosition

```ts
localPosition: Vector3;
```

Defined in: [src/plugins/animation/runtime/types.ts:207](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/types.ts#L207)

Position relative to the parent bone.

***

### localRotation

```ts
localRotation: Quaternion;
```

Defined in: [src/plugins/animation/runtime/types.ts:209](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/types.ts#L209)

Rotation relative to the parent bone.

***

### localScale

```ts
localScale: Vector3;
```

Defined in: [src/plugins/animation/runtime/types.ts:211](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/types.ts#L211)

Scale relative to the parent bone.

***

### name

```ts
readonly name: string;
```

Defined in: [src/plugins/animation/runtime/types.ts:205](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/types.ts#L205)

The bone's name in the skeleton.
