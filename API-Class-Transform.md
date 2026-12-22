# Class: Transform

Defined in: [src/engine/core/Transform.ts:24](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Transform.ts#L24)

A node's position, rotation and scale (ADR 0008, 0010, 0163).

`position`, `rotation` (a quaternion) and `scale` are **local** (relative to the parent), as the fields
of Unity ECS's `LocalTransform`, and are live views (ADR 0019): `transform.position.x += 1` moves the
node. Use `.clone()` to keep a snapshot. Turn with `rotate`, `rotateX/Y/Z` rather than by editing
Euler angles. World space: `localToWorld` (as Unity ECS's `LocalToWorld`), `worldPosition`,
`worldRotation`, `worldRotation2D` and `worldScale`; `transformPoint`, `transformDirection` and their inverses
convert between the node's space and the world's where the node is now (ADR 0822).

Transform data lives in the World's typed arrays; this class is a facade over it.

## Accessors

### eulerAngles

#### Get Signature

```ts
get eulerAngles(): Vector3;
```

Defined in: [src/engine/core/Transform.ts:73](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Transform.ts#L73)

Local rotation as Euler angles in radians, as Unity's `localEulerAngles` (but radians, ADR 0164): order
ZXY (roll, then pitch, then yaw), each read back in [0, 2π). Returns a copy. Reading, changing and writing
back works for yaw (y) all the way round but not for pitch (x) past ±π/2, which reads back flipped; turn
with `rotate`, `rotateX/Y/Z` instead.

##### Returns

[`Vector3`](API-Class-Vector3)

#### Set Signature

```ts
set eulerAngles(v): void;
```

Defined in: [src/engine/core/Transform.ts:74](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Transform.ts#L74)

##### Parameters

###### v

[`Vec3Input`](API-Type-Vec3Input)

##### Returns

`void`

***

### localToWorld

#### Get Signature

```ts
get localToWorld(): LocalToWorld;
```

Defined in: [src/engine/core/Transform.ts:176](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Transform.ts#L176)

A snapshot of the node's local-to-world matrix (as Unity ECS's `LocalToWorld`): `value`, `position`,
`rotation`, `right`, `up`, `forward`, and `transformPoint` / `inverseTransformPoint` to convert
points between this node's space and world space. To convert a point each frame, use the methods below: they
make no snapshot.

##### Returns

[`LocalToWorld`](API-Class-LocalToWorld)

***

### node

#### Get Signature

```ts
get node(): GameObject;
```

Defined in: [src/engine/core/Transform.ts:47](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Transform.ts#L47)

##### Returns

[`GameObject`](API-Class-GameObject)

***

### position

#### Get Signature

```ts
get position(): Vector3;
```

Defined in: [src/engine/core/Transform.ts:52](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Transform.ts#L52)

Local position (live view).

##### Returns

[`Vector3`](API-Class-Vector3)

#### Set Signature

```ts
set position(v): void;
```

Defined in: [src/engine/core/Transform.ts:53](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Transform.ts#L53)

##### Parameters

###### v

[`Vec3Input`](API-Type-Vec3Input)

##### Returns

`void`

***

### position2D

#### Get Signature

```ts
get position2D(): Vector2;
```

Defined in: [src/engine/core/Transform.ts:56](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Transform.ts#L56)

Local x/y position (live view over the same storage as `position`).

##### Returns

[`Vector2`](API-Class-Vector2)

#### Set Signature

```ts
set position2D(v): void;
```

Defined in: [src/engine/core/Transform.ts:57](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Transform.ts#L57)

##### Parameters

###### v

[`Vector2`](API-Class-Vector2) \| readonly \[`number`, `number`\]

##### Returns

`void`

***

### rotation

#### Get Signature

```ts
get rotation(): Quaternion;
```

Defined in: [src/engine/core/Transform.ts:60](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Transform.ts#L60)

Local rotation (live view).

##### Returns

[`Quaternion`](API-Class-Quaternion)

#### Set Signature

```ts
set rotation(q): void;
```

Defined in: [src/engine/core/Transform.ts:61](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Transform.ts#L61)

##### Parameters

###### q

[`Quaternion`](API-Class-Quaternion)

##### Returns

`void`

***

### rotation2D

#### Get Signature

```ts
get rotation2D(): number;
```

Defined in: [src/engine/core/Transform.ts:96](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Transform.ts#L96)

Local rotation around Z in radians (-π..π); positive is counter-clockwise on screen.

##### Returns

`number`

#### Set Signature

```ts
set rotation2D(angle): void;
```

Defined in: [src/engine/core/Transform.ts:97](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Transform.ts#L97)

##### Parameters

###### angle

`number`

##### Returns

`void`

***

### scale

#### Get Signature

```ts
get scale(): Vector3;
```

Defined in: [src/engine/core/Transform.ts:64](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Transform.ts#L64)

Local scale (live view).

##### Returns

[`Vector3`](API-Class-Vector3)

#### Set Signature

```ts
set scale(v): void;
```

Defined in: [src/engine/core/Transform.ts:65](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Transform.ts#L65)

##### Parameters

###### v

[`Vec3Input`](API-Type-Vec3Input)

##### Returns

`void`

***

### worldPosition

#### Get Signature

```ts
get worldPosition(): Vector3;
```

Defined in: [src/engine/core/Transform.ts:100](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Transform.ts#L100)

World-space position. Returns a copy; assigning moves the node.

##### Returns

[`Vector3`](API-Class-Vector3)

#### Set Signature

```ts
set worldPosition(v): void;
```

Defined in: [src/engine/core/Transform.ts:104](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Transform.ts#L104)

##### Parameters

###### v

[`Vec3Input`](API-Type-Vec3Input)

##### Returns

`void`

***

### worldRotation

#### Get Signature

```ts
get worldRotation(): Quaternion;
```

Defined in: [src/engine/core/Transform.ts:137](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Transform.ts#L137)

World-space rotation. Returns a copy; assigning turns the node.

##### Returns

[`Quaternion`](API-Class-Quaternion)

#### Set Signature

```ts
set worldRotation(q): void;
```

Defined in: [src/engine/core/Transform.ts:141](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Transform.ts#L141)

##### Parameters

###### q

[`Quaternion`](API-Class-Quaternion)

##### Returns

`void`

***

### worldRotation2D

#### Get Signature

```ts
get worldRotation2D(): number;
```

Defined in: [src/engine/core/Transform.ts:120](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Transform.ts#L120)

World-space rotation around Z in radians (2D), as the node's 2D frame reads it (ADR 0301): a mirrored node
carries its mirror on x, so a node scaled (-1, 1) and turned θ reads θ (not θ + π). Assigning turns the node
and keeps its mirroring.

##### Returns

`number`

#### Set Signature

```ts
set worldRotation2D(angle): void;
```

Defined in: [src/engine/core/Transform.ts:123](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Transform.ts#L123)

##### Parameters

###### angle

`number`

##### Returns

`void`

***

### worldScale

#### Get Signature

```ts
get worldScale(): Vector3;
```

Defined in: [src/engine/core/Transform.ts:154](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Transform.ts#L154)

World-space scale (lossy, from matrix column lengths).

##### Returns

[`Vector3`](API-Class-Vector3)

## Methods

### inverseTransformDirection()

```ts
inverseTransformDirection(direction, out?): Vector3;
```

Defined in: [src/engine/core/Transform.ts:200](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Transform.ts#L200)

A world-space direction, in the node's local space. `out` as `transformPoint`'s.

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

Defined in: [src/engine/core/Transform.ts:195](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Transform.ts#L195)

A world-space point, in the node's local space. `out` as `transformPoint`'s.

#### Parameters

##### point

[`Vec3Input`](API-Type-Vec3Input)

##### out?

[`Vector3`](API-Class-Vector3)

#### Returns

[`Vector3`](API-Class-Vector3)

***

### rotate()

```ts
rotate(rotation, space?): void;
```

Defined in: [src/engine/core/Transform.ts:83](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Transform.ts#L83)

Turn by `rotation`, about the parent's axes (`rotation = q · rotation`, default) or the node's own
(`"self"`: `rotation = rotation · q`). Named after Unity ECS's `LocalTransform.Rotate`.

#### Parameters

##### rotation

[`Quaternion`](API-Class-Quaternion)

##### space?

`"parent"` \| `"self"` = `"parent"`

#### Returns

`void`

***

### rotate2D()

```ts
rotate2D(angle): void;
```

Defined in: [src/engine/core/Transform.ts:166](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Transform.ts#L166)

Rotate around Z by `angle` radians.

#### Parameters

##### angle

`number`

#### Returns

`void`

***

### rotateX()

```ts
rotateX(angle, space?): void;
```

Defined in: [src/engine/core/Transform.ts:89](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Transform.ts#L89)

Turn `angle` radians about the X axis (the parent's, or the node's own with `"self"`); positive pitches down.

#### Parameters

##### angle

`number`

##### space?

`"parent"` \| `"self"` = `"parent"`

#### Returns

`void`

***

### rotateY()

```ts
rotateY(angle, space?): void;
```

Defined in: [src/engine/core/Transform.ts:91](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Transform.ts#L91)

Turn `angle` radians about the Y axis (the parent's, or the node's own with `"self"`); positive yaws right.

#### Parameters

##### angle

`number`

##### space?

`"parent"` \| `"self"` = `"parent"`

#### Returns

`void`

***

### rotateZ()

```ts
rotateZ(angle, space?): void;
```

Defined in: [src/engine/core/Transform.ts:93](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Transform.ts#L93)

Turn `angle` radians about the Z axis (the parent's, or the node's own with `"self"`).

#### Parameters

##### angle

`number`

##### space?

`"parent"` \| `"self"` = `"parent"`

#### Returns

`void`

***

### transformDirection()

```ts
transformDirection(direction, out?): Vector3;
```

Defined in: [src/engine/core/Transform.ts:190](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Transform.ts#L190)

A direction in the node's local space, in world space: rotation and scale, no translation (Unity's `TransformVector`). `out` as `transformPoint`'s.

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

Defined in: [src/engine/core/Transform.ts:185](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Transform.ts#L185)

A point in the node's local space, in world space, where the node is now (as Unity's `Transform.TransformPoint`,
ADR 0822). With `out`, that vector is filled and returned and nothing is made: `out` may be `point`, or a live
vector such as a line's point, which then moves.

#### Parameters

##### point

[`Vec3Input`](API-Type-Vec3Input)

##### out?

[`Vector3`](API-Class-Vector3)

#### Returns

[`Vector3`](API-Class-Vector3)

***

### translate()

```ts
translate(delta, space?): void;
```

Defined in: [src/engine/core/Transform.ts:160](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Transform.ts#L160)

Move by `delta`, in local (parent) space by default or world space.

#### Parameters

##### delta

[`Vec3Like`](API-Interface-Vec3Like)

##### space?

`"local"` \| `"world"` = `"local"`

#### Returns

`void`
