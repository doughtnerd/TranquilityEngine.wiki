# Class: Color

Defined in: [src/engine/core/math.ts:621](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L621)

RGBA color with components in 0..1.

## Constructors

### Constructor

```ts
new Color(
   r?, 
   g?, 
   b?, 
   a?
): Color;
```

Defined in: [src/engine/core/math.ts:622](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L622)

#### Parameters

##### r?

`number` = `1`

##### g?

`number` = `1`

##### b?

`number` = `1`

##### a?

`number` = `1`

#### Returns

`Color`

## Properties

### a

```ts
a: number = 1;
```

Defined in: [src/engine/core/math.ts:622](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L622)

***

### b

```ts
b: number = 1;
```

Defined in: [src/engine/core/math.ts:622](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L622)

***

### g

```ts
g: number = 1;
```

Defined in: [src/engine/core/math.ts:622](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L622)

***

### r

```ts
r: number = 1;
```

Defined in: [src/engine/core/math.ts:622](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L622)

## Accessors

### black

#### Get Signature

```ts
get static black(): Color;
```

Defined in: [src/engine/core/math.ts:625](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L625)

##### Returns

`Color`

***

### white

#### Get Signature

```ts
get static white(): Color;
```

Defined in: [src/engine/core/math.ts:624](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L624)

##### Returns

`Color`

## Methods

### clone()

```ts
clone(): Color;
```

Defined in: [src/engine/core/math.ts:638](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L638)

#### Returns

`Color`

***

### toCss()

```ts
toCss(): string;
```

Defined in: [src/engine/core/math.ts:645](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L645)

#### Returns

`string`

***

### toHex()

```ts
toHex(): string;
```

Defined in: [src/engine/core/math.ts:640](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L640)

#### Returns

`string`

***

### toJSON()

```ts
toJSON(): number[];
```

Defined in: [src/engine/core/math.ts:649](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L649)

#### Returns

`number`[]

***

### from()

```ts
static from(value): Color;
```

Defined in: [src/engine/core/math.ts:628](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L628)

Parse `#rgb`, `#rrggbb`, `#rrggbbaa`, `[r, g, b, a?]` (0..1) or a Color.

#### Parameters

##### value

`string` \| readonly `number`[] \| `Color`

#### Returns

`Color`
