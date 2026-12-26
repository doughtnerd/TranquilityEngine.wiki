# Class: Graphics

Defined in: [src/engine/render/Graphics.ts:61](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/Graphics.ts#L61)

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

Defined in: [src/engine/render/Graphics.ts:207](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/Graphics.ts#L207)

Whether cluster meshes draw through the GPU-culled cluster pipeline where the platform can (WebGPU; the default,
`true`), or their classic LOD levels everywhere (`false`). Read every frame: flipping it needs no tier change and no
rebuild. A debugging and benchmarking switch (ADR 0788, like Unreal's `r.Nanite 0`; the night-city bench's cluster
station draws each view with it on and off); the tier's `clusterPixelError` and `clusterMemory` are the way to tune
clusters. Not saved.

***

### renderCore

```ts
readonly static renderCore: RenderCoreSwitches = renderCoreSwitches;
```

Defined in: [src/engine/render/Graphics.ts:219](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/Graphics.ts#L219)

**`Experimental`**

Which parts of a frame the Rust render core does in place of this renderer, during the core's proof stage (ADR 0827,
ADR 0829): `extraction` (the per-pass instance lists), `casterFeed` (the virtual shadow maps' caster table) and
`cascades` (the main light's shadow cascades); `frame` (a game World's whole frame, drawn by the core alone) and,
with `frame` on, `worker` (that frame runs in a web worker). All `false` by default, and then the engine behaves
exactly as before and never loads the core. A debugging and benchmarking switch like `clusters`: read every frame
(`cascades` also when a World's renderer is created; `frame` and `worker` only then), not saved, not part of a tier.

 It may change or go without a deprecation period; it is removed when the core is the only renderer.

## Accessors

### autoDetected

#### Get Signature

```ts
get static autoDetected(): boolean;
```

Defined in: [src/engine/render/Graphics.ts:87](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/Graphics.ts#L87)

True when the active tier was chosen by automatic detection (ADR 0055) rather than the player or the project's default.

##### Returns

`boolean`

***

### defaultQuality

#### Get Signature

```ts
get static defaultQuality(): string;
```

Defined in: [src/engine/render/Graphics.ts:118](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/Graphics.ts#L118)

The default tier: the one used until the player picks another. The project's default for this platform (`platformDefaults`) if it sets one, else `defaultTier`.

##### Returns

`string`

***

### deviceState

#### Get Signature

```ts
get static deviceState(): "ready" | "lost" | "unavailable";
```

Defined in: [src/engine/render/Graphics.ts:185](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/Graphics.ts#L185)

Whether the game's graphics device is there (ADR 0833): `"ready"`; `"lost"` while the engine gets another (the
browser took it away: a driver update, the GPU process restarted), which usually comes back within seconds and
needs nothing of the game; `"unavailable"` when none came back, and nothing will be drawn until the page reloads:
show your own message (in HTML, since the canvas keeps its last picture), save, and offer a reload. Read it in a
behaviour's `update` or a system, like `quality`; there is no event. It is the game's surface's device, never an
editor preview's, and `"ready"` before anything has drawn.

##### Returns

`"ready"` \| `"lost"` \| `"unavailable"`

***

### frameStats

#### Get Signature

```ts
get static frameStats(): FrameStats;
```

Defined in: [src/engine/render/Graphics.ts:173](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/Graphics.ts#L173)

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

Defined in: [src/engine/render/Graphics.ts:261](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/Graphics.ts#L261)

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

Defined in: [src/engine/render/Graphics.ts:265](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/Graphics.ts#L265)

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

Defined in: [src/engine/render/Graphics.ts:244](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/Graphics.ts#L244)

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

Defined in: [src/engine/render/Graphics.ts:248](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/Graphics.ts#L248)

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

Defined in: [src/engine/render/Graphics.ts:123](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/Graphics.ts#L123)

Where the game runs (desktop, mobile or web), as detected when the project was configured.

##### Returns

`Platform`

***

### quality

#### Get Signature

```ts
get static quality(): string;
```

Defined in: [src/engine/render/Graphics.ts:133](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/Graphics.ts#L133)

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

Defined in: [src/engine/render/Graphics.ts:137](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/Graphics.ts#L137)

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

Defined in: [src/engine/render/Graphics.ts:293](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/Graphics.ts#L293)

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

Defined in: [src/engine/render/Graphics.ts:113](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/Graphics.ts#L113)

The tiers' names, lowest first.

##### Returns

readonly `string`[]

***

### tracedReflections

#### Get Signature

```ts
get static tracedReflections(): boolean;
```

Defined in: [src/engine/render/Graphics.ts:278](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/Graphics.ts#L278)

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

Defined in: [src/engine/render/Graphics.ts:282](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/Graphics.ts#L282)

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

Defined in: [src/engine/render/Graphics.ts:150](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/Graphics.ts#L150)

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

Defined in: [src/engine/render/Graphics.ts:154](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/Graphics.ts#L154)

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

Defined in: [src/engine/render/Graphics.ts:227](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/Graphics.ts#L227)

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

Defined in: [src/engine/render/Graphics.ts:231](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/Graphics.ts#L231)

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

Defined in: [src/engine/render/Graphics.ts:96](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/Graphics.ts#L96)

The tier the machine's GPU suggests (ADR 0055), among the project's tiers: a guess from the
GPU's name, cores and memory, where "the default" is this platform's default tier. It doesn't
apply it; set `Graphics.quality` to use it.

#### Returns

`string`
