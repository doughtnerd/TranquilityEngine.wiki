# Interface: ColliderDesc\<D\>

Defined in: [src/plugins/physics/runtime/backend.ts:168](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L168)

## Type Parameters

### D

`D` *extends* [`DimensionTypes`](API-Interface-DimensionTypes)

## Properties

### friction

```ts
readonly friction: number;
```

Defined in: [src/plugins/physics/runtime/backend.ts:175](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L175)

***

### groups

```ts
readonly groups: number;
```

Defined in: [src/plugins/physics/runtime/backend.ts:178](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L178)

Collision groups: layer membership in the high 16 bits, the layers it meets in the low 16 (`physics/layers.ts`).

***

### oneWay?

```ts
readonly oneWay?: 
  | {
  base: number;
  top: number;
  up: PhysicsVec2;
}
  | null;
```

Defined in: [src/plugins/physics/runtime/backend.ts:180](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L180)

2D, capability `oneWayPlatforms`: collide only with bodies coming down onto it from above `top` along `up` (`base`: its own height along `up` when made).

***

### parent

```ts
readonly parent: BackendBody<D> | null;
```

Defined in: [src/plugins/physics/runtime/backend.ts:173](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L173)

The body carrying it (its mass comes from the body's settings, not the shape), or null for a static collider.

***

### pose

```ts
readonly pose: Pose<D>;
```

Defined in: [src/plugins/physics/runtime/backend.ts:171](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L171)

Relative to `parent`, or in world space without one.

***

### restitution

```ts
readonly restitution: number;
```

Defined in: [src/plugins/physics/runtime/backend.ts:176](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L176)

***

### sensor

```ts
readonly sensor: boolean;
```

Defined in: [src/plugins/physics/runtime/backend.ts:174](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L174)

***

### shape

```ts
readonly shape: D["shape"];
```

Defined in: [src/plugins/physics/runtime/backend.ts:169](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L169)
