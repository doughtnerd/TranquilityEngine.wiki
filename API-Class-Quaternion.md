# Class: Quaternion

Defined in: [src/engine/core/quaternion.ts:31](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/quaternion.ts#L31)

A rotation, stored as a unit quaternion `(x, y, z, w)`: the data a Transform holds, as Unity ECS's
`LocalTransform.Rotation` (ADR 0163). Euler angles (radians, as Unity.Mathematics, ADR 0164) only build or
describe one. Coordinates are Unity's: left-handed, +Y up, +Z forward; positive turns follow the left hand
(yaw turns right, pitch looks down).
Static builders return new quaternions; instance methods named as verbs change this one.

## Constructors

### Constructor

```ts
new Quaternion(
   x?, 
   y?, 
   z?, 
   w?
): Quaternion;
```

Defined in: [src/engine/core/quaternion.ts:36](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/quaternion.ts#L36)

#### Parameters

##### x?

`number` = `0`

##### y?

`number` = `0`

##### z?

`number` = `0`

##### w?

`number` = `1`

#### Returns

`Quaternion`

## Accessors

### angle2D

#### Get Signature

```ts
get angle2D(): number;
```

Defined in: [src/engine/core/quaternion.ts:273](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/quaternion.ts#L273)

Rotation around Z in radians (-π..π), assuming a 2D (Z-only) rotation.

##### Returns

`number`

***

### eulerAngles

#### Get Signature

```ts
get eulerAngles(): Vector3;
```

Defined in: [src/engine/core/quaternion.ts:263](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/quaternion.ts#L263)

Euler angles in radians, order `"ZXY"`, each in [0, 2π). Returns a new Vector3; assigning sets the
rotation from them.

##### Returns

[`Vector3`](API-Class-Vector3)

#### Set Signature

```ts
set eulerAngles(v): void;
```

Defined in: [src/engine/core/quaternion.ts:267](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/quaternion.ts#L267)

##### Parameters

###### v

[`Vec3Input`](API-Type-Vec3Input)

##### Returns

`void`

***

### w

#### Get Signature

```ts
get w(): number;
```

Defined in: [src/engine/core/quaternion.ts:200](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/quaternion.ts#L200)

##### Returns

`number`

#### Set Signature

```ts
set w(v): void;
```

Defined in: [src/engine/core/quaternion.ts:201](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/quaternion.ts#L201)

##### Parameters

###### v

`number`

##### Returns

`void`

***

### x

#### Get Signature

```ts
get x(): number;
```

Defined in: [src/engine/core/quaternion.ts:194](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/quaternion.ts#L194)

##### Returns

`number`

#### Set Signature

```ts
set x(v): void;
```

Defined in: [src/engine/core/quaternion.ts:195](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/quaternion.ts#L195)

##### Parameters

###### v

`number`

##### Returns

`void`

***

### y

#### Get Signature

```ts
get y(): number;
```

Defined in: [src/engine/core/quaternion.ts:196](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/quaternion.ts#L196)

##### Returns

`number`

#### Set Signature

```ts
set y(v): void;
```

Defined in: [src/engine/core/quaternion.ts:197](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/quaternion.ts#L197)

##### Parameters

###### v

`number`

##### Returns

`void`

***

### z

#### Get Signature

```ts
get z(): number;
```

Defined in: [src/engine/core/quaternion.ts:198](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/quaternion.ts#L198)

##### Returns

`number`

#### Set Signature

```ts
set z(v): void;
```

Defined in: [src/engine/core/quaternion.ts:199](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/quaternion.ts#L199)

##### Parameters

###### v

`number`

##### Returns

`void`

***

### identity

#### Get Signature

```ts
get static identity(): Quaternion;
```

Defined in: [src/engine/core/quaternion.ts:51](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/quaternion.ts#L51)

##### Returns

`Quaternion`

## Methods

### clone()

```ts
clone(): Quaternion;
```

Defined in: [src/engine/core/quaternion.ts:211](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/quaternion.ts#L211)

#### Returns

`Quaternion`

***

### copy()

```ts
copy(q): this;
```

Defined in: [src/engine/core/quaternion.ts:210](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/quaternion.ts#L210)

#### Parameters

##### q

`QuatLike`

#### Returns

`this`

***

### equals()

```ts
equals(q, epsilon?): boolean;
```

Defined in: [src/engine/core/quaternion.ts:313](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/quaternion.ts#L313)

True when both describe the same rotation within `epsilon` (q and -q are the same rotation).

#### Parameters

##### q

`QuatLike`

##### epsilon?

`number` = `1e-6`

#### Returns

`boolean`

***

### invert()

```ts
invert(): this;
```

Defined in: [src/engine/core/quaternion.ts:303](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/quaternion.ts#L303)

Invert this unit quaternion in place.

#### Returns

`this`

***

### multiply()

```ts
multiply(q): this;
```

Defined in: [src/engine/core/quaternion.ts:279](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/quaternion.ts#L279)

`this = this · q`: turn by `q` about this rotation's own axes.

#### Parameters

##### q

`QuatLike`

#### Returns

`this`

***

### normalize()

```ts
normalize(): this;
```

Defined in: [src/engine/core/quaternion.ts:307](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/quaternion.ts#L307)

#### Returns

`this`

***

### premultiply()

```ts
premultiply(q): this;
```

Defined in: [src/engine/core/quaternion.ts:291](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/quaternion.ts#L291)

`this = q · this`: turn by `q` about the parent's (fixed) axes.

#### Parameters

##### q

`QuatLike`

#### Returns

`this`

***

### set()

```ts
set(
   x, 
   y, 
   z, 
   w
): this;
```

Defined in: [src/engine/core/quaternion.ts:203](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/quaternion.ts#L203)

#### Parameters

##### x

`number`

##### y

`number`

##### z

`number`

##### w

`number`

#### Returns

`this`

***

### setFromEuler()

```ts
setFromEuler(
   x, 
   y, 
   z, 
   order?
): this;
```

Defined in: [src/engine/core/quaternion.ts:214](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/quaternion.ts#L214)

Set from Euler angles in radians, applied in `order` (default `"ZXY"`, see [Quaternion.euler](#euler)).

#### Parameters

##### x

`number`

##### y

`number`

##### z

`number`

##### order?

[`RotationOrder`](API-Type-RotationOrder) = `"ZXY"`

#### Returns

`this`

***

### toArray()

```ts
toArray(): [number, number, number, number];
```

Defined in: [src/engine/core/quaternion.ts:317](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/quaternion.ts#L317)

#### Returns

\[`number`, `number`, `number`, `number`\]

***

### toEuler()

```ts
toEuler(order?): Vector3;
```

Defined in: [src/engine/core/quaternion.ts:235](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/quaternion.ts#L235)

Euler angles in radians that rebuild this rotation in `order` (default `"ZXY"`). The middle axis of the
order (X for `"ZXY"`) is in -π/2..π/2, the others in -π..π. Returns a new Vector3.

#### Parameters

##### order?

[`RotationOrder`](API-Type-RotationOrder) = `"ZXY"`

#### Returns

[`Vector3`](API-Class-Vector3)

***

### toJSON()

```ts
toJSON(): [number, number, number, number];
```

Defined in: [src/engine/core/quaternion.ts:320](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/quaternion.ts#L320)

`[x, y, z, w]`: scene files store rotations as quaternions (ADR 0163).

#### Returns

\[`number`, `number`, `number`, `number`\]

***

### toString()

```ts
toString(): string;
```

Defined in: [src/engine/core/quaternion.ts:324](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/quaternion.ts#L324)

#### Returns

`string`

***

### angle()

```ts
static angle(a, b): number;
```

Defined in: [src/engine/core/quaternion.ts:161](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/quaternion.ts#L161)

The angle in radians between two rotations (0..π).

#### Parameters

##### a

`QuatLike`

##### b

`QuatLike`

#### Returns

`number`

***

### axisAngle()

```ts
static axisAngle(axis, angle): Quaternion;
```

Defined in: [src/engine/core/quaternion.ts:97](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/quaternion.ts#L97)

A turn of `angle` radians about `axis` (normalized here; a zero axis gives the identity).

#### Parameters

##### axis

[`Vec3Input`](API-Type-Vec3Input)

##### angle

`number`

#### Returns

`Quaternion`

***

### dot()

```ts
static dot(a, b): number;
```

Defined in: [src/engine/core/quaternion.ts:156](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/quaternion.ts#L156)

Dot product of two quaternions (1 or -1: the same rotation).

#### Parameters

##### a

`QuatLike`

##### b

`QuatLike`

#### Returns

`number`

***

### euler()

#### Call Signature

```ts
static euler(
   x, 
   y, 
   z, 
   order?
): Quaternion;
```

Defined in: [src/engine/core/quaternion.ts:71](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/quaternion.ts#L71)

From Euler angles in radians, applied in `order` (default `"ZXY"`: roll about Z, then pitch about X,
then yaw about Y, as Unity's `quaternion.Euler` and `Quaternion.Euler`). Takes three numbers or a vector.

##### Parameters

###### x

`number`

###### y

`number`

###### z

`number`

###### order?

[`RotationOrder`](API-Type-RotationOrder)

##### Returns

`Quaternion`

#### Call Signature

```ts
static euler(angles, order?): Quaternion;
```

Defined in: [src/engine/core/quaternion.ts:72](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/quaternion.ts#L72)

From Euler angles in radians, applied in `order` (default `"ZXY"`: roll about Z, then pitch about X,
then yaw about Y, as Unity's `quaternion.Euler` and `Quaternion.Euler`). Takes three numbers or a vector.

##### Parameters

###### angles

[`Vec3Input`](API-Type-Vec3Input)

###### order?

[`RotationOrder`](API-Type-RotationOrder)

##### Returns

`Quaternion`

***

### from()

```ts
static from(value, order?): Quaternion;
```

Defined in: [src/engine/core/quaternion.ts:57](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/quaternion.ts#L57)

A quaternion from `[x, y, z, w]` (a raw quaternion, as scene files store rotations), Euler radians
`[x, y, z]` (in `order`), or another Quaternion (copied).

#### Parameters

##### value

readonly `number`[] \| `Quaternion` \| `QuatLike`

##### order?

[`RotationOrder`](API-Type-RotationOrder) = `"ZXY"`

#### Returns

`Quaternion`

***

### fromAngle2D()

```ts
static fromAngle2D(angle): Quaternion;
```

Defined in: [src/engine/core/quaternion.ts:92](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/quaternion.ts#L92)

Rotation of `angle` radians around the Z axis (the 2D rotation axis).

#### Parameters

##### angle

`number`

#### Returns

`Quaternion`

***

### fromEuler()

```ts
static fromEuler(
   x, 
   y, 
   z, 
   order?
): Quaternion;
```

Defined in: [src/engine/core/quaternion.ts:80](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/quaternion.ts#L80)

Same as [Quaternion.euler](#euler) with three numbers (default order `"ZXY"`).

#### Parameters

##### x

`number`

##### y

`number`

##### z

`number`

##### order?

[`RotationOrder`](API-Type-RotationOrder) = `"ZXY"`

#### Returns

`Quaternion`

***

### inverse()

```ts
static inverse(q): Quaternion;
```

Defined in: [src/engine/core/quaternion.ts:151](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/quaternion.ts#L151)

The inverse rotation of a unit quaternion (a new Quaternion).

#### Parameters

##### q

`QuatLike`

#### Returns

`Quaternion`

***

### lookRotation()

```ts
static lookRotation(forward, up?): Quaternion;
```

Defined in: [src/engine/core/quaternion.ts:110](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/quaternion.ts#L110)

The rotation that points a node's forward (+Z, where cameras look) along `forward`, with its up (+Y)
as close to `up` as it can be. Both need not be unit length; they must not be parallel or zero
(see [Quaternion.lookRotationSafe](#lookrotationsafe)).

#### Parameters

##### forward

[`Vec3Input`](API-Type-Vec3Input)

##### up?

[`Vec3Input`](API-Type-Vec3Input) = `...`

#### Returns

`Quaternion`

***

### lookRotationSafe()

```ts
static lookRotationSafe(forward, up?): Quaternion;
```

Defined in: [src/engine/core/quaternion.ts:130](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/quaternion.ts#L130)

As [Quaternion.lookRotation](#lookrotation), but safe for any input: a zero `forward` gives the identity, and
a `forward` parallel to `up` picks another up.

#### Parameters

##### forward

[`Vec3Input`](API-Type-Vec3Input)

##### up?

[`Vec3Input`](API-Type-Vec3Input) = `...`

#### Returns

`Quaternion`

***

### mul()

```ts
static mul(a, b): Quaternion;
```

Defined in: [src/engine/core/quaternion.ts:146](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/quaternion.ts#L146)

`a · b`: the rotation `b` followed by `a` (a new Quaternion).

#### Parameters

##### a

`QuatLike`

##### b

`QuatLike`

#### Returns

`Quaternion`

***

### nlerp()

```ts
static nlerp(
   a, 
   b, 
   t
): Quaternion;
```

Defined in: [src/engine/core/quaternion.ts:173](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/quaternion.ts#L173)

Normalized linear interpolation (the shorter way round), cheaper than `slerp`.

#### Parameters

##### a

`QuatLike`

##### b

`QuatLike`

##### t

`number`

#### Returns

`Quaternion`

***

### rotate()

```ts
static rotate(q, v): Vector3;
```

Defined in: [src/engine/core/quaternion.ts:167](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/quaternion.ts#L167)

`v` turned by `q` (a new Vector3).

#### Parameters

##### q

`QuatLike`

##### v

[`Vec3Input`](API-Type-Vec3Input)

#### Returns

[`Vector3`](API-Class-Vector3)

***

### rotateX()

```ts
static rotateX(angle): Quaternion;
```

Defined in: [src/engine/core/quaternion.ts:85](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/quaternion.ts#L85)

A turn of `angle` radians about the X axis (positive pitches forward down).

#### Parameters

##### angle

`number`

#### Returns

`Quaternion`

***

### rotateY()

```ts
static rotateY(angle): Quaternion;
```

Defined in: [src/engine/core/quaternion.ts:87](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/quaternion.ts#L87)

A turn of `angle` radians about the Y axis (positive yaws right).

#### Parameters

##### angle

`number`

#### Returns

`Quaternion`

***

### rotateZ()

```ts
static rotateZ(angle): Quaternion;
```

Defined in: [src/engine/core/quaternion.ts:89](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/quaternion.ts#L89)

A turn of `angle` radians about the Z axis (positive is counter-clockwise on screen).

#### Parameters

##### angle

`number`

#### Returns

`Quaternion`

***

### slerp()

```ts
static slerp(
   a, 
   b, 
   t
): Quaternion;
```

Defined in: [src/engine/core/quaternion.ts:184](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/quaternion.ts#L184)

Spherical interpolation (the shorter way round) from `a` (t = 0) to `b` (t = 1).

#### Parameters

##### a

`QuatLike`

##### b

`QuatLike`

##### t

`number`

#### Returns

`Quaternion`
