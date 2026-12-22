# Class: LocalToWorld

Defined in: [src/engine/core/LocalToWorld.ts:73](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/LocalToWorld.ts#L73)

A node's local-to-world matrix and what it tells you (ADR 0163), after Unity ECS's `LocalToWorld`:
`value` (the matrix), `position`, `rotation`, and the world directions `right` (+X), `up` (+Y) and
`forward` (+Z, where cameras look; Unity's coordinates, ADR 0164). Read from `transform.localToWorld`, which takes a snapshot: it
doesn't follow later moves. To convert a point each frame, `transform.transformPoint` and its siblings read the
node's matrix where it is and make no snapshot (ADR 0822).

The four conversions take an `out` to fill and return in place of a new vector. It may be the vector converted.

## Properties

### value

```ts
readonly value: Float64Array;
```

Defined in: [src/engine/core/LocalToWorld.ts:75](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/LocalToWorld.ts#L75)

The matrix, column-major (16 numbers; translation in 12..14).

## Accessors

### forward

#### Get Signature

```ts
get forward(): Vector3;
```

Defined in: [src/engine/core/LocalToWorld.ts:100](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/LocalToWorld.ts#L100)

The node's forward (+Z) in world space, unit length.

##### Returns

[`Vector3`](API-Class-Vector3)

***

### position

#### Get Signature

```ts
get position(): Vector3;
```

Defined in: [src/engine/core/LocalToWorld.ts:84](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/LocalToWorld.ts#L84)

World-space position (a new Vector3).

##### Returns

[`Vector3`](API-Class-Vector3)

***

### right

#### Get Signature

```ts
get right(): Vector3;
```

Defined in: [src/engine/core/LocalToWorld.ts:96](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/LocalToWorld.ts#L96)

The node's +X axis in world space, unit length.

##### Returns

[`Vector3`](API-Class-Vector3)

***

### rotation

#### Get Signature

```ts
get rotation(): Quaternion;
```

Defined in: [src/engine/core/LocalToWorld.ts:90](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/LocalToWorld.ts#L90)

World-space rotation, with scale taken out (a new Quaternion).

##### Returns

[`Quaternion`](API-Class-Quaternion)

***

### up

#### Get Signature

```ts
get up(): Vector3;
```

Defined in: [src/engine/core/LocalToWorld.ts:98](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/LocalToWorld.ts#L98)

The node's +Y axis in world space, unit length.

##### Returns

[`Vector3`](API-Class-Vector3)

## Methods

### inverseTransformDirection()

```ts
inverseTransformDirection(direction, out?): Vector3;
```

Defined in: [src/engine/core/LocalToWorld.ts:112](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/LocalToWorld.ts#L112)

A world-space direction, in the node's local space.

#### Parameters

##### direction

[`Vec3Input`](API-Type-Vec3Input)

##### out?

[`Vector3`](API-Class-Vector3)

#### Returns

[`Vector3`](API-Class-Vector3)

***

### inverseTransformPoint()

```ts
inverseTransformPoint(point, out?): Vector3;
```

Defined in: [src/engine/core/LocalToWorld.ts:109](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/LocalToWorld.ts#L109)

A world-space point, in the node's local space.

#### Parameters

##### point

[`Vec3Input`](API-Type-Vec3Input)

##### out?

[`Vector3`](API-Class-Vector3)

#### Returns

[`Vector3`](API-Class-Vector3)

***

### transformDirection()

```ts
transformDirection(direction, out?): Vector3;
```

Defined in: [src/engine/core/LocalToWorld.ts:106](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/LocalToWorld.ts#L106)

A direction in the node's local space, in world space (rotation and scale, no translation).

#### Parameters

##### direction

[`Vec3Input`](API-Type-Vec3Input)

##### out?

[`Vector3`](API-Class-Vector3)

#### Returns

[`Vector3`](API-Class-Vector3)

***

### transformPoint()

```ts
transformPoint(point, out?): Vector3;
```

Defined in: [src/engine/core/LocalToWorld.ts:103](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/LocalToWorld.ts#L103)

A point in the node's local space, in world space.

#### Parameters

##### point

[`Vec3Input`](API-Type-Vec3Input)

##### out?

[`Vector3`](API-Class-Vector3)

#### Returns

[`Vector3`](API-Class-Vector3)
