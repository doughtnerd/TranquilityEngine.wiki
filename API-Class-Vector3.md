# Class: Vector3

Defined in: [src/engine/core/vector.ts:114](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/vector.ts#L114)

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

Defined in: [src/engine/core/vector.ts:119](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/vector.ts#L119)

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

Defined in: [src/engine/core/vector.ts:177](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/vector.ts#L177)

##### Returns

`number`

***

### x

#### Get Signature

```ts
get x(): number;
```

Defined in: [src/engine/core/vector.ts:149](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/vector.ts#L149)

##### Returns

`number`

#### Set Signature

```ts
set x(value): void;
```

Defined in: [src/engine/core/vector.ts:150](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/vector.ts#L150)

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

Defined in: [src/engine/core/vector.ts:151](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/vector.ts#L151)

##### Returns

`number`

#### Set Signature

```ts
set y(value): void;
```

Defined in: [src/engine/core/vector.ts:152](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/vector.ts#L152)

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

Defined in: [src/engine/core/vector.ts:153](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/vector.ts#L153)

##### Returns

`number`

#### Set Signature

```ts
set z(value): void;
```

Defined in: [src/engine/core/vector.ts:154](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/vector.ts#L154)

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

Defined in: [src/engine/core/vector.ts:147](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/vector.ts#L147)

##### Returns

`Vector3`

***

### down

#### Get Signature

```ts
get static down(): Vector3;
```

Defined in: [src/engine/core/vector.ts:142](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/vector.ts#L142)

##### Returns

`Vector3`

***

### forward

#### Get Signature

```ts
get static forward(): Vector3;
```

Defined in: [src/engine/core/vector.ts:146](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/vector.ts#L146)

+Z: where an unrotated node, and a camera, faces (Unity's coordinates, ADR 0164).

##### Returns

`Vector3`

***

### left

#### Get Signature

```ts
get static left(): Vector3;
```

Defined in: [src/engine/core/vector.ts:143](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/vector.ts#L143)

##### Returns

`Vector3`

***

### one

#### Get Signature

```ts
get static one(): Vector3;
```

Defined in: [src/engine/core/vector.ts:140](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/vector.ts#L140)

##### Returns

`Vector3`

***

### right

#### Get Signature

```ts
get static right(): Vector3;
```

Defined in: [src/engine/core/vector.ts:144](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/vector.ts#L144)

##### Returns

`Vector3`

***

### up

#### Get Signature

```ts
get static up(): Vector3;
```

Defined in: [src/engine/core/vector.ts:141](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/vector.ts#L141)

##### Returns

`Vector3`

***

### zero

#### Get Signature

```ts
get static zero(): Vector3;
```

Defined in: [src/engine/core/vector.ts:139](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/vector.ts#L139)

##### Returns

`Vector3`

## Methods

### add()

```ts
add(v): this;
```

Defined in: [src/engine/core/vector.ts:170](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/vector.ts#L170)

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

Defined in: [src/engine/core/vector.ts:174](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/vector.ts#L174)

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

Defined in: [src/engine/core/vector.ts:169](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/vector.ts#L169)

#### Returns

`Vector3`

***

### copy()

```ts
copy(v): this;
```

Defined in: [src/engine/core/vector.ts:164](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/vector.ts#L164)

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

Defined in: [src/engine/core/vector.ts:179](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/vector.ts#L179)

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

Defined in: [src/engine/core/vector.ts:178](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/vector.ts#L178)

#### Returns

`this`

***

### scale()

```ts
scale(s): this;
```

Defined in: [src/engine/core/vector.ts:172](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/vector.ts#L172)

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

Defined in: [src/engine/core/vector.ts:156](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/vector.ts#L156)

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

Defined in: [src/engine/core/vector.ts:171](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/vector.ts#L171)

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

Defined in: [src/engine/core/vector.ts:182](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/vector.ts#L182)

#### Returns

\[`number`, `number`, `number`\]

***

### toJSON()

```ts
toJSON(): [number, number, number];
```

Defined in: [src/engine/core/vector.ts:183](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/vector.ts#L183)

#### Returns

\[`number`, `number`, `number`\]

***

### toString()

```ts
toString(): string;
```

Defined in: [src/engine/core/vector.ts:184](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/vector.ts#L184)

Returns a string representation of an object.

#### Returns

`string`

***

### add()

```ts
static add(a, b): Vector3;
```

Defined in: [src/engine/core/vector.ts:186](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/vector.ts#L186)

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

Defined in: [src/engine/core/vector.ts:190](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/vector.ts#L190)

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

Defined in: [src/engine/core/vector.ts:193](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/vector.ts#L193)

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

Defined in: [src/engine/core/vector.ts:189](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/vector.ts#L189)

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

Defined in: [src/engine/core/vector.ts:134](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/vector.ts#L134)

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

Defined in: [src/engine/core/vector.ts:194](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/vector.ts#L194)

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

Defined in: [src/engine/core/vector.ts:188](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/vector.ts#L188)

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

Defined in: [src/engine/core/vector.ts:187](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/vector.ts#L187)

#### Parameters

##### a

[`Vec3Like`](API-Interface-Vec3Like)

##### b

[`Vec3Like`](API-Interface-Vec3Like)

#### Returns

`Vector3`
