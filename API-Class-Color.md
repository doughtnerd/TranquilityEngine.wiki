# Class: Color

Defined in: [src/engine/core/math.ts:623](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L623)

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

Defined in: [src/engine/core/math.ts:624](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L624)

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

Defined in: [src/engine/core/math.ts:624](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L624)

***

### b

```ts
b: number = 1;
```

Defined in: [src/engine/core/math.ts:624](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L624)

***

### g

```ts
g: number = 1;
```

Defined in: [src/engine/core/math.ts:624](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L624)

***

### r

```ts
r: number = 1;
```

Defined in: [src/engine/core/math.ts:624](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L624)

## Accessors

### black

#### Get Signature

```ts
get static black(): Color;
```

Defined in: [src/engine/core/math.ts:627](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L627)

##### Returns

`Color`

***

### white

#### Get Signature

```ts
get static white(): Color;
```

Defined in: [src/engine/core/math.ts:626](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L626)

##### Returns

`Color`

## Methods

### clone()

```ts
clone(): Color;
```

Defined in: [src/engine/core/math.ts:641](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L641)

#### Returns

`Color`

***

### toCss()

```ts
toCss(): string;
```

Defined in: [src/engine/core/math.ts:647](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L647)

#### Returns

`string`

***

### toHex()

```ts
toHex(): string;
```

Defined in: [src/engine/core/math.ts:643](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L643)

#### Returns

`string`

***

### toJSON()

```ts
toJSON(): number[];
```

Defined in: [src/engine/core/math.ts:651](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L651)

#### Returns

`number`[]

***

### from()

```ts
static from(value): Color;
```

Defined in: [src/engine/core/math.ts:633](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/math.ts#L633)

Parse hex text (`#rgb`, `#rgba`, `#rrggbb` or `#rrggbbaa`), `[r, g, b, a?]` (0..1) or a Color.
Throws for text that isn't a hex colour (such as `"red"`) rather than giving NaN components.

#### Parameters

##### value

`string` \| readonly `number`[] \| `Color`

#### Returns

`Color`
