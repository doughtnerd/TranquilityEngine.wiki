# Class: Vector2

Defined in: [src/engine/core/vector.ts:41](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/vector.ts#L41)

## Implements

- [`Vec2Like`](API-Interface-Vec2Like)

## Constructors

### Constructor

```ts
new Vector2(x?, y?): Vector2;
```

Defined in: [src/engine/core/vector.ts:46](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/vector.ts#L46)

#### Parameters

##### x?

`number` = `0`

##### y?

`number` = `0`

#### Returns

`Vector2`

## Accessors

### length

#### Get Signature

```ts
get length(): number;
```

Defined in: [src/engine/core/vector.ts:95](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/vector.ts#L95)

##### Returns

`number`

***

### x

#### Get Signature

```ts
get x(): number;
```

Defined in: [src/engine/core/vector.ts:73](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/vector.ts#L73)

##### Returns

`number`

#### Set Signature

```ts
set x(value): void;
```

Defined in: [src/engine/core/vector.ts:74](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/vector.ts#L74)

##### Parameters

###### value

`number`

##### Returns

`void`

#### Implementation of

[`Vec2Like`](API-Interface-Vec2Like).[`x`](API-Interface-Vec2Like#x)

***

### y

#### Get Signature

```ts
get y(): number;
```

Defined in: [src/engine/core/vector.ts:75](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/vector.ts#L75)

##### Returns

`number`

#### Set Signature

```ts
set y(value): void;
```

Defined in: [src/engine/core/vector.ts:76](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/vector.ts#L76)

##### Parameters

###### value

`number`

##### Returns

`void`

#### Implementation of

[`Vec2Like`](API-Interface-Vec2Like).[`y`](API-Interface-Vec2Like#y)

***

### down

#### Get Signature

```ts
get static down(): Vector2;
```

Defined in: [src/engine/core/vector.ts:69](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/vector.ts#L69)

##### Returns

`Vector2`

***

### left

#### Get Signature

```ts
get static left(): Vector2;
```

Defined in: [src/engine/core/vector.ts:70](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/vector.ts#L70)

##### Returns

`Vector2`

***

### one

#### Get Signature

```ts
get static one(): Vector2;
```

Defined in: [src/engine/core/vector.ts:67](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/vector.ts#L67)

##### Returns

`Vector2`

***

### right

#### Get Signature

```ts
get static right(): Vector2;
```

Defined in: [src/engine/core/vector.ts:71](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/vector.ts#L71)

##### Returns

`Vector2`

***

### up

#### Get Signature

```ts
get static up(): Vector2;
```

Defined in: [src/engine/core/vector.ts:68](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/vector.ts#L68)

##### Returns

`Vector2`

***

### zero

#### Get Signature

```ts
get static zero(): Vector2;
```

Defined in: [src/engine/core/vector.ts:66](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/vector.ts#L66)

##### Returns

`Vector2`

## Methods

### add()

```ts
add(v): this;
```

Defined in: [src/engine/core/vector.ts:91](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/vector.ts#L91)

#### Parameters

##### v

[`Vec2Like`](API-Interface-Vec2Like)

#### Returns

`this`

***

### addScaled()

```ts
addScaled(v, s): this;
```

Defined in: [src/engine/core/vector.ts:94](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/vector.ts#L94)

#### Parameters

##### v

[`Vec2Like`](API-Interface-Vec2Like)

##### s

`number`

#### Returns

`this`

***

### clone()

```ts
clone(): Vector2;
```

Defined in: [src/engine/core/vector.ts:90](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/vector.ts#L90)

#### Returns

`Vector2`

***

### copy()

```ts
copy(v): this;
```

Defined in: [src/engine/core/vector.ts:85](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/vector.ts#L85)

#### Parameters

##### v

[`Vec2Input`](API-Type-Vec2Input)

#### Returns

`this`

***

### equals()

```ts
equals(v, epsilon?): boolean;
```

Defined in: [src/engine/core/vector.ts:97](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/vector.ts#L97)

#### Parameters

##### v

[`Vec2Like`](API-Interface-Vec2Like)

##### epsilon?

`number` = `1e-6`

#### Returns

`boolean`

***

### normalize()

```ts
normalize(): this;
```

Defined in: [src/engine/core/vector.ts:96](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/vector.ts#L96)

#### Returns

`this`

***

### scale()

```ts
scale(s): this;
```

Defined in: [src/engine/core/vector.ts:93](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/vector.ts#L93)

#### Parameters

##### s

`number`

#### Returns

`this`

***

### set()

```ts
set(x, y): this;
```

Defined in: [src/engine/core/vector.ts:78](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/vector.ts#L78)

#### Parameters

##### x

`number`

##### y

`number`

#### Returns

`this`

***

### sub()

```ts
sub(v): this;
```

Defined in: [src/engine/core/vector.ts:92](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/vector.ts#L92)

#### Parameters

##### v

[`Vec2Like`](API-Interface-Vec2Like)

#### Returns

`this`

***

### toArray()

```ts
toArray(): [number, number];
```

Defined in: [src/engine/core/vector.ts:100](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/vector.ts#L100)

#### Returns

\[`number`, `number`\]

***

### toJSON()

```ts
toJSON(): [number, number];
```

Defined in: [src/engine/core/vector.ts:101](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/vector.ts#L101)

#### Returns

\[`number`, `number`\]

***

### toString()

```ts
toString(): string;
```

Defined in: [src/engine/core/vector.ts:102](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/vector.ts#L102)

Returns a string representation of an object.

#### Returns

`string`

***

### add()

```ts
static add(a, b): Vector2;
```

Defined in: [src/engine/core/vector.ts:104](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/vector.ts#L104)

#### Parameters

##### a

[`Vec2Like`](API-Interface-Vec2Like)

##### b

[`Vec2Like`](API-Interface-Vec2Like)

#### Returns

`Vector2`

***

### distance()

```ts
static distance(a, b): number;
```

Defined in: [src/engine/core/vector.ts:108](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/vector.ts#L108)

#### Parameters

##### a

[`Vec2Like`](API-Interface-Vec2Like)

##### b

[`Vec2Like`](API-Interface-Vec2Like)

#### Returns

`number`

***

### dot()

```ts
static dot(a, b): number;
```

Defined in: [src/engine/core/vector.ts:107](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/vector.ts#L107)

#### Parameters

##### a

[`Vec2Like`](API-Interface-Vec2Like)

##### b

[`Vec2Like`](API-Interface-Vec2Like)

#### Returns

`number`

***

### from()

```ts
static from(v): Vector2;
```

Defined in: [src/engine/core/vector.ts:61](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/vector.ts#L61)

#### Parameters

##### v

[`Vec2Input`](API-Type-Vec2Input)

#### Returns

`Vector2`

***

### lerp()

```ts
static lerp(
   a, 
   b, 
   t
): Vector2;
```

Defined in: [src/engine/core/vector.ts:109](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/vector.ts#L109)

#### Parameters

##### a

[`Vec2Like`](API-Interface-Vec2Like)

##### b

[`Vec2Like`](API-Interface-Vec2Like)

##### t

`number`

#### Returns

`Vector2`

***

### scale()

```ts
static scale(a, s): Vector2;
```

Defined in: [src/engine/core/vector.ts:106](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/vector.ts#L106)

#### Parameters

##### a

[`Vec2Like`](API-Interface-Vec2Like)

##### s

`number`

#### Returns

`Vector2`

***

### sub()

```ts
static sub(a, b): Vector2;
```

Defined in: [src/engine/core/vector.ts:105](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/vector.ts#L105)

#### Parameters

##### a

[`Vec2Like`](API-Interface-Vec2Like)

##### b

[`Vec2Like`](API-Interface-Vec2Like)

#### Returns

`Vector2`
