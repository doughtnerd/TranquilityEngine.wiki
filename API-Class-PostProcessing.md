# Class: PostProcessing

Defined in: [src/engine/render/components.ts:274](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L274)

Post-processing for the camera on the same node (ADR 0051). Effects run when this component
asks for them and the graphics quality tier allows them. The main (lowest-depth) camera gets
them in this version; other cameras draw without effects.

## Extends

- [`Component`](API-Class-Component)

## Constructors

### Constructor

```ts
new PostProcessing(): PostProcessing;
```

#### Returns

`PostProcessing`

#### Inherited from

[`Component`](API-Class-Component).[`constructor`](API-Class-Component#constructor)

## Properties

### adaptationSpeedDown

```ts
adaptationSpeedDown: number = 1;
```

Defined in: [src/engine/render/components.ts:304](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L304)

Automatic: how fast it adapts to a darker scene, in stops per second.

***

### adaptationSpeedUp

```ts
adaptationSpeedUp: number = 3;
```

Defined in: [src/engine/render/components.ts:302](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L302)

Automatic: how fast it adapts to a brighter scene, in stops per second.

***

### ambientOcclusion

```ts
ambientOcclusion: boolean = false;
```

Defined in: [src/engine/render/components.ts:316](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L316)

Ambient occlusion: darkens creases and contact points.

***

### aoIntensity

```ts
aoIntensity: number = 2;
```

Defined in: [src/engine/render/components.ts:318](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L318)

Strength of the ambient occlusion (2 = default).

***

### aoRadius

```ts
aoRadius: number = 1;
```

Defined in: [src/engine/render/components.ts:320](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L320)

Radius of the occlusion search, in metres.

***

### aperture

```ts
aperture: number = 16;
```

Defined in: [src/engine/render/components.ts:286](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L286)

Physical: the lens's f-number (16 = the sunny 16 rule).

***

### autoExposureHighPercent

```ts
autoExposureHighPercent: number = 95;
```

Defined in: [src/engine/render/components.ts:300](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L300)

Automatic: pixels brighter than this percentile (a sky, a lamp; 0 to 100) are left out of the average.

***

### autoExposureLowPercent

```ts
autoExposureLowPercent: number = 50;
```

Defined in: [src/engine/render/components.ts:298](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L298)

Automatic: pixels darker than this percentile (0 to 100) are left out of the average.

***

### autoExposureMax

```ts
autoExposureMax: number = 16;
```

Defined in: [src/engine/render/components.ts:296](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L296)

Automatic: the brightest scene brightness (EV100) it adapts to.

***

### autoExposureMin

```ts
autoExposureMin: number = -4;
```

Defined in: [src/engine/render/components.ts:294](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L294)

Automatic: the darkest scene brightness (EV100) it adapts to; darker scenes look darker.

***

### bloom

```ts
bloom: boolean = false;
```

Defined in: [src/engine/render/components.ts:307](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L307)

Bloom glow around bright areas.

***

### bloomIntensity

```ts
bloomIntensity: number = 1;
```

Defined in: [src/engine/render/components.ts:309](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L309)

Strength of the bloom glow (1 = default).

***

### bloomRadius

```ts
bloomRadius: number = 0.85;
```

Defined in: [src/engine/render/components.ts:313](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L313)

Spread of the bloom glow, 0 to 1.

***

### bloomThreshold

```ts
bloomThreshold: number = 0.9;
```

Defined in: [src/engine/render/components.ts:311](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L311)

Brightness above which pixels bloom, 0 to 1 (luminance).

***

### bokehScale

```ts
bokehScale: number = 2;
```

Defined in: [src/engine/render/components.ts:352](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L352)

Size of the out-of-focus blur (bokeh) shapes.

***

### brightness

```ts
brightness: number = 0;
```

Defined in: [src/engine/render/components.ts:323](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L323)

Brightness offset, -1 to 1 (0 = unchanged).

***

### chromaticAberration

```ts
chromaticAberration: boolean = false;
```

Defined in: [src/engine/render/components.ts:355](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L355)

Splits red, green and blue at the screen edges.

***

### chromaticAberrationAmount

```ts
chromaticAberrationAmount: number = 0.002;
```

Defined in: [src/engine/render/components.ts:357](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L357)

Offset of the colour split, as a fraction of the screen (0.002 = default).

***

### contrast

```ts
contrast: number = 0;
```

Defined in: [src/engine/render/components.ts:325](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L325)

Contrast, -1 to 1 (0 = unchanged).

***

### depthOfField

```ts
depthOfField: boolean = false;
```

Defined in: [src/engine/render/components.ts:346](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L346)

Blurs what is out of focus.

***

### exposure

```ts
exposure: number = 1;
```

Defined in: [src/engine/render/components.ts:284](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L284)

Exposure multiplier applied before tone mapping (1 = unchanged), in `manual` mode.

***

### exposureCompensation

```ts
exposureCompensation: number = 0;
```

Defined in: [src/engine/render/components.ts:292](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L292)

Physical and automatic: stops added to the exposure (+1 = twice as bright).

***

### exposureMode

```ts
exposureMode: ExposureMode = "manual";
```

Defined in: [src/engine/render/components.ts:282](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L282)

ADR 0686: `manual` multiplies by `exposure`; `physical` exposes like a camera (`aperture`, `shutterSpeed`, `iso`);
`automatic` adapts to the scene's brightness like an eye.

***

### focusDistance

```ts
focusDistance: number = 10;
```

Defined in: [src/engine/render/components.ts:348](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L348)

Distance to the focused plane, in metres.

***

### focusRange

```ts
focusRange: number = 5;
```

Defined in: [src/engine/render/components.ts:350](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L350)

Depth range around the focus distance that stays sharp, in metres.

***

### hue

```ts
hue: number = 0;
```

Defined in: [src/engine/render/components.ts:329](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L329)

Hue rotation in degrees (0 = unchanged).

***

### iso

```ts
iso: number = 100;
```

Defined in: [src/engine/render/components.ts:290](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L290)

Physical: the sensor's sensitivity.

***

### lut

```ts
lut: string = "";
```

Defined in: [src/engine/render/components.ts:334](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L334)

A colour lookup table (`.cube`, ADR 0111) applied to the final, tone-mapped image, as exported by
grading tools (DaVinci Resolve, Photoshop). Empty: none.

***

### lutIntensity

```ts
lutIntensity: number = 1;
```

Defined in: [src/engine/render/components.ts:336](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L336)

How much of the lookup table's look to apply, 0 to 1.

***

### motionBlur

```ts
motionBlur: boolean = false;
```

Defined in: [src/engine/render/components.ts:360](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L360)

Blurs moving objects along their motion (ADR 0685; the quality tier must allow it).

***

### motionBlurIntensity

```ts
motionBlurIntensity: number = 0.5;
```

Defined in: [src/engine/render/components.ts:362](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L362)

The shutter, as a fraction of the frame, 0 to 1 (0.5 = default): how far the blur reaches along the motion.

***

### motionBlurSamples

```ts
motionBlurSamples: number = 16;
```

Defined in: [src/engine/render/components.ts:364](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L364)

The most samples taken along a pixel's motion, 2 to 64 (16 = default).

***

### saturation

```ts
saturation: number = 0;
```

Defined in: [src/engine/render/components.ts:327](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L327)

Saturation, -1 (greyscale) to 1 (0 = unchanged).

***

### screenSpaceGI

```ts
screenSpaceGI: boolean = false;
```

Defined in: [src/engine/render/components.ts:376](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L376)

Screen-space global illumination: light bounced from what's on screen (ADR 0687; the quality tier must allow it).

***

### screenSpaceReflections

```ts
screenSpaceReflections: boolean = false;
```

Defined in: [src/engine/render/components.ts:367](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L367)

Screen-space reflections of what's on screen (ADR 0687; the quality tier must allow it). Misses keep the probe or environment reflection.

***

### shutterSpeed

```ts
shutterSpeed: number = 0.01;
```

Defined in: [src/engine/render/components.ts:288](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L288)

Physical: the shutter time in seconds.

***

### ssgiIntensity

```ts
ssgiIntensity: number = 1;
```

Defined in: [src/engine/render/components.ts:378](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L378)

Strength of the bounced light (1 = default).

***

### ssgiRadius

```ts
ssgiRadius: number = 5;
```

Defined in: [src/engine/render/components.ts:380](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L380)

How far the bounce rays reach, in metres.

***

### ssrIntensity

```ts
ssrIntensity: number = 1;
```

Defined in: [src/engine/render/components.ts:369](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L369)

Strength of the screen-space reflections (1 = default).

***

### ssrMaxDistance

```ts
ssrMaxDistance: number = 50;
```

Defined in: [src/engine/render/components.ts:371](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L371)

The farthest a reflected ray travels, in metres.

***

### ssrThickness

```ts
ssrThickness: number = 0.5;
```

Defined in: [src/engine/render/components.ts:373](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L373)

How thick surfaces are assumed to be behind the depth buffer, in metres: thicker hides gaps, thinner avoids false hits.

***

### toneMapping

```ts
toneMapping: ToneMapping = "agx";
```

Defined in: [src/engine/render/components.ts:276](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L276)

Tone mapping curve applied to the HDR scene.

***

### vignette

```ts
vignette: boolean = false;
```

Defined in: [src/engine/render/components.ts:339](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L339)

Darkens the edges of the screen.

***

### vignetteDarkness

```ts
vignetteDarkness: number = 0.5;
```

Defined in: [src/engine/render/components.ts:341](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L341)

How dark the vignette gets, 0 to 1.

***

### vignetteOffset

```ts
vignetteOffset: number = 0.5;
```

Defined in: [src/engine/render/components.ts:343](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L343)

How far in from the edges the vignette starts, 0 to 1.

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
