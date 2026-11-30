# Class: WaterSurface

Defined in: [src/engine/render/water/WaterSurface.ts:40](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/water/WaterSurface.ts#L40)

A moving water surface: a square grid of `size` world units centred on its node, in the node's
XZ plane, displaced by up to 8 Gerstner waves. `sample(x, z)` (and `Water.sample`) returns the
height and normal of the drawn surface, for buoyancy and gameplay.

Keep the node level (turn it about Y only): sampling assumes the water's up is the world's.

## Extends

- [`Component`](API-Class-Component)

## Constructors

### Constructor

```ts
new WaterSurface(): WaterSurface;
```

#### Returns

`WaterSurface`

#### Inherited from

[`Component`](API-Class-Component).[`constructor`](API-Class-Component#constructor)

## Properties

### deepColor

```ts
deepColor: Color;
```

Defined in: [src/engine/render/water/WaterSurface.ts:50](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/water/WaterSurface.ts#L50)

Colour looking straight down into the water and in troughs.

***

### foamAmount

```ts
foamAmount: number = 0.5;
```

Defined in: [src/engine/render/water/WaterSurface.ts:55](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/water/WaterSurface.ts#L55)

0 (none) to 1: how readily foam forms where crests fold.

***

### foamColor

```ts
foamColor: Color;
```

Defined in: [src/engine/render/water/WaterSurface.ts:53](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/water/WaterSurface.ts#L53)

***

### normalDetail

```ts
normalDetail: number = 0.5;
```

Defined in: [src/engine/render/water/WaterSurface.ts:57](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/water/WaterSurface.ts#L57)

Strength of the scrolling ripple normals on top of the waves (0 = none).

***

### opacity

```ts
opacity: number = 1;
```

Defined in: [src/engine/render/water/WaterSurface.ts:60](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/water/WaterSurface.ts#L60)

Below 1 the surface is drawn transparent.

***

### reflectivity

```ts
reflectivity: number = 0.5;
```

Defined in: [src/engine/render/water/WaterSurface.ts:62](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/water/WaterSurface.ts#L62)

Strength of the Fresnel reflection of the environment (0–1).

***

### resolution

```ts
resolution: number = 128;
```

Defined in: [src/engine/render/water/WaterSurface.ts:44](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/water/WaterSurface.ts#L44)

Vertices per side (2–1024). Quality tiers with the "low" shader level use half.

***

### roughness

```ts
roughness: number = 0.08;
```

Defined in: [src/engine/render/water/WaterSurface.ts:58](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/water/WaterSurface.ts#L58)

***

### shallowColor

```ts
shallowColor: Color;
```

Defined in: [src/engine/render/water/WaterSurface.ts:52](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/water/WaterSurface.ts#L52)

Colour at grazing angles and on crests.

***

### size

```ts
size: number = 100;
```

Defined in: [src/engine/render/water/WaterSurface.ts:42](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/water/WaterSurface.ts#L42)

Side of the square grid, in the node's local units.

***

### wakeMode

```ts
wakeMode: WaterWakeMode = "trail";
```

Defined in: [src/engine/render/water/WaterSurface.ts:68](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/water/WaterSurface.ts#L68)

How the surface draws the wakes of `WaterWake` nodes on it (ADR 0459): "trail" (foam and Kelvin
ripples along each stern's path, shaded per pixel), "field" (a simulated wave height field around
the camera that hulls press into; it also raises the surface) or "off".

***

### waves

```ts
waves: WaterWave[];
```

Defined in: [src/engine/render/water/WaterSurface.ts:46](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/water/WaterSurface.ts#L46)

Up to 8 waves: `direction` (degrees, 0 = +X), `wavelength`, `steepness` 0–1, `speed` (0: deep-water speed; negative: backward).

***

### waveScale

```ts
waveScale: number = 1;
```

Defined in: [src/engine/render/water/WaterSurface.ts:48](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/water/WaterSurface.ts#L48)

Multiplies every wave's amplitude; raise it at runtime for a storm.

## Accessors

### enabled

#### Get Signature

```ts
get enabled(): boolean;
```

Defined in: [src/engine/core/Component.ts:62](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L62)

##### Returns

`boolean`

#### Set Signature

```ts
set enabled(value): void;
```

Defined in: [src/engine/core/Component.ts:66](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L66)

##### Parameters

###### value

`boolean`

##### Returns

`void`

#### Inherited from

[`Component`](API-Class-Component).[`enabled`](API-Class-Component#enabled)

***

### gameObject

#### Get Signature

```ts
get gameObject(): GameObject;
```

Defined in: [src/engine/core/Component.ts:42](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L42)

Unity-style alias for `node`.

##### Returns

[`GameObject`](API-Class-GameObject)

#### Inherited from

[`Component`](API-Class-Component).[`gameObject`](API-Class-Component#gameobject)

***

### isActiveAndEnabled

#### Get Signature

```ts
get isActiveAndEnabled(): boolean;
```

Defined in: [src/engine/core/Component.ts:73](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L73)

True when enabled, the node is active in the hierarchy, and the node is in a loaded world.

##### Returns

`boolean`

#### Inherited from

[`Component`](API-Class-Component).[`isActiveAndEnabled`](API-Class-Component#isactiveandenabled)

***

### node

#### Get Signature

```ts
get node(): GameObject;
```

Defined in: [src/engine/core/Component.ts:37](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L37)

The node this component is on.

##### Returns

[`GameObject`](API-Class-GameObject)

#### Inherited from

[`Component`](API-Class-Component).[`node`](API-Class-Component#node)

***

### owner

#### Get Signature

```ts
get owner(): GameObject;
```

Defined in: [src/engine/core/Component.ts:50](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L50)

The node this component acts for: the node itself when attached directly, or the parent
node when this component lives on a component node (ADR 0009).

##### Returns

[`GameObject`](API-Class-GameObject)

#### Inherited from

[`Component`](API-Class-Component).[`owner`](API-Class-Component#owner)

***

### time

#### Get Signature

```ts
get time(): Readonly<TimeState>;
```

Defined in: [src/engine/core/Component.ts:98](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L98)

This component's World's clock (ADR 0032): the same values as `Time`, but safe to read
outside the World's frame too (after an `await`, say).

##### Returns

`Readonly`\<[`TimeState`](API-Interface-TimeState)\>

#### Inherited from

[`Component`](API-Class-Component).[`time`](API-Class-Component#time)

***

### transform

#### Get Signature

```ts
get transform(): Transform;
```

Defined in: [src/engine/core/Component.ts:56](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L56)

The Transform of the node this component is on, if it has one.

##### Returns

[`Transform`](API-Class-Transform)

#### Inherited from

[`Component`](API-Class-Component).[`transform`](API-Class-Component#transform)

***

### world

#### Get Signature

```ts
get world(): WorldHandle;
```

Defined in: [src/engine/core/Component.ts:87](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L87)

A handle on this component's World (ADR 0132): the same one `Engine.findWorld` returns. Load
a scene into it, pause, connect or destroy it: `this.world.loadScene("scenes/level2.scene.json")`.
Throws for a World no Engine owns.

##### Returns

[`WorldHandle`](API-Interface-WorldHandle)

#### Inherited from

[`Component`](API-Class-Component).[`world`](API-Class-Component#world)

## Methods

### instantiate()

```ts
instantiate(prefabPath, options?): GameObject;
```

Defined in: [src/engine/core/Component.ts:108](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L108)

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

[`Component`](API-Class-Component).[`instantiate`](API-Class-Component#instantiate)

***

### sample()

```ts
sample(x, z): WaterSample;
```

Defined in: [src/engine/render/water/WaterSurface.ts:106](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/water/WaterSurface.ts#L106)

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
