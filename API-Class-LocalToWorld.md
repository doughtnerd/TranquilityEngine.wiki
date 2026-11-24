# Class: LocalToWorld

Defined in: [src/engine/scene/LocalToWorld.ts:13](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/LocalToWorld.ts#L13)

A node's local-to-world matrix and what it tells you (ADR 0163), after Unity ECS's `LocalToWorld`:
`value` (the matrix), `position`, `rotation`, and the world directions `right` (+X), `up` (+Y) and
`forward` (+Z, where cameras look; Unity's coordinates, ADR 0164). Read from `transform.localToWorld`, which takes a snapshot: it
doesn't follow later moves.

## Properties

### value

```ts
readonly value: Float64Array;
```

Defined in: [src/engine/scene/LocalToWorld.ts:15](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/LocalToWorld.ts#L15)

The matrix, column-major (16 numbers; translation in 12..14).

## Accessors

### forward

#### Get Signature

```ts
get forward(): Vector3;
```

Defined in: [src/engine/scene/LocalToWorld.ts:40](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/LocalToWorld.ts#L40)

The node's forward (+Z) in world space, unit length.

##### Returns

[`Vector3`](API-Class-Vector3)

***

### position

#### Get Signature

```ts
get position(): Vector3;
```

Defined in: [src/engine/scene/LocalToWorld.ts:24](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/LocalToWorld.ts#L24)

World-space position (a new Vector3).

##### Returns

[`Vector3`](API-Class-Vector3)

***

### right

#### Get Signature

```ts
get right(): Vector3;
```

Defined in: [src/engine/scene/LocalToWorld.ts:36](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/LocalToWorld.ts#L36)

The node's +X axis in world space, unit length.

##### Returns

[`Vector3`](API-Class-Vector3)

***

### rotation

#### Get Signature

```ts
get rotation(): Quaternion;
```

Defined in: [src/engine/scene/LocalToWorld.ts:30](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/LocalToWorld.ts#L30)

World-space rotation, with scale taken out (a new Quaternion).

##### Returns

[`Quaternion`](API-Class-Quaternion)

***

### up

#### Get Signature

```ts
get up(): Vector3;
```

Defined in: [src/engine/scene/LocalToWorld.ts:38](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/LocalToWorld.ts#L38)

The node's +Y axis in world space, unit length.

##### Returns

[`Vector3`](API-Class-Vector3)

## Methods

### inverseTransformDirection()

```ts
inverseTransformDirection(direction): Vector3;
```

Defined in: [src/engine/scene/LocalToWorld.ts:62](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/LocalToWorld.ts#L62)

A world-space direction, in the node's local space.

#### Parameters

##### direction

[`Vec3Input`](API-Type-Vec3Input)

#### Returns

[`Vector3`](API-Class-Vector3)

***

### inverseTransformPoint()

```ts
inverseTransformPoint(point): Vector3;
```

Defined in: [src/engine/scene/LocalToWorld.ts:55](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/LocalToWorld.ts#L55)

A world-space point, in the node's local space.

#### Parameters

##### point

[`Vec3Input`](API-Type-Vec3Input)

#### Returns

[`Vector3`](API-Class-Vector3)

***

### transformDirection()

```ts
transformDirection(direction): Vector3;
```

Defined in: [src/engine/scene/LocalToWorld.ts:49](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/LocalToWorld.ts#L49)

A direction in the node's local space, in world space (rotation and scale, no translation).

#### Parameters

##### direction

[`Vec3Input`](API-Type-Vec3Input)

#### Returns

[`Vector3`](API-Class-Vector3)

***

### transformPoint()

```ts
transformPoint(point): Vector3;
```

Defined in: [src/engine/scene/LocalToWorld.ts:43](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/LocalToWorld.ts#L43)

A point in the node's local space, in world space.

#### Parameters

##### point

[`Vec3Input`](API-Type-Vec3Input)

#### Returns

[`Vector3`](API-Class-Vector3)
