# Interface: ColliderDesc\<D\>

Defined in: [src/plugins/physics/runtime/backend.ts:175](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L175)

## Type Parameters

### D

`D` *extends* [`DimensionTypes`](API-Interface-DimensionTypes)

## Properties

### friction

```ts
readonly friction: number;
```

Defined in: [src/plugins/physics/runtime/backend.ts:182](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L182)

***

### groups

```ts
readonly groups: number;
```

Defined in: [src/plugins/physics/runtime/backend.ts:185](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L185)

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

Defined in: [src/plugins/physics/runtime/backend.ts:191](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L191)

2D, capability `oneWayPlatforms` (ADR 0105, 0439): collide only with bodies coming down onto it from above `top` along
`up` (`base`: its own height along `up` when made). Rigid bodies (through contacts) and character controllers
(through their moves, ground snap and casts) both honour it, and `dropThrough` lets a body through.

***

### parent

```ts
readonly parent: BackendBody<D> | null;
```

Defined in: [src/plugins/physics/runtime/backend.ts:180](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L180)

The body carrying it (its mass comes from the body's settings, not the shape), or null for a static collider.

***

### pose

```ts
readonly pose: Pose<D>;
```

Defined in: [src/plugins/physics/runtime/backend.ts:178](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L178)

Relative to `parent`, or in world space without one.

***

### restitution

```ts
readonly restitution: number;
```

Defined in: [src/plugins/physics/runtime/backend.ts:183](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L183)

***

### sensor

```ts
readonly sensor: boolean;
```

Defined in: [src/plugins/physics/runtime/backend.ts:181](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L181)

***

### shape

```ts
readonly shape: D["shape"];
```

Defined in: [src/plugins/physics/runtime/backend.ts:176](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L176)
