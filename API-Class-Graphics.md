# Class: Graphics

Defined in: [src/engine/render/Graphics.ts:59](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/Graphics.ts#L59)

## Constructors

### Constructor

```ts
new Graphics(): Graphics;
```

#### Returns

`Graphics`

## Properties

### clusters

```ts
static clusters: boolean = true;
```

Defined in: [src/engine/render/Graphics.ts:193](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/Graphics.ts#L193)

Whether cluster meshes draw through the GPU-culled cluster pipeline where the platform can (WebGPU; the default,
`true`), or their classic LOD levels everywhere (`false`). Read every frame: flipping it needs no tier change and no
rebuild. A debugging and benchmarking switch (ADR 0788, like Unreal's `r.Nanite 0`; the night-city bench's cluster
station draws each view with it on and off); the tier's `clusterPixelError` and `clusterMemory` are the way to tune
clusters. Not saved.

## Accessors

### autoDetected

#### Get Signature

```ts
get static autoDetected(): boolean;
```

Defined in: [src/engine/render/Graphics.ts:85](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/Graphics.ts#L85)

True when the active tier was chosen by automatic detection (ADR 0055) rather than the player or the project's default.

##### Returns

`boolean`

***

### defaultQuality

#### Get Signature

```ts
get static defaultQuality(): string;
```

Defined in: [src/engine/render/Graphics.ts:116](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/Graphics.ts#L116)

The default tier: the one used until the player picks another. The project's default for this platform (`platformDefaults`) if it sets one, else `defaultTier`.

##### Returns

`string`

***

### frameStats

#### Get Signature

```ts
get static frameStats(): FrameStats;
```

Defined in: [src/engine/render/Graphics.ts:171](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/Graphics.ts#L171)

The last frame the game's renderer drew (ADR 0780 §3.3): its own CPU time, GPU time (NaN where the GPU can't be
timed), the time since the frame before, draw calls and triangles in every pass, the internal and output sizes and
the backend. One object, refreshed in place every frame: read its fields when you need them rather than keeping
copies of it. Before anything has drawn (or in a headless game) its counts are 0 and `backend` is `"none"`. The
editor's scene view doesn't write it; with several rendering Worlds it holds the last one drawn.

##### Returns

[`FrameStats`](API-Interface-FrameStats)

***

### globalIllumination

#### Get Signature

```ts
get static globalIllumination(): boolean;
```

Defined in: [src/engine/render/Graphics.ts:235](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/Graphics.ts#L235)

Whether indirect light is traced against the global distance field where the tier has it (`globalIllumination`,
WebGPU; the default, `true`), or comes from lightmaps, probe volumes and SSGI everywhere (`false`). Like `clusters`,
a debugging and benchmarking switch (ADR 0784 §12: the night-city bench's `gi=`): it needs no tier change,
`Graphics.tier` reads `globalIllumination` and `tracedReflections` "off" while it is off, and it isn't saved.

##### Returns

`boolean`

#### Set Signature

```ts
set static globalIllumination(on): void;
```

Defined in: [src/engine/render/Graphics.ts:239](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/Graphics.ts#L239)

##### Parameters

###### on

`boolean`

##### Returns

`void`

***

### manyLights

#### Get Signature

```ts
get static manyLights(): boolean;
```

Defined in: [src/engine/render/Graphics.ts:218](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/Graphics.ts#L218)

Whether local lights are sampled per pixel with traced shadows where the tier has it (`manyLights`, WebGPU with
TAA; the default, `true`), or lit by the clustered loop with shadow maps everywhere (`false`). Like `clusters`, a
debugging and benchmarking switch (ADR 0783 §11: the night-city bench's `lights=sampled|clustered`): it needs no tier
change, `Graphics.tier` reads `manyLights` "off" while it is off, and it isn't saved.

##### Returns

`boolean`

#### Set Signature

```ts
set static manyLights(on): void;
```

Defined in: [src/engine/render/Graphics.ts:222](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/Graphics.ts#L222)

##### Parameters

###### on

`boolean`

##### Returns

`void`

***

### platform

#### Get Signature

```ts
get static platform(): Platform;
```

Defined in: [src/engine/render/Graphics.ts:121](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/Graphics.ts#L121)

Where the game runs (desktop, mobile or web), as detected when the project was configured.

##### Returns

`Platform`

***

### quality

#### Get Signature

```ts
get static quality(): string;
```

Defined in: [src/engine/render/Graphics.ts:131](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/Graphics.ts#L131)

The active tier's name. Setting it applies that tier now and saves it as the player's choice; an unknown name is
ignored with a warning. Set while a game plays, a tier with other shaders is waited for like a load (ADR 0821,
gap 17): from the next frame the Worlds shown stand still on their last picture, UI included, until the tier's
shaders are made, then play goes on. A notice for the player goes on screen the frame before the tier is set.

##### Returns

`string`

#### Set Signature

```ts
set static quality(name): void;
```

Defined in: [src/engine/render/Graphics.ts:135](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/Graphics.ts#L135)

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

Defined in: [src/engine/render/Graphics.ts:267](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/Graphics.ts#L267)

The active tier's settings (with `virtualShadows`, `manyLights`, `globalIllumination` and `tracedReflections` off
while their switches are).

##### Returns

`Readonly`\<[`QualityTier`](API-Interface-QualityTier)\>

***

### tiers

#### Get Signature

```ts
get static tiers(): readonly string[];
```

Defined in: [src/engine/render/Graphics.ts:111](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/Graphics.ts#L111)

The tiers' names, lowest first.

##### Returns

readonly `string`[]

***

### tracedReflections

#### Get Signature

```ts
get static tracedReflections(): boolean;
```

Defined in: [src/engine/render/Graphics.ts:252](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/Graphics.ts#L252)

Whether reflections are traced against the distance field where the tier has them (`tracedReflections`, WebGPU with
`globalIllumination` on; the default, `true`), or come from SSR and reflection probes (`false`). Like
`globalIllumination`, a debugging and benchmarking switch (ADR 0784 §12: the night-city bench's `reflections=`): it
needs no tier change, `Graphics.tier` reads `tracedReflections` "off" while it is off, and it isn't saved.

##### Returns

`boolean`

#### Set Signature

```ts
set static tracedReflections(on): void;
```

Defined in: [src/engine/render/Graphics.ts:256](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/Graphics.ts#L256)

##### Parameters

###### on

`boolean`

##### Returns

`void`

***

### upscaling

#### Get Signature

```ts
get static upscaling(): UpscaleMode | null;
```

Defined in: [src/engine/render/Graphics.ts:148](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/Graphics.ts#L148)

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

Defined in: [src/engine/render/Graphics.ts:152](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/Graphics.ts#L152)

##### Parameters

###### mode

[`UpscaleMode`](API-Type-UpscaleMode) \| `null`

##### Returns

`void`

***

### virtualShadows

#### Get Signature

```ts
get static virtualShadows(): boolean;
```

Defined in: [src/engine/render/Graphics.ts:201](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/Graphics.ts#L201)

Whether the sun and the shadowed local lights cast through virtual shadow maps where the tier has them
(`virtualShadows`, WebGPU; the default, `true`), or through cascades and shadow maps everywhere (`false`). Like
`clusters`, a debugging and benchmarking switch (ADR 0782 §10: the night-city bench's `shadows=vsm|cascades`): it
needs no tier change, `Graphics.tier` reads `virtualShadows` false while it is off, and it isn't saved.

##### Returns

`boolean`

#### Set Signature

```ts
set static virtualShadows(on): void;
```

Defined in: [src/engine/render/Graphics.ts:205](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/Graphics.ts#L205)

##### Parameters

###### on

`boolean`

##### Returns

`void`

## Methods

### detectQuality()

```ts
static detectQuality(): string;
```

Defined in: [src/engine/render/Graphics.ts:94](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/Graphics.ts#L94)

The tier the machine's GPU suggests (ADR 0055), among the project's tiers: a guess from the
GPU's name, cores and memory, where "the default" is this platform's default tier. It doesn't
apply it; set `Graphics.quality` to use it.

#### Returns

`string`
