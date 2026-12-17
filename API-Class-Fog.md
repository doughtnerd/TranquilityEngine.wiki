# Class: Fog

Defined in: [src/engine/render/components.ts:561](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L561)

Distance fog for the World (ADR 0071): the first enabled one applies to every material that
takes fog. Every field can change each frame (a storm fading in) without recompiling materials.

## Extends

- [`Component`](API-Class-Component)

## Constructors

### Constructor

```ts
new Fog(): Fog;
```

#### Returns

`Fog`

#### Inherited from

[`Component`](API-Class-Component).[`constructor`](API-Class-Component#constructor)

## Properties

### affectsSkybox

```ts
affectsSkybox: boolean = false;
```

Defined in: [src/engine/render/components.ts:579](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L579)

Fade the sky to the fog colour too, by `skyboxFog`.

***

### albedo

```ts
albedo: Color = Color.white;
```

Defined in: [src/engine/render/components.ts:602](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L602)

The colour fog scatters light with (its albedo); FogVolumes' colours tint it.

***

### ambient

```ts
ambient: number = 1;
```

Defined in: [src/engine/render/components.ts:608](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L608)

How much of the environment's ambient light the fog scatters, 0 to 1.

***

### anisotropy

```ts
anisotropy: number = 0.2;
```

Defined in: [src/engine/render/components.ts:605](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L605)

Henyey-Greenstein g, −0.9 to 0.9: above 0 scatters forward (bright looking toward the light), below 0 backward.

***

### color

```ts
color: Color;
```

Defined in: [src/engine/render/components.ts:564](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L564)

***

### colorMode

```ts
colorMode: FogColorMode = "constant";
```

Defined in: [src/engine/render/components.ts:571](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L571)

How `color` is used where fog is analytic (distance and height fog, fog volumes, the sky's fade; ADR 0701):
`constant`, the colour as given; `lit`, a tint of the light reaching the fog (the sun and the sky's ambient light,
as volumetric fog is lit). Use `lit` in a scene lit in physical units, where a constant colour is all but black.

***

### density

```ts
density: number = 0.02;
```

Defined in: [src/engine/render/components.ts:577](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L577)

Thickness of exponential fog (about 1 / the distance it fades out over).

***

### far

```ts
far: number = 100;
```

Defined in: [src/engine/render/components.ts:575](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L575)

Distance where linear fog is total, in metres.

***

### heightFog

```ts
heightFog: boolean = false;
```

Defined in: [src/engine/render/components.ts:583](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L583)

Height fog (ADR 0110): thick near `heightFogBase` and thinning above it, on top of distance fog.

***

### heightFogBase

```ts
heightFogBase: number = 0;
```

Defined in: [src/engine/render/components.ts:587](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L587)

The height, in metres, where height fog has `heightFogDensity`; it's thicker below and thinner above.

***

### heightFogDensity

```ts
heightFogDensity: number = 0.05;
```

Defined in: [src/engine/render/components.ts:585](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L585)

Height fog's thickness at `heightFogBase` (about 1 / the distance it fades out over there).

***

### heightFogFalloff

```ts
heightFogFalloff: number = 0.2;
```

Defined in: [src/engine/render/components.ts:589](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L589)

How fast height fog thins with height: it falls to about a third every 1 / falloff metres up.

***

### material

```ts
material: string = "";
```

Defined in: [src/engine/render/components.ts:629](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L629)

The fog graph (ADR 0676) that makes volumetric fog's medium: a material whose shader graph has the Fog target, or
empty for the built-in one (height fog broken up by drifting noise). The fields below are values it reads.

***

### mode

```ts
mode: FogMode = "linear";
```

Defined in: [src/engine/render/components.ts:563](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L563)

Distance fog's curve, or `none` for height fog alone (ADR 0110).

***

### near

```ts
near: number = 10;
```

Defined in: [src/engine/render/components.ts:573](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L573)

Distance where linear fog starts, in metres.

***

### noise

```ts
noise: number = 0.5;
```

Defined in: [src/engine/render/components.ts:632](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L632)

How much drifting noise breaks the volumetric fog up, 0 (smooth) to 1 (patchy); the built-in graph reads it.

***

### noiseScale

```ts
noiseScale: number = 12;
```

Defined in: [src/engine/render/components.ts:635](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L635)

The size of the noise's patches, in metres.

***

### skyboxFog

```ts
skyboxFog: number = 1;
```

Defined in: [src/engine/render/components.ts:581](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L581)

How far the sky fades to the fog colour when `affectsSkybox` is on, 0 to 1.

***

### temporal

```ts
temporal: boolean = true;
```

Defined in: [src/engine/render/components.ts:611](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L611)

Blend each frame with the last (steadier, but trails behind fast changes); off trades that for noise.

***

### volumetric

```ts
volumetric: boolean = false;
```

Defined in: [src/engine/render/components.ts:596](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L596)

Volumetric fog (ADR 0675): height fog, fog volumes and fog particles lit in a froxel grid near the camera (sun with
shadows, point and spot lights, ambient), on tiers whose `volumetricFog` isn't off; analytic beyond the grid and on
other tiers. Distance fog (`mode`) stays analytic.

***

### volumetricDistance

```ts
volumetricDistance: number = 100;
```

Defined in: [src/engine/render/components.ts:599](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L599)

How far from the camera the froxel grid reaches, in metres; beyond it fog is analytic.

***

### volumetricSampling

```ts
volumetricSampling: VolumetricSampling = "stable";
```

Defined in: [src/engine/render/components.ts:623](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L623)

How each froxel reads the fog within its depth slice (ADR 0677): `stable`, four fixed points (steady; may band faintly
on very thin, dense fog); `jittered`, one point a frame moved through the slice for the blend to average (ADR 0675's
method: cheapest, flickers on dense, sharp-edged fog); `jitteredSupersampled`, four points each moved within its
quarter. Without `temporal` the jittered ones read fixed points.

***

### wind

```ts
wind: Vector3;
```

Defined in: [src/engine/render/components.ts:638](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L638)

How the noise drifts, in metres per second.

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

[`Component`](API-Class-Component).[`enabled`](API-Class-Component#enabled)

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

[`Component`](API-Class-Component).[`gameObject`](API-Class-Component#gameobject)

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

[`Component`](API-Class-Component).[`isActiveAndEnabled`](API-Class-Component#isactiveandenabled)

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

[`Component`](API-Class-Component).[`node`](API-Class-Component#node)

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

[`Component`](API-Class-Component).[`owner`](API-Class-Component#owner)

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

[`Component`](API-Class-Component).[`time`](API-Class-Component#time)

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

[`Component`](API-Class-Component).[`transform`](API-Class-Component#transform)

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

[`Component`](API-Class-Component).[`world`](API-Class-Component#world)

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

[`Component`](API-Class-Component).[`instantiate`](API-Class-Component#instantiate)
