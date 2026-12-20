# Class: Material

Defined in: [src/engine/render/Material.ts:30](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/Material.ts#L30)

## Constructors

### Constructor

```ts
new Material(asset): Material;
```

Defined in: [src/engine/render/Material.ts:41](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/Material.ts#L41)

A new instance of a material asset ("" for the default lit material), with no values of its own.

#### Parameters

##### asset

`string`

#### Returns

`Material`

## Properties

### asset

```ts
readonly asset: string;
```

Defined in: [src/engine/render/Material.ts:32](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/Material.ts#L32)

The material asset it reads its defaults from (`asset:materials/wood.material.json`); "" is the default lit material.

***

### isInstance

```ts
readonly isInstance: boolean;
```

Defined in: [src/engine/render/Material.ts:34](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/Material.ts#L34)

False for the shared Material of an asset, true for copies.

## Methods

### clear()

```ts
clear(name): void;
```

Defined in: [src/engine/render/Material.ts:124](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/Material.ts#L124)

Go back to the asset's value for `name`.

#### Parameters

##### name

`string`

#### Returns

`void`

***

### clearAll()

```ts
clearAll(): void;
```

Defined in: [src/engine/render/Material.ts:129](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/Material.ts#L129)

Go back to the asset's values and keywords.

#### Returns

`void`

***

### clearKeyword()

```ts
clearKeyword(name): void;
```

Defined in: [src/engine/render/Material.ts:158](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/Material.ts#L158)

Go back to the asset's value for a keyword.

#### Parameters

##### name

`string`

#### Returns

`void`

***

### clone()

```ts
clone(): Material;
```

Defined in: [src/engine/render/Material.ts:78](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/Material.ts#L78)

An independent instance with the same asset, values and keywords.

#### Returns

`Material`

***

### getColor()

```ts
getColor(name): Color | undefined;
```

Defined in: [src/engine/render/Material.ts:101](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/Material.ts#L101)

The colour this Material sets for `name`, or undefined when it reads the asset's.

#### Parameters

##### name

`string`

#### Returns

[`Color`](API-Class-Color) \| `undefined`

***

### getFloat()

```ts
getFloat(name): number | undefined;
```

Defined in: [src/engine/render/Material.ts:105](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/Material.ts#L105)

#### Parameters

##### name

`string`

#### Returns

`number` \| `undefined`

***

### getKeyword()

```ts
getKeyword(name): KeywordValue | undefined;
```

Defined in: [src/engine/render/Material.ts:148](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/Material.ts#L148)

The keyword's value this Material sets, or undefined when it reads the asset's.

#### Parameters

##### name

`string`

#### Returns

`KeywordValue` \| `undefined`

***

### getTexture()

```ts
getTexture(name): string | undefined;
```

Defined in: [src/engine/render/Material.ts:113](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/Material.ts#L113)

#### Parameters

##### name

`string`

#### Returns

`string` \| `undefined`

***

### getVector()

```ts
getVector(name): 
  | readonly number[]
  | Vector3
  | Vector2
  | undefined;
```

Defined in: [src/engine/render/Material.ts:109](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/Material.ts#L109)

#### Parameters

##### name

`string`

#### Returns

  \| readonly `number`[]
  \| [`Vector3`](API-Class-Vector3)
  \| [`Vector2`](API-Class-Vector2)
  \| `undefined`

***

### hasOverride()

```ts
hasOverride(name): boolean;
```

Defined in: [src/engine/render/Material.ts:119](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/Material.ts#L119)

Whether this Material sets `name` itself.

#### Parameters

##### name

`string`

#### Returns

`boolean`

***

### isKeywordEnabled()

```ts
isKeywordEnabled(name): boolean;
```

Defined in: [src/engine/render/Material.ts:153](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/Material.ts#L153)

Whether this Material switches an on/off keyword on.

#### Parameters

##### name

`string`

#### Returns

`boolean`

***

### setColor()

```ts
setColor(name, color): void;
```

Defined in: [src/engine/render/Material.ts:85](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/Material.ts#L85)

#### Parameters

##### name

`string`

##### color

[`Color`](API-Class-Color)

#### Returns

`void`

***

### setFloat()

```ts
setFloat(name, value): void;
```

Defined in: [src/engine/render/Material.ts:88](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/Material.ts#L88)

#### Parameters

##### name

`string`

##### value

`number`

#### Returns

`void`

***

### setKeyword()

```ts
setKeyword(name, value): void;
```

Defined in: [src/engine/render/Material.ts:141](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/Material.ts#L141)

Set a keyword (ADR 0106): `true`/`false` for an on/off keyword, a value's name for an enum keyword.
Each combination is its own shader variant; mark keywords scripts switch with `"variants": "all"` so
warm-up compiles them before they're needed.

#### Parameters

##### name

`string`

##### value

`KeywordValue`

#### Returns

`void`

***

### setTexture()

```ts
setTexture(name, path): void;
```

Defined in: [src/engine/render/Material.ts:96](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/Material.ts#L96)

A texture property: an image's asset path ("" for none).

#### Parameters

##### name

`string`

##### path

`string`

#### Returns

`void`

***

### setVector()

```ts
setVector(name, value): void;
```

Defined in: [src/engine/render/Material.ts:92](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/Material.ts#L92)

A vector property: a `Vector2`, `Vector3`, or 2–4 numbers (a vector4).

#### Parameters

##### name

`string`

##### value

readonly `number`[] \| [`Vector3`](API-Class-Vector3) \| [`Vector2`](API-Class-Vector2)

#### Returns

`void`

***

### shared()

```ts
static shared(asset): Material;
```

Defined in: [src/engine/render/Material.ts:47](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/Material.ts#L47)

The shared Material of a material asset: one per asset for the Engine.

#### Parameters

##### asset

`string`

#### Returns

`Material`
