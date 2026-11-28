# Class: Vector3

Defined in: [src/engine/core/math.ts:144](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L144)

## Implements

- [`Vec3Like`](API-Interface-Vec3Like)

## Constructors

### Constructor

```ts
new Vector3(
   x?, 
   y?, 
   z?
): Vector3;
```

Defined in: [src/engine/core/math.ts:149](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L149)

#### Parameters

##### x?

`number` = `0`

##### y?

`number` = `0`

##### z?

`number` = `0`

#### Returns

`Vector3`

## Accessors

### length

#### Get Signature

```ts
get length(): number;
```

Defined in: [src/engine/core/math.ts:207](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L207)

##### Returns

`number`

***

### x

#### Get Signature

```ts
get x(): number;
```

Defined in: [src/engine/core/math.ts:179](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L179)

##### Returns

`number`

#### Set Signature

```ts
set x(value): void;
```

Defined in: [src/engine/core/math.ts:180](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L180)

##### Parameters

###### value

`number`

##### Returns

`void`

#### Implementation of

[`Vec3Like`](API-Interface-Vec3Like).[`x`](API-Interface-Vec3Like#x)

***

### y

#### Get Signature

```ts
get y(): number;
```

Defined in: [src/engine/core/math.ts:181](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L181)

##### Returns

`number`

#### Set Signature

```ts
set y(value): void;
```

Defined in: [src/engine/core/math.ts:182](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L182)

##### Parameters

###### value

`number`

##### Returns

`void`

#### Implementation of

[`Vec3Like`](API-Interface-Vec3Like).[`y`](API-Interface-Vec3Like#y)

***

### z

#### Get Signature

```ts
get z(): number;
```

Defined in: [src/engine/core/math.ts:183](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L183)

##### Returns

`number`

#### Set Signature

```ts
set z(value): void;
```

Defined in: [src/engine/core/math.ts:184](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L184)

##### Parameters

###### value

`number`

##### Returns

`void`

#### Implementation of

[`Vec3Like`](API-Interface-Vec3Like).[`z`](API-Interface-Vec3Like#z)

***

### back

#### Get Signature

```ts
get static back(): Vector3;
```

Defined in: [src/engine/core/math.ts:177](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L177)

##### Returns

`Vector3`

***

### down

#### Get Signature

```ts
get static down(): Vector3;
```

Defined in: [src/engine/core/math.ts:172](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L172)

##### Returns

`Vector3`

***

### forward

#### Get Signature

```ts
get static forward(): Vector3;
```

Defined in: [src/engine/core/math.ts:176](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L176)

+Z: where an unrotated node, and a camera, faces (Unity's coordinates, ADR 0164).

##### Returns

`Vector3`

***

### left

#### Get Signature

```ts
get static left(): Vector3;
```

Defined in: [src/engine/core/math.ts:173](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L173)

##### Returns

`Vector3`

***

### one

#### Get Signature

```ts
get static one(): Vector3;
```

Defined in: [src/engine/core/math.ts:170](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L170)

##### Returns

`Vector3`

***

### right

#### Get Signature

```ts
get static right(): Vector3;
```

Defined in: [src/engine/core/math.ts:174](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L174)

##### Returns

`Vector3`

***

### up

#### Get Signature

```ts
get static up(): Vector3;
```

Defined in: [src/engine/core/math.ts:171](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L171)

##### Returns

`Vector3`

***

### zero

#### Get Signature

```ts
get static zero(): Vector3;
```

Defined in: [src/engine/core/math.ts:169](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L169)

##### Returns

`Vector3`

## Methods

### add()

```ts
add(v): this;
```

Defined in: [src/engine/core/math.ts:200](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L200)

#### Parameters

##### v

[`Vec3Like`](API-Interface-Vec3Like)

#### Returns

`this`

***

### addScaled()

```ts
addScaled(v, s): this;
```

Defined in: [src/engine/core/math.ts:204](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L204)

Adds `v * s`. `v` may be any object with numeric x/y/z (a data component view, for example).

#### Parameters

##### v

`Partial`\<[`Vec3Like`](API-Interface-Vec3Like)\>

##### s

`number`

#### Returns

`this`

***

### clone()

```ts
clone(): Vector3;
```

Defined in: [src/engine/core/math.ts:199](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L199)

#### Returns

`Vector3`

***

### copy()

```ts
copy(v): this;
```

Defined in: [src/engine/core/math.ts:194](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L194)

#### Parameters

##### v

[`Vec3Input`](API-Type-Vec3Input)

#### Returns

`this`

***

### equals()

```ts
equals(v, epsilon?): boolean;
```

Defined in: [src/engine/core/math.ts:209](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L209)

#### Parameters

##### v

[`Vec3Like`](API-Interface-Vec3Like)

##### epsilon?

`number` = `1e-6`

#### Returns

`boolean`

***

### normalize()

```ts
normalize(): this;
```

Defined in: [src/engine/core/math.ts:208](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L208)

#### Returns

`this`

***

### scale()

```ts
scale(s): this;
```

Defined in: [src/engine/core/math.ts:202](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L202)

#### Parameters

##### s

`number`

#### Returns

`this`

***

### set()

```ts
set(
   x, 
   y, 
   z
): this;
```

Defined in: [src/engine/core/math.ts:186](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L186)

#### Parameters

##### x

`number`

##### y

`number`

##### z

`number`

#### Returns

`this`

***

### sub()

```ts
sub(v): this;
```

Defined in: [src/engine/core/math.ts:201](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L201)

#### Parameters

##### v

[`Vec3Like`](API-Interface-Vec3Like)

#### Returns

`this`

***

### toArray()

```ts
toArray(): [number, number, number];
```

Defined in: [src/engine/core/math.ts:212](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L212)

#### Returns

\[`number`, `number`, `number`\]

***

### toJSON()

```ts
toJSON(): [number, number, number];
```

Defined in: [src/engine/core/math.ts:213](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L213)

#### Returns

\[`number`, `number`, `number`\]

***

### toString()

```ts
toString(): string;
```

Defined in: [src/engine/core/math.ts:214](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L214)

Returns a string representation of an object.

#### Returns

`string`

***

### add()

```ts
static add(a, b): Vector3;
```

Defined in: [src/engine/core/math.ts:216](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L216)

#### Parameters

##### a

[`Vec3Like`](API-Interface-Vec3Like)

##### b

[`Vec3Like`](API-Interface-Vec3Like)

#### Returns

`Vector3`

***

### cross()

```ts
static cross(a, b): Vector3;
```

Defined in: [src/engine/core/math.ts:220](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L220)

#### Parameters

##### a

[`Vec3Like`](API-Interface-Vec3Like)

##### b

[`Vec3Like`](API-Interface-Vec3Like)

#### Returns

`Vector3`

***

### distance()

```ts
static distance(a, b): number;
```

Defined in: [src/engine/core/math.ts:223](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L223)

#### Parameters

##### a

[`Vec3Like`](API-Interface-Vec3Like)

##### b

[`Vec3Like`](API-Interface-Vec3Like)

#### Returns

`number`

***

### dot()

```ts
static dot(a, b): number;
```

Defined in: [src/engine/core/math.ts:219](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L219)

#### Parameters

##### a

[`Vec3Like`](API-Interface-Vec3Like)

##### b

[`Vec3Like`](API-Interface-Vec3Like)

#### Returns

`number`

***

### from()

```ts
static from(v): Vector3;
```

Defined in: [src/engine/core/math.ts:164](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L164)

#### Parameters

##### v

[`Vec3Input`](API-Type-Vec3Input)

#### Returns

`Vector3`

***

### lerp()

```ts
static lerp(
   a, 
   b, 
   t
): Vector3;
```

Defined in: [src/engine/core/math.ts:224](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L224)

#### Parameters

##### a

[`Vec3Like`](API-Interface-Vec3Like)

##### b

[`Vec3Like`](API-Interface-Vec3Like)

##### t

`number`

#### Returns

`Vector3`

***

### scale()

```ts
static scale(a, s): Vector3;
```

Defined in: [src/engine/core/math.ts:218](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L218)

#### Parameters

##### a

[`Vec3Like`](API-Interface-Vec3Like)

##### s

`number`

#### Returns

`Vector3`

***

### sub()

```ts
static sub(a, b): Vector3;
```

Defined in: [src/engine/core/math.ts:217](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L217)

#### Parameters

##### a

[`Vec3Like`](API-Interface-Vec3Like)

##### b

[`Vec3Like`](API-Interface-Vec3Like)

#### Returns

`Vector3`
