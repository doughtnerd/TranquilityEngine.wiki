# Class: Fog

Defined in: [src/engine/render/components.ts:293](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L293)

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

Defined in: [src/engine/render/components.ts:304](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L304)

Fade the sky to the fog colour too, by `skyboxFog`.

***

### albedo

```ts
albedo: Color = Color.white;
```

Defined in: [src/engine/render/components.ts:327](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L327)

The colour fog scatters light with (its albedo); FogVolumes' colours tint it.

***

### ambient

```ts
ambient: number = 1;
```

Defined in: [src/engine/render/components.ts:333](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L333)

How much of the environment's ambient light the fog scatters, 0 to 1.

***

### anisotropy

```ts
anisotropy: number = 0.2;
```

Defined in: [src/engine/render/components.ts:330](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L330)

Henyey-Greenstein g, −0.9 to 0.9: above 0 scatters forward (bright looking toward the light), below 0 backward.

***

### color

```ts
color: Color;
```

Defined in: [src/engine/render/components.ts:296](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L296)

***

### density

```ts
density: number = 0.02;
```

Defined in: [src/engine/render/components.ts:302](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L302)

Thickness of exponential fog (about 1 / the distance it fades out over).

***

### far

```ts
far: number = 100;
```

Defined in: [src/engine/render/components.ts:300](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L300)

Distance where linear fog is total, in metres.

***

### heightFog

```ts
heightFog: boolean = false;
```

Defined in: [src/engine/render/components.ts:308](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L308)

Height fog (ADR 0110): thick near `heightFogBase` and thinning above it, on top of distance fog.

***

### heightFogBase

```ts
heightFogBase: number = 0;
```

Defined in: [src/engine/render/components.ts:312](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L312)

The height, in metres, where height fog has `heightFogDensity`; it's thicker below and thinner above.

***

### heightFogDensity

```ts
heightFogDensity: number = 0.05;
```

Defined in: [src/engine/render/components.ts:310](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L310)

Height fog's thickness at `heightFogBase` (about 1 / the distance it fades out over there).

***

### heightFogFalloff

```ts
heightFogFalloff: number = 0.2;
```

Defined in: [src/engine/render/components.ts:314](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L314)

How fast height fog thins with height: it falls to about a third every 1 / falloff metres up.

***

### material

```ts
material: string = "";
```

Defined in: [src/engine/render/components.ts:342](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L342)

The fog graph (ADR 0676) that makes volumetric fog's medium: a material whose shader graph has the Fog target, or
empty for the built-in one (height fog broken up by drifting noise). The fields below are values it reads.

***

### mode

```ts
mode: FogMode = "linear";
```

Defined in: [src/engine/render/components.ts:295](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L295)

Distance fog's curve, or `none` for height fog alone (ADR 0110).

***

### near

```ts
near: number = 10;
```

Defined in: [src/engine/render/components.ts:298](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L298)

Distance where linear fog starts, in metres.

***

### noise

```ts
noise: number = 0.5;
```

Defined in: [src/engine/render/components.ts:345](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L345)

How much drifting noise breaks the volumetric fog up, 0 (smooth) to 1 (patchy); the built-in graph reads it.

***

### noiseScale

```ts
noiseScale: number = 12;
```

Defined in: [src/engine/render/components.ts:348](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L348)

The size of the noise's patches, in metres.

***

### skyboxFog

```ts
skyboxFog: number = 1;
```

Defined in: [src/engine/render/components.ts:306](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L306)

How far the sky fades to the fog colour when `affectsSkybox` is on, 0 to 1.

***

### temporal

```ts
temporal: boolean = true;
```

Defined in: [src/engine/render/components.ts:336](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L336)

Blend each frame with the last (steadier, but trails behind fast changes); off trades that for noise.

***

### volumetric

```ts
volumetric: boolean = false;
```

Defined in: [src/engine/render/components.ts:321](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L321)

Volumetric fog (ADR 0675): height fog, fog volumes and fog particles lit in a froxel grid near the camera (sun with
shadows, point and spot lights, ambient), on tiers whose `volumetricFog` isn't off; analytic beyond the grid and on
other tiers. Distance fog (`mode`) stays analytic.

***

### volumetricDistance

```ts
volumetricDistance: number = 100;
```

Defined in: [src/engine/render/components.ts:324](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L324)

How far from the camera the froxel grid reaches, in metres; beyond it fog is analytic.

***

### wind

```ts
wind: Vector3;
```

Defined in: [src/engine/render/components.ts:351](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L351)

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
