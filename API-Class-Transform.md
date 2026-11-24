# Class: Transform

Defined in: [src/engine/scene/Transform.ts:23](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/Transform.ts#L23)

A node's position, rotation and scale (ADR 0008, 0010, 0163).

`position`, `rotation` (a quaternion) and `scale` are **local** (relative to the parent), as the fields
of Unity ECS's `LocalTransform`, and are live views (ADR 0019): `transform.position.x += 1` moves the
node. Use `.clone()` to keep a snapshot. Turn with `rotate`, `rotateX/Y/Z` rather than by editing
Euler angles. World space: `localToWorld` (as Unity ECS's `LocalToWorld`), `worldPosition`,
`worldRotation`, `worldRotation2D` and `worldScale`.

Transform data lives in the World's typed arrays; this class is a facade over it.

## Accessors

### eulerAngles

#### Get Signature

```ts
get eulerAngles(): Vector3;
```

Defined in: [src/engine/scene/Transform.ts:72](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/Transform.ts#L72)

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

Defined in: [src/engine/scene/Transform.ts:73](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/Transform.ts#L73)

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

Defined in: [src/engine/scene/Transform.ts:174](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/Transform.ts#L174)

A snapshot of the node's local-to-world matrix (as Unity ECS's `LocalToWorld`): `value`, `position`,
`rotation`, `right`, `up`, `forward`, and `transformPoint` / `inverseTransformPoint` to convert
points between this node's space and world space.

##### Returns

[`LocalToWorld`](API-Class-LocalToWorld)

***

### node

#### Get Signature

```ts
get node(): GameObject;
```

Defined in: [src/engine/scene/Transform.ts:46](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/Transform.ts#L46)

##### Returns

[`GameObject`](API-Class-GameObject)

***

### position

#### Get Signature

```ts
get position(): Vector3;
```

Defined in: [src/engine/scene/Transform.ts:51](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/Transform.ts#L51)

Local position (live view).

##### Returns

[`Vector3`](API-Class-Vector3)

#### Set Signature

```ts
set position(v): void;
```

Defined in: [src/engine/scene/Transform.ts:52](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/Transform.ts#L52)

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

Defined in: [src/engine/scene/Transform.ts:55](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/Transform.ts#L55)

Local x/y position (live view over the same storage as `position`).

##### Returns

[`Vector2`](API-Class-Vector2)

#### Set Signature

```ts
set position2D(v): void;
```

Defined in: [src/engine/scene/Transform.ts:56](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/Transform.ts#L56)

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

Defined in: [src/engine/scene/Transform.ts:59](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/Transform.ts#L59)

Local rotation (live view).

##### Returns

[`Quaternion`](API-Class-Quaternion)

#### Set Signature

```ts
set rotation(q): void;
```

Defined in: [src/engine/scene/Transform.ts:60](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/Transform.ts#L60)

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

Defined in: [src/engine/scene/Transform.ts:95](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/Transform.ts#L95)

Local rotation around Z in radians (-π..π); positive is counter-clockwise on screen.

##### Returns

`number`

#### Set Signature

```ts
set rotation2D(angle): void;
```

Defined in: [src/engine/scene/Transform.ts:96](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/Transform.ts#L96)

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

Defined in: [src/engine/scene/Transform.ts:63](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/Transform.ts#L63)

Local scale (live view).

##### Returns

[`Vector3`](API-Class-Vector3)

#### Set Signature

```ts
set scale(v): void;
```

Defined in: [src/engine/scene/Transform.ts:64](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/Transform.ts#L64)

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

Defined in: [src/engine/scene/Transform.ts:99](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/Transform.ts#L99)

World-space position. Returns a copy; assigning moves the node.

##### Returns

[`Vector3`](API-Class-Vector3)

#### Set Signature

```ts
set worldPosition(v): void;
```

Defined in: [src/engine/scene/Transform.ts:103](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/Transform.ts#L103)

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

Defined in: [src/engine/scene/Transform.ts:136](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/Transform.ts#L136)

World-space rotation. Returns a copy; assigning turns the node.

##### Returns

[`Quaternion`](API-Class-Quaternion)

#### Set Signature

```ts
set worldRotation(q): void;
```

Defined in: [src/engine/scene/Transform.ts:140](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/Transform.ts#L140)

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

Defined in: [src/engine/scene/Transform.ts:119](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/Transform.ts#L119)

World-space rotation around Z in radians (2D), as the node's 2D frame reads it (ADR 0301): a mirrored node
carries its mirror on x, so a node scaled (-1, 1) and turned θ reads θ (not θ + π). Assigning turns the node
and keeps its mirroring.

##### Returns

`number`

#### Set Signature

```ts
set worldRotation2D(angle): void;
```

Defined in: [src/engine/scene/Transform.ts:122](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/Transform.ts#L122)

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

Defined in: [src/engine/scene/Transform.ts:153](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/Transform.ts#L153)

World-space scale (lossy, from matrix column lengths).

##### Returns

[`Vector3`](API-Class-Vector3)

## Methods

### rotate()

```ts
rotate(rotation, space?): void;
```

Defined in: [src/engine/scene/Transform.ts:82](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/Transform.ts#L82)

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

Defined in: [src/engine/scene/Transform.ts:165](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/Transform.ts#L165)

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

Defined in: [src/engine/scene/Transform.ts:88](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/Transform.ts#L88)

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

Defined in: [src/engine/scene/Transform.ts:90](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/Transform.ts#L90)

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

Defined in: [src/engine/scene/Transform.ts:92](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/Transform.ts#L92)

Turn `angle` radians about the Z axis (the parent's, or the node's own with `"self"`).

#### Parameters

##### angle

`number`

##### space?

`"parent"` \| `"self"` = `"parent"`

#### Returns

`void`

***

### translate()

```ts
translate(delta, space?): void;
```

Defined in: [src/engine/scene/Transform.ts:159](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/Transform.ts#L159)

Move by `delta`, in local (parent) space by default or world space.

#### Parameters

##### delta

[`Vec3Like`](API-Interface-Vec3Like)

##### space?

`"world"` \| `"local"` = `"local"`

#### Returns

`void`
