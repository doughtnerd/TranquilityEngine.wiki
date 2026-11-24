# Class: Graphics

Defined in: [src/engine/render/Graphics.ts:23](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/Graphics.ts#L23)

## Constructors

### Constructor

```ts
new Graphics(): Graphics;
```

#### Returns

`Graphics`

## Accessors

### autoDetected

#### Get Signature

```ts
get static autoDetected(): boolean;
```

Defined in: [src/engine/render/Graphics.ts:41](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/Graphics.ts#L41)

True when the active tier was chosen by automatic detection (ADR 0055) rather than the player or the project's default.

##### Returns

`boolean`

***

### defaultQuality

#### Get Signature

```ts
get static defaultQuality(): string;
```

Defined in: [src/engine/render/Graphics.ts:72](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/Graphics.ts#L72)

The default tier: the one used until the player picks another. The project's default for this platform (`platformDefaults`) if it sets one, else `defaultTier`.

##### Returns

`string`

***

### platform

#### Get Signature

```ts
get static platform(): Platform;
```

Defined in: [src/engine/render/Graphics.ts:77](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/Graphics.ts#L77)

Where the game runs (desktop, mobile or web), as detected when the project was configured.

##### Returns

`Platform`

***

### quality

#### Get Signature

```ts
get static quality(): string;
```

Defined in: [src/engine/render/Graphics.ts:82](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/Graphics.ts#L82)

The active tier's name. Setting it applies that tier now and saves it as the player's choice; an unknown name is ignored with a warning.

##### Returns

`string`

#### Set Signature

```ts
set static quality(name): void;
```

Defined in: [src/engine/render/Graphics.ts:86](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/Graphics.ts#L86)

##### Parameters

###### name

`string`

##### Returns

`void`

***

### tier

#### Get Signature

```ts
get static tier(): Readonly<QualityTier>;
```

Defined in: [src/engine/render/Graphics.ts:93](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/Graphics.ts#L93)

The active tier's settings.

##### Returns

`Readonly`\<[`QualityTier`](API-Interface-QualityTier)\>

***

### tiers

#### Get Signature

```ts
get static tiers(): readonly string[];
```

Defined in: [src/engine/render/Graphics.ts:67](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/Graphics.ts#L67)

The tiers' names, lowest first.

##### Returns

readonly `string`[]

## Methods

### detectQuality()

```ts
static detectQuality(): string;
```

Defined in: [src/engine/render/Graphics.ts:50](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/Graphics.ts#L50)

The tier the machine's GPU suggests (ADR 0055), among the project's tiers: a guess from the
GPU's name, cores and memory, where "the default" is this platform's default tier. It doesn't
apply it; set `Graphics.quality` to use it.

#### Returns

`string`
