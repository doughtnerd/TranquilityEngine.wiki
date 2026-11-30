# Class: Color

Defined in: [src/engine/core/color.ts:5](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/color.ts#L5)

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

Defined in: [src/engine/core/color.ts:6](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/color.ts#L6)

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

Defined in: [src/engine/core/color.ts:6](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/color.ts#L6)

***

### b

```ts
b: number = 1;
```

Defined in: [src/engine/core/color.ts:6](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/color.ts#L6)

***

### g

```ts
g: number = 1;
```

Defined in: [src/engine/core/color.ts:6](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/color.ts#L6)

***

### r

```ts
r: number = 1;
```

Defined in: [src/engine/core/color.ts:6](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/color.ts#L6)

## Accessors

### black

#### Get Signature

```ts
get static black(): Color;
```

Defined in: [src/engine/core/color.ts:9](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/color.ts#L9)

##### Returns

`Color`

***

### white

#### Get Signature

```ts
get static white(): Color;
```

Defined in: [src/engine/core/color.ts:8](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/color.ts#L8)

##### Returns

`Color`

## Methods

### clone()

```ts
clone(): Color;
```

Defined in: [src/engine/core/color.ts:23](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/color.ts#L23)

#### Returns

`Color`

***

### toCss()

```ts
toCss(): string;
```

Defined in: [src/engine/core/color.ts:29](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/color.ts#L29)

#### Returns

`string`

***

### toHex()

```ts
toHex(): string;
```

Defined in: [src/engine/core/color.ts:25](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/color.ts#L25)

#### Returns

`string`

***

### toJSON()

```ts
toJSON(): number[];
```

Defined in: [src/engine/core/color.ts:33](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/color.ts#L33)

#### Returns

`number`[]

***

### from()

```ts
static from(value): Color;
```

Defined in: [src/engine/core/color.ts:15](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/color.ts#L15)

Parse hex text (`#rgb`, `#rgba`, `#rrggbb` or `#rrggbbaa`), `[r, g, b, a?]` (0..1) or a Color.
Throws for text that isn't a hex colour (such as `"red"`) rather than giving NaN components.

#### Parameters

##### value

`string` \| readonly `number`[] \| `Color`

#### Returns

`Color`
