# Class: Vector2

Defined in: [src/engine/core/math.ts:69](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L69)

## Implements

- [`Vec2Like`](API-Interface-Vec2Like)

## Constructors

### Constructor

```ts
new Vector2(x?, y?): Vector2;
```

Defined in: [src/engine/core/math.ts:74](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L74)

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

Defined in: [src/engine/core/math.ts:123](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L123)

##### Returns

`number`

***

### x

#### Get Signature

```ts
get x(): number;
```

Defined in: [src/engine/core/math.ts:101](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L101)

##### Returns

`number`

#### Set Signature

```ts
set x(value): void;
```

Defined in: [src/engine/core/math.ts:102](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L102)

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

Defined in: [src/engine/core/math.ts:103](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L103)

##### Returns

`number`

#### Set Signature

```ts
set y(value): void;
```

Defined in: [src/engine/core/math.ts:104](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L104)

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

Defined in: [src/engine/core/math.ts:97](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L97)

##### Returns

`Vector2`

***

### left

#### Get Signature

```ts
get static left(): Vector2;
```

Defined in: [src/engine/core/math.ts:98](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L98)

##### Returns

`Vector2`

***

### one

#### Get Signature

```ts
get static one(): Vector2;
```

Defined in: [src/engine/core/math.ts:95](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L95)

##### Returns

`Vector2`

***

### right

#### Get Signature

```ts
get static right(): Vector2;
```

Defined in: [src/engine/core/math.ts:99](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L99)

##### Returns

`Vector2`

***

### up

#### Get Signature

```ts
get static up(): Vector2;
```

Defined in: [src/engine/core/math.ts:96](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L96)

##### Returns

`Vector2`

***

### zero

#### Get Signature

```ts
get static zero(): Vector2;
```

Defined in: [src/engine/core/math.ts:94](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L94)

##### Returns

`Vector2`

## Methods

### add()

```ts
add(v): this;
```

Defined in: [src/engine/core/math.ts:119](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L119)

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

Defined in: [src/engine/core/math.ts:122](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L122)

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

Defined in: [src/engine/core/math.ts:118](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L118)

#### Returns

`Vector2`

***

### copy()

```ts
copy(v): this;
```

Defined in: [src/engine/core/math.ts:113](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L113)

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

Defined in: [src/engine/core/math.ts:125](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L125)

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

Defined in: [src/engine/core/math.ts:124](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L124)

#### Returns

`this`

***

### scale()

```ts
scale(s): this;
```

Defined in: [src/engine/core/math.ts:121](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L121)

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

Defined in: [src/engine/core/math.ts:106](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L106)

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

Defined in: [src/engine/core/math.ts:120](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L120)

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

Defined in: [src/engine/core/math.ts:128](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L128)

#### Returns

\[`number`, `number`\]

***

### toJSON()

```ts
toJSON(): [number, number];
```

Defined in: [src/engine/core/math.ts:129](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L129)

#### Returns

\[`number`, `number`\]

***

### toString()

```ts
toString(): string;
```

Defined in: [src/engine/core/math.ts:130](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L130)

Returns a string representation of an object.

#### Returns

`string`

***

### add()

```ts
static add(a, b): Vector2;
```

Defined in: [src/engine/core/math.ts:132](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L132)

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

Defined in: [src/engine/core/math.ts:136](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L136)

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

Defined in: [src/engine/core/math.ts:135](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L135)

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

Defined in: [src/engine/core/math.ts:89](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L89)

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

Defined in: [src/engine/core/math.ts:137](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L137)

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

Defined in: [src/engine/core/math.ts:134](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L134)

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

Defined in: [src/engine/core/math.ts:133](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L133)

#### Parameters

##### a

[`Vec2Like`](API-Interface-Vec2Like)

##### b

[`Vec2Like`](API-Interface-Vec2Like)

#### Returns

`Vector2`
