# Class: Vector3

Defined in: [src/engine/core/math.ts:142](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L142)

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

Defined in: [src/engine/core/math.ts:147](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L147)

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

Defined in: [src/engine/core/math.ts:205](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L205)

##### Returns

`number`

***

### x

#### Get Signature

```ts
get x(): number;
```

Defined in: [src/engine/core/math.ts:177](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L177)

##### Returns

`number`

#### Set Signature

```ts
set x(value): void;
```

Defined in: [src/engine/core/math.ts:178](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L178)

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

Defined in: [src/engine/core/math.ts:179](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L179)

##### Returns

`number`

#### Set Signature

```ts
set y(value): void;
```

Defined in: [src/engine/core/math.ts:180](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L180)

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

Defined in: [src/engine/core/math.ts:181](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L181)

##### Returns

`number`

#### Set Signature

```ts
set z(value): void;
```

Defined in: [src/engine/core/math.ts:182](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L182)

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

Defined in: [src/engine/core/math.ts:175](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L175)

##### Returns

`Vector3`

***

### down

#### Get Signature

```ts
get static down(): Vector3;
```

Defined in: [src/engine/core/math.ts:170](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L170)

##### Returns

`Vector3`

***

### forward

#### Get Signature

```ts
get static forward(): Vector3;
```

Defined in: [src/engine/core/math.ts:174](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L174)

+Z: where an unrotated node, and a camera, faces (Unity's coordinates, ADR 0164).

##### Returns

`Vector3`

***

### left

#### Get Signature

```ts
get static left(): Vector3;
```

Defined in: [src/engine/core/math.ts:171](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L171)

##### Returns

`Vector3`

***

### one

#### Get Signature

```ts
get static one(): Vector3;
```

Defined in: [src/engine/core/math.ts:168](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L168)

##### Returns

`Vector3`

***

### right

#### Get Signature

```ts
get static right(): Vector3;
```

Defined in: [src/engine/core/math.ts:172](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L172)

##### Returns

`Vector3`

***

### up

#### Get Signature

```ts
get static up(): Vector3;
```

Defined in: [src/engine/core/math.ts:169](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L169)

##### Returns

`Vector3`

***

### zero

#### Get Signature

```ts
get static zero(): Vector3;
```

Defined in: [src/engine/core/math.ts:167](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L167)

##### Returns

`Vector3`

## Methods

### add()

```ts
add(v): this;
```

Defined in: [src/engine/core/math.ts:198](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L198)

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

Defined in: [src/engine/core/math.ts:202](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L202)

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

Defined in: [src/engine/core/math.ts:197](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L197)

#### Returns

`Vector3`

***

### copy()

```ts
copy(v): this;
```

Defined in: [src/engine/core/math.ts:192](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L192)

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

Defined in: [src/engine/core/math.ts:207](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L207)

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

Defined in: [src/engine/core/math.ts:206](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L206)

#### Returns

`this`

***

### scale()

```ts
scale(s): this;
```

Defined in: [src/engine/core/math.ts:200](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L200)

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

Defined in: [src/engine/core/math.ts:184](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L184)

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

Defined in: [src/engine/core/math.ts:199](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L199)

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

Defined in: [src/engine/core/math.ts:210](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L210)

#### Returns

\[`number`, `number`, `number`\]

***

### toJSON()

```ts
toJSON(): [number, number, number];
```

Defined in: [src/engine/core/math.ts:211](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L211)

#### Returns

\[`number`, `number`, `number`\]

***

### toString()

```ts
toString(): string;
```

Defined in: [src/engine/core/math.ts:212](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L212)

Returns a string representation of an object.

#### Returns

`string`

***

### add()

```ts
static add(a, b): Vector3;
```

Defined in: [src/engine/core/math.ts:214](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L214)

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

Defined in: [src/engine/core/math.ts:218](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L218)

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

Defined in: [src/engine/core/math.ts:221](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L221)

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

Defined in: [src/engine/core/math.ts:217](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L217)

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

Defined in: [src/engine/core/math.ts:162](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L162)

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

Defined in: [src/engine/core/math.ts:222](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L222)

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

Defined in: [src/engine/core/math.ts:216](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L216)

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

Defined in: [src/engine/core/math.ts:215](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L215)

#### Parameters

##### a

[`Vec3Like`](API-Interface-Vec3Like)

##### b

[`Vec3Like`](API-Interface-Vec3Like)

#### Returns

`Vector3`
