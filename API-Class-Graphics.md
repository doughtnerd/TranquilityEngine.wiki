# Class: Graphics

Defined in: [src/engine/render/Graphics.ts:31](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/Graphics.ts#L31)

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

Defined in: [src/engine/render/Graphics.ts:57](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/Graphics.ts#L57)

True when the active tier was chosen by automatic detection (ADR 0055) rather than the player or the project's default.

##### Returns

`boolean`

***

### defaultQuality

#### Get Signature

```ts
get static defaultQuality(): string;
```

Defined in: [src/engine/render/Graphics.ts:88](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/Graphics.ts#L88)

The default tier: the one used until the player picks another. The project's default for this platform (`platformDefaults`) if it sets one, else `defaultTier`.

##### Returns

`string`

***

### frameStats

#### Get Signature

```ts
get static frameStats(): FrameStats;
```

Defined in: [src/engine/render/Graphics.ts:138](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/Graphics.ts#L138)

The last frame the game's renderer drew (ADR 0780 §3.3): its own CPU time, GPU time (NaN where the GPU can't be
timed), the time since the frame before, draw calls and triangles in every pass, the internal and output sizes and
the backend. One object, refreshed in place every frame: read its fields when you need them rather than keeping
copies of it. Before anything has drawn (or in a headless game) its counts are 0 and `backend` is `"none"`. The
editor's scene view doesn't write it; with several rendering Worlds it holds the last one drawn.

##### Returns

[`FrameStats`](API-Interface-FrameStats)

***

### platform

#### Get Signature

```ts
get static platform(): Platform;
```

Defined in: [src/engine/render/Graphics.ts:93](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/Graphics.ts#L93)

Where the game runs (desktop, mobile or web), as detected when the project was configured.

##### Returns

`Platform`

***

### quality

#### Get Signature

```ts
get static quality(): string;
```

Defined in: [src/engine/render/Graphics.ts:98](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/Graphics.ts#L98)

The active tier's name. Setting it applies that tier now and saves it as the player's choice; an unknown name is ignored with a warning.

##### Returns

`string`

#### Set Signature

```ts
set static quality(name): void;
```

Defined in: [src/engine/render/Graphics.ts:102](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/Graphics.ts#L102)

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

Defined in: [src/engine/render/Graphics.ts:161](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/Graphics.ts#L161)

The active tier's settings.

##### Returns

`Readonly`\<[`QualityTier`](API-Interface-QualityTier)\>

***

### tiers

#### Get Signature

```ts
get static tiers(): readonly string[];
```

Defined in: [src/engine/render/Graphics.ts:83](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/Graphics.ts#L83)

The tiers' names, lowest first.

##### Returns

readonly `string`[]

***

### upscaling

#### Get Signature

```ts
get static upscaling(): UpscaleMode | null;
```

Defined in: [src/engine/render/Graphics.ts:115](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/Graphics.ts#L115)

The player's upscaling choice (ADR 0780 §1.7), over the active tier's `upscaling`: `"nativeAA"` draws every pixel,
`"quality"`, `"balanced"`, `"performance"` and `"ultraPerformance"` draw the 3D scene at 1/1.5, 1/1.7, 1/2 and 1/3
of each axis and upscale it (FSR 2's modes, under the names games show in their options menus). Null, the default,
follows the tier. It applies where the tier anti-aliases with `"taa"`. Setting it applies at once and saves the
choice, as `quality` does; an unknown mode is ignored with a warning.

##### Returns

[`UpscaleMode`](API-Type-UpscaleMode) \| `null`

#### Set Signature

```ts
set static upscaling(mode): void;
```

Defined in: [src/engine/render/Graphics.ts:119](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/Graphics.ts#L119)

##### Parameters

###### mode

[`UpscaleMode`](API-Type-UpscaleMode) \| `null`

##### Returns

`void`

## Methods

### detectQuality()

```ts
static detectQuality(): string;
```

Defined in: [src/engine/render/Graphics.ts:66](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/Graphics.ts#L66)

The tier the machine's GPU suggests (ADR 0055), among the project's tiers: a guess from the
GPU's name, cores and memory, where "the default" is this platform's default tier. It doesn't
apply it; set `Graphics.quality` to use it.

#### Returns

`string`
