# Interface: WaterEventSurface

Defined in: [src/engine/core/waterEvents.ts:12](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/waterEvents.ts#L12)

The water surface an event happened on: a `WaterSurface` (merged in by the water domain).

## Extends

- [`WaterSurface`](API-Class-WaterSurface)

## Properties

### contactFoam

```ts
contactFoam: number = 0.4;
```

Defined in: [src/engine/render/water/WaterSurface.ts:123](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/water/WaterSurface.ts#L123)

Foam where things not in the shore map (hulls, moving bodies) meet the water, within this many metres of the
scene's depth (ADR 0663 §2; 0: none). Medium and high water quality only.

#### Inherited from

[`WaterSurface`](API-Class-WaterSurface).[`contactFoam`](API-Class-WaterSurface#contactfoam)

***

### deepColor

```ts
deepColor: Color;
```

Defined in: [src/engine/render/water/WaterSurface.ts:66](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/water/WaterSurface.ts#L66)

Colour looking straight down into the water and in troughs.

#### Inherited from

[`WaterSurface`](API-Class-WaterSurface).[`deepColor`](API-Class-WaterSurface#deepcolor)

***

### depthMap

```ts
depthMap: string = "";
```

Defined in: [src/engine/render/water/WaterSurface.ts:97](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/water/WaterSurface.ts#L97)

The baked shore map (ADR 0663 §2, asset kind "waterDepth"): the depth to the ground and the distance to the shore
over the surface, and the wall points waves throw spray off. It makes waves shoal and break into surf, lays foam
along shores and makes wake ripples bounce off walls. Made by the inspector's "Bake shoreline"; empty: open water.

#### Inherited from

[`WaterSurface`](API-Class-WaterSurface).[`depthMap`](API-Class-WaterSurface#depthmap)

***

### farWakes

```ts
farWakes: boolean = true;
```

Defined in: [src/engine/render/water/WaterSurface.ts:91](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/water/WaterSurface.ts#L91)

Draw wakes beyond the field as trails along their sterns' paths (ADR 0459's far LOD; how many: the water quality's
`farWakes`). Off, wakes end at the field's edge. The World's first enabled surface decides it, as with `interaction`.

#### Inherited from

[`WaterSurface`](API-Class-WaterSurface).[`farWakes`](API-Class-WaterSurface#farwakes)

***

### foamAmount

```ts
foamAmount: number = 0.5;
```

Defined in: [src/engine/render/water/WaterSurface.ts:71](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/water/WaterSurface.ts#L71)

0 (none) to 1: how readily foam forms where crests fold.

#### Inherited from

[`WaterSurface`](API-Class-WaterSurface).[`foamAmount`](API-Class-WaterSurface#foamamount)

***

### foamColor

```ts
foamColor: Color;
```

Defined in: [src/engine/render/water/WaterSurface.ts:69](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/water/WaterSurface.ts#L69)

#### Inherited from

[`WaterSurface`](API-Class-WaterSurface).[`foamColor`](API-Class-WaterSurface#foamcolor)

***

### impactEffect

```ts
impactEffect: string = "";
```

Defined in: [src/engine/render/water/WaterSurface.ts:127](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/water/WaterSurface.ts#L127)

The particle effect played where waves strike a wall or a hull (ADR 0663 §3); empty: the engine's own spray.

#### Inherited from

[`WaterSurface`](API-Class-WaterSurface).[`impactEffect`](API-Class-WaterSurface#impacteffect)

***

### interaction

```ts
interaction: WaterInteraction = "auto";
```

Defined in: [src/engine/render/water/WaterSurface.ts:86](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/water/WaterSurface.ts#L86)

How much the water reacts to what is in it (ADR 0663 §4): the wake field around the camera that `WaterWake` hulls
and moving bodies press into, splash and impact spray, and contact foam. "auto" follows the graphics tier's water
quality; "low", "medium" and "high" fix it; "off" turns them all off. The World's first enabled surface decides it
for every surface. Shoaling and shore foam from `depthMap` don't follow it: buoyancy mustn't change with settings.
(Replaces ADR 0459's `wakeMode`; older scenes load "off" as "off" and its other values as "auto".)

#### Inherited from

[`WaterSurface`](API-Class-WaterSurface).[`interaction`](API-Class-WaterSurface#interaction)

***

### normalDetail

```ts
normalDetail: number = 0.5;
```

Defined in: [src/engine/render/water/WaterSurface.ts:73](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/water/WaterSurface.ts#L73)

Strength of the scrolling ripple normals on top of the waves (0 = none).

#### Inherited from

[`WaterSurface`](API-Class-WaterSurface).[`normalDetail`](API-Class-WaterSurface#normaldetail)

***

### opacity

```ts
opacity: number = 1;
```

Defined in: [src/engine/render/water/WaterSurface.ts:76](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/water/WaterSurface.ts#L76)

Below 1 the surface is drawn transparent.

#### Inherited from

[`WaterSurface`](API-Class-WaterSurface).[`opacity`](API-Class-WaterSurface#opacity)

***

### reflectivity

```ts
reflectivity: number = 0.5;
```

Defined in: [src/engine/render/water/WaterSurface.ts:78](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/water/WaterSurface.ts#L78)

Strength of the Fresnel reflection of the environment (0–1).

#### Inherited from

[`WaterSurface`](API-Class-WaterSurface).[`reflectivity`](API-Class-WaterSurface#reflectivity)

***

### resolution

```ts
resolution: number = 128;
```

Defined in: [src/engine/render/water/WaterSurface.ts:60](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/water/WaterSurface.ts#L60)

Vertices per side (2–1024). Quality tiers with the "low" shader level use half.

#### Inherited from

[`WaterSurface`](API-Class-WaterSurface).[`resolution`](API-Class-WaterSurface#resolution)

***

### roughness

```ts
roughness: number = 0.08;
```

Defined in: [src/engine/render/water/WaterSurface.ts:74](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/water/WaterSurface.ts#L74)

#### Inherited from

[`WaterSurface`](API-Class-WaterSurface).[`roughness`](API-Class-WaterSurface#roughness)

***

### shallowColor

```ts
shallowColor: Color;
```

Defined in: [src/engine/render/water/WaterSurface.ts:68](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/water/WaterSurface.ts#L68)

Colour at grazing angles and on crests.

#### Inherited from

[`WaterSurface`](API-Class-WaterSurface).[`shallowColor`](API-Class-WaterSurface#shallowcolor)

***

### shoreFoam

```ts
shoreFoam: number = 1.5;
```

Defined in: [src/engine/render/water/WaterSurface.ts:118](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/water/WaterSurface.ts#L118)

Foam along the shore line, out to this many metres from it (ADR 0663 §2; 0: none). Needs `depthMap`. With a
run-up (`swash` above 0) it is the breaking waves' foam instead, coming in with each wave out to this many metres
and riding up the beach with the sheet (ADR 0772).

#### Inherited from

[`WaterSurface`](API-Class-WaterSurface).[`shoreFoam`](API-Class-WaterSurface#shorefoam)

***

### shoreResolution

```ts
shoreResolution: number = 256;
```

Defined in: [src/engine/render/water/WaterSurface.ts:99](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/water/WaterSurface.ts#L99)

Texels per side of the shore map when it is baked (ADR 0663 §2).

#### Inherited from

[`WaterSurface`](API-Class-WaterSurface).[`shoreResolution`](API-Class-WaterSurface#shoreresolution)

***

### size

```ts
size: number = 100;
```

Defined in: [src/engine/render/water/WaterSurface.ts:58](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/water/WaterSurface.ts#L58)

Side of the square grid, in the node's local units.

#### Inherited from

[`WaterSurface`](API-Class-WaterSurface).[`size`](API-Class-WaterSurface#size)

***

### splashEffect

```ts
splashEffect: string = "";
```

Defined in: [src/engine/render/water/WaterSurface.ts:125](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/water/WaterSurface.ts#L125)

The particle effect played where something falls into the water (ADR 0663 §3); empty: the engine's own splash.

#### Inherited from

[`WaterSurface`](API-Class-WaterSurface).[`splashEffect`](API-Class-WaterSurface#splasheffect)

***

### swash

```ts
swash: number = SWASH_HEIGHT;
```

Defined in: [src/engine/render/water/WaterSurface.ts:112](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/water/WaterSurface.ts#L112)

How high (m above rest level, at `waveScale` 1) each wave runs up the shore before it drains back (ADR 0765): with
`depthMap`, the water near shores rises and falls with the arrival of the largest wave's crests, a fast run-up and
a slower backwash, so the waterline advances up the beach and retreats (on a 1:25 beach 0.2 m is about 5 m). It
scales with `waveScale`; buoyancy floats on it. 0: the waterline stays put.

#### Inherited from

[`WaterSurface`](API-Class-WaterSurface).[`swash`](API-Class-WaterSurface#swash)

***

### waveMaskDepth

```ts
waveMaskDepth: number = WAVE_MASK_DEPTH;
```

Defined in: [src/engine/render/water/WaterSurface.ts:105](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/water/WaterSurface.ts#L105)

Depth (m) over which the waves fade out to nothing at the shore line (ADR 0755), like Unreal's water "wave
attenuation" depth. With `depthMap`, the waves near shore are capped at breaking as a whole and fade over the last
this many metres, so troughs never dip below the sand and crests don't run through it. 0: no fade (the cap only).

#### Inherited from

[`WaterSurface`](API-Class-WaterSurface).[`waveMaskDepth`](API-Class-WaterSurface#wavemaskdepth)

***

### waves

```ts
waves: WaterWave[];
```

Defined in: [src/engine/render/water/WaterSurface.ts:62](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/water/WaterSurface.ts#L62)

Up to 8 waves: `direction` (degrees, 0 = +X), `wavelength`, `steepness` 0–1, `speed` (0: deep-water speed; negative: backward).

#### Inherited from

[`WaterSurface`](API-Class-WaterSurface).[`waves`](API-Class-WaterSurface#waves)

***

### waveScale

```ts
waveScale: number = 1;
```

Defined in: [src/engine/render/water/WaterSurface.ts:64](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/water/WaterSurface.ts#L64)

Multiplies every wave's amplitude; raise it at runtime for a storm.

#### Inherited from

[`WaterSurface`](API-Class-WaterSurface).[`waveScale`](API-Class-WaterSurface#wavescale)

## Accessors

### enabled

#### Get Signature

```ts
get enabled(): boolean;
```

Defined in: [src/engine/core/Component.ts:63](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L63)

##### Returns

`boolean`

#### Set Signature

```ts
set enabled(value): void;
```

Defined in: [src/engine/core/Component.ts:67](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L67)

##### Parameters

###### value

`boolean`

##### Returns

`void`

#### Inherited from

[`WaterSurface`](API-Class-WaterSurface).[`enabled`](API-Class-WaterSurface#enabled)

***

### gameObject

#### Get Signature

```ts
get gameObject(): GameObject;
```

Defined in: [src/engine/core/Component.ts:43](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L43)

Unity-style alias for `node`.

##### Returns

[`GameObject`](API-Class-GameObject)

#### Inherited from

[`WaterSurface`](API-Class-WaterSurface).[`gameObject`](API-Class-WaterSurface#gameobject)

***

### isActiveAndEnabled

#### Get Signature

```ts
get isActiveAndEnabled(): boolean;
```

Defined in: [src/engine/core/Component.ts:74](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L74)

True when enabled, the node is active in the hierarchy, and the node is in a loaded world.

##### Returns

`boolean`

#### Inherited from

[`WaterSurface`](API-Class-WaterSurface).[`isActiveAndEnabled`](API-Class-WaterSurface#isactiveandenabled)

***

### node

#### Get Signature

```ts
get node(): GameObject;
```

Defined in: [src/engine/core/Component.ts:38](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L38)

The node this component is on.

##### Returns

[`GameObject`](API-Class-GameObject)

#### Inherited from

[`WaterSurface`](API-Class-WaterSurface).[`node`](API-Class-WaterSurface#node)

***

### owner

#### Get Signature

```ts
get owner(): GameObject;
```

Defined in: [src/engine/core/Component.ts:51](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L51)

The node this component acts for: the node itself when attached directly, or the parent
node when this component lives on a component node (ADR 0009).

##### Returns

[`GameObject`](API-Class-GameObject)

#### Inherited from

[`WaterSurface`](API-Class-WaterSurface).[`owner`](API-Class-WaterSurface#owner)

***

### time

#### Get Signature

```ts
get time(): Readonly<TimeState>;
```

Defined in: [src/engine/core/Component.ts:99](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L99)

This component's World's clock (ADR 0032): the same values as `Time`, but safe to read
outside the World's frame too (after an `await`, say).

##### Returns

`Readonly`\<[`TimeState`](API-Interface-TimeState)\>

#### Inherited from

[`WaterSurface`](API-Class-WaterSurface).[`time`](API-Class-WaterSurface#time)

***

### transform

#### Get Signature

```ts
get transform(): Transform;
```

Defined in: [src/engine/core/Component.ts:57](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L57)

The Transform of the node this component is on, if it has one.

##### Returns

[`Transform`](API-Class-Transform)

#### Inherited from

[`WaterSurface`](API-Class-WaterSurface).[`transform`](API-Class-WaterSurface#transform)

***

### world

#### Get Signature

```ts
get world(): WorldHandle;
```

Defined in: [src/engine/core/Component.ts:88](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L88)

A handle on this component's World (ADR 0132): the same one `Engine.findWorld` returns. Load
a scene into it, pause, connect or destroy it: `this.world.loadScene("scenes/level2.scene.json")`.
Throws for a World no Engine owns.

##### Returns

[`WorldHandle`](API-Interface-WorldHandle)

#### Inherited from

[`WaterSurface`](API-Class-WaterSurface).[`world`](API-Class-WaterSurface#world)

## Methods

### instantiate()

```ts
instantiate(prefabPath, options?): GameObject;
```

Defined in: [src/engine/core/Component.ts:109](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L109)

Instantiate a prefab in this component's World (ADR 0034), like `GameObject.instantiate`.
Use it in code that may run after an `await`: by then the frame is over and the current World
is the Engine's default one, which may not be this component's. A `parent` from another
World throws.

#### Parameters

##### prefabPath

`string`

##### options?

[`InstantiateOptions`](API-Interface-InstantiateOptions) = `{}`

#### Returns

[`GameObject`](API-Class-GameObject)

#### Inherited from

[`WaterSurface`](API-Class-WaterSurface).[`instantiate`](API-Class-WaterSurface#instantiate)

***

### sample()

```ts
sample(x, z): WaterSample;
```

Defined in: [src/engine/render/water/WaterSurface.ts:187](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/water/WaterSurface.ts#L187)

The surface's height and normal at world (x, z), at the water clock's current time: the same
waves, `waveScale` and time the renderer draws, with the waves' sideways motion undone. The
waves continue past the edge of the drawn grid.

#### Parameters

##### x

`number`

##### z

`number`

#### Returns

[`WaterSample`](API-Interface-WaterSample)

#### Inherited from

[`WaterSurface`](API-Class-WaterSurface).[`sample`](API-Class-WaterSurface#sample)
