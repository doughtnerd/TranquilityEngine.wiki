# Interface: BodySettings

Defined in: [src/plugins/physics/runtime/backend.ts:129](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L129)

A body's simulation settings. Locks are per axis: translations x, y(, z); rotations: one (2D) or x, y, z (3D).

## Properties

### angularDamping

```ts
readonly angularDamping: number;
```

Defined in: [src/plugins/physics/runtime/backend.ts:136](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L136)

***

### ccd

```ts
readonly ccd: boolean;
```

Defined in: [src/plugins/physics/runtime/backend.ts:140](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L140)

Continuous collision detection (capability `continuousCollision`).

***

### gravityScale

```ts
readonly gravityScale: number;
```

Defined in: [src/plugins/physics/runtime/backend.ts:134](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L134)

***

### inertia

```ts
readonly inertia: number;
```

Defined in: [src/plugins/physics/runtime/backend.ts:133](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L133)

Mass-like inertia around each rotation axis.

***

### linearDamping

```ts
readonly linearDamping: number;
```

Defined in: [src/plugins/physics/runtime/backend.ts:135](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L135)

***

### lockRotation

```ts
readonly lockRotation: readonly boolean[];
```

Defined in: [src/plugins/physics/runtime/backend.ts:138](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L138)

***

### lockTranslation

```ts
readonly lockTranslation: readonly boolean[];
```

Defined in: [src/plugins/physics/runtime/backend.ts:137](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L137)

***

### mass

```ts
readonly mass: number;
```

Defined in: [src/plugins/physics/runtime/backend.ts:131](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L131)

***

### type

```ts
readonly type: BodyType;
```

Defined in: [src/plugins/physics/runtime/backend.ts:130](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L130)
