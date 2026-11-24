# Class: Plane

Defined in: [src/engine/core/math.ts:254](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L254)

An infinite plane (ADR 0073): the points `p` where `normal . p + distance = 0`, like Unity's
`Plane`. `normal` is kept normalized; `distance` is the signed distance from the origin to the
plane, measured against the normal (`Plane.fromNormalAndPoint(up, [0, 2, 0])` has distance -2).

## Constructors

### Constructor

```ts
new Plane(normal?, distance?): Plane;
```

Defined in: [src/engine/core/math.ts:258](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L258)

#### Parameters

##### normal?

[`Vec3Input`](API-Type-Vec3Input) = `...`

##### distance?

`number` = `0`

#### Returns

`Plane`

## Properties

### distance

```ts
distance: number;
```

Defined in: [src/engine/core/math.ts:256](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L256)

***

### normal

```ts
readonly normal: Vector3;
```

Defined in: [src/engine/core/math.ts:255](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L255)

## Methods

### distanceToPoint()

```ts
distanceToPoint(point): number;
```

Defined in: [src/engine/core/math.ts:269](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L269)

Signed distance from the plane to `point`: positive on the side the normal faces.

#### Parameters

##### point

[`Vec3Like`](API-Interface-Vec3Like)

#### Returns

`number`

***

### raycast()

```ts
raycast(ray): number | null;
```

Defined in: [src/engine/core/math.ts:274](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L274)

The distance along `ray` to the plane, or null if the ray is parallel to it or points away.

#### Parameters

##### ray

[`Ray`](API-Class-Ray)

#### Returns

`number` \| `null`

***

### fromNormalAndPoint()

```ts
static fromNormalAndPoint(normal, point): Plane;
```

Defined in: [src/engine/core/math.ts:263](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L263)

#### Parameters

##### normal

[`Vec3Input`](API-Type-Vec3Input)

##### point

[`Vec3Input`](API-Type-Vec3Input)

#### Returns

`Plane`
