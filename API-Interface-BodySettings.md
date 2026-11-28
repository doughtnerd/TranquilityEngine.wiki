# Interface: BodySettings

Defined in: [src/plugins/physics/runtime/backend.ts:135](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L135)

A body's simulation settings. Locks are per axis: translations x, y(, z); rotations: one (2D) or x, y, z (3D).

## Properties

### angularDamping

```ts
readonly angularDamping: number;
```

Defined in: [src/plugins/physics/runtime/backend.ts:142](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L142)

***

### ccd

```ts
readonly ccd: boolean;
```

Defined in: [src/plugins/physics/runtime/backend.ts:146](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L146)

Continuous collision detection (capability `continuousCollision`).

***

### gravityScale

```ts
readonly gravityScale: number;
```

Defined in: [src/plugins/physics/runtime/backend.ts:140](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L140)

***

### inertia

```ts
readonly inertia: number;
```

Defined in: [src/plugins/physics/runtime/backend.ts:139](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L139)

Mass-like inertia around each rotation axis.

***

### linearDamping

```ts
readonly linearDamping: number;
```

Defined in: [src/plugins/physics/runtime/backend.ts:141](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L141)

***

### lockRotation

```ts
readonly lockRotation: readonly boolean[];
```

Defined in: [src/plugins/physics/runtime/backend.ts:144](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L144)

***

### lockTranslation

```ts
readonly lockTranslation: readonly boolean[];
```

Defined in: [src/plugins/physics/runtime/backend.ts:143](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L143)

***

### mass

```ts
readonly mass: number;
```

Defined in: [src/plugins/physics/runtime/backend.ts:137](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L137)

***

### type

```ts
readonly type: BodyType;
```

Defined in: [src/plugins/physics/runtime/backend.ts:136](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L136)
