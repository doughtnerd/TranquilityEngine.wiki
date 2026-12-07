# Interface: BodySettings

Defined in: [src/plugins/physics/runtime/backend.ts:141](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L141)

A body's simulation settings. Locks are per axis: translations x, y(, z); rotations: one (2D) or x, y, z (3D).

## Properties

### angularDamping

```ts
readonly angularDamping: number;
```

Defined in: [src/plugins/physics/runtime/backend.ts:148](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L148)

***

### ccd

```ts
readonly ccd: boolean;
```

Defined in: [src/plugins/physics/runtime/backend.ts:152](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L152)

Continuous collision detection (capability `continuousCollision`).

***

### gravityScale

```ts
readonly gravityScale: number;
```

Defined in: [src/plugins/physics/runtime/backend.ts:146](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L146)

***

### inertia

```ts
readonly inertia: number;
```

Defined in: [src/plugins/physics/runtime/backend.ts:145](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L145)

Mass-like inertia around each rotation axis.

***

### linearDamping

```ts
readonly linearDamping: number;
```

Defined in: [src/plugins/physics/runtime/backend.ts:147](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L147)

***

### lockRotation

```ts
readonly lockRotation: readonly boolean[];
```

Defined in: [src/plugins/physics/runtime/backend.ts:150](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L150)

***

### lockTranslation

```ts
readonly lockTranslation: readonly boolean[];
```

Defined in: [src/plugins/physics/runtime/backend.ts:149](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L149)

***

### mass

```ts
readonly mass: number;
```

Defined in: [src/plugins/physics/runtime/backend.ts:143](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L143)

***

### type

```ts
readonly type: BodyType;
```

Defined in: [src/plugins/physics/runtime/backend.ts:142](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L142)
