# Interface: AnimatorIKOptions

Defined in: [src/plugins/animation/runtime/types.ts:173](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/types.ts#L173)

Options of `AnimatorIKTarget.target` (ADR 0372).

## Properties

### hint?

```ts
readonly hint?: 
  | GameObject
  | Vector3;
```

Defined in: [src/plugins/animation/runtime/types.ts:181](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/types.ts#L181)

A pole (elbow or knee) hint: a node or a world position.

***

### rotation?

```ts
readonly rotation?: Quaternion;
```

Defined in: [src/plugins/animation/runtime/types.ts:177](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/types.ts#L177)

A rotation for the end bone (world space); default: keep the animated rotation.

***

### rotationWeight?

```ts
readonly rotationWeight?: number;
```

Defined in: [src/plugins/animation/runtime/types.ts:179](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/types.ts#L179)

How much the end bone turns to `rotation`, 0–1 (default 1 when `rotation` is given).

***

### weight?

```ts
readonly weight?: number;
```

Defined in: [src/plugins/animation/runtime/types.ts:175](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/types.ts#L175)

How much the solver pulls toward the target, 0–1 (default 1).
