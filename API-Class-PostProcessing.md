# Class: PostProcessing

Defined in: [src/engine/render/components.ts:364](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L364)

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

Defined in: [src/engine/render/components.ts:400](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L400)

Automatic: how fast it adapts to a darker scene, in stops per second.

***

### adaptationSpeedUp

```ts
adaptationSpeedUp: number = 3;
```

Defined in: [src/engine/render/components.ts:398](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L398)

Automatic: how fast it adapts to a brighter scene, in stops per second.

***

### ambientOcclusion

```ts
ambientOcclusion: boolean = false;
```

Defined in: [src/engine/render/components.ts:415](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L415)

Ambient occlusion: darkens creases and contact points.

***

### aoIntensity

```ts
aoIntensity: number = 2;
```

Defined in: [src/engine/render/components.ts:417](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L417)

Strength of the ambient occlusion (2 = default).

***

### aoRadius

```ts
aoRadius: number = 1;
```

Defined in: [src/engine/render/components.ts:419](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L419)

Radius of the occlusion search, in metres.

***

### aperture

```ts
aperture: number = 16;
```

Defined in: [src/engine/render/components.ts:376](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L376)

Physical: the lens's f-number (16 = the sunny 16 rule).

***

### autoExposureHighPercent

```ts
autoExposureHighPercent: number = 95;
```

Defined in: [src/engine/render/components.ts:390](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L390)

Automatic: pixels brighter than this percentile (a sky, a lamp; 0 to 100) are left out of the average.

***

### autoExposureLowPercent

```ts
autoExposureLowPercent: number = 50;
```

Defined in: [src/engine/render/components.ts:388](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L388)

Automatic: pixels darker than this percentile (0 to 100) are left out of the average.

***

### autoExposureMax

```ts
autoExposureMax: number = 16;
```

Defined in: [src/engine/render/components.ts:386](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L386)

Automatic: the brightest scene brightness (EV100) it adapts to.

***

### autoExposureMetering

```ts
autoExposureMetering: MeteringMode = "centerWeighted";
```

Defined in: [src/engine/render/components.ts:396](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L396)

Automatic (ADR 0722): how pixels are weighted when metering. `centerWeighted` (the default, as HDRP's) counts a pixel
less the farther it is from the centre of the screen; `average` counts every pixel the same.

***

### autoExposureMin

```ts
autoExposureMin: number = -4;
```

Defined in: [src/engine/render/components.ts:384](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L384)

Automatic: the darkest scene brightness (EV100) it adapts to; darker scenes look darker.

***

### bloom

```ts
bloom: boolean = false;
```

Defined in: [src/engine/render/components.ts:403](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L403)

Bloom glow around bright areas.

***

### bloomIntensity

```ts
bloomIntensity: number = 1;
```

Defined in: [src/engine/render/components.ts:405](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L405)

Strength of the bloom glow (1 = default: 30% of the light above the threshold is scattered; ADR 0722).

***

### bloomRadius

```ts
bloomRadius: number = 0.85;
```

Defined in: [src/engine/render/components.ts:412](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L412)

Spread of the bloom glow, 0 to 1 (its scatter across the mip chain; ADR 0722).

***

### bloomThreshold

```ts
bloomThreshold: number = 0.9;
```

Defined in: [src/engine/render/components.ts:410](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L410)

Exposed brightness above which pixels bloom, with a soft knee (ADR 0722): compared after exposure, so 1 is a
surface the exposure shows as white; 0 blooms everything (threshold-less, as HDRP and Unreal).

***

### bokehScale

```ts
bokehScale: number = 2;
```

Defined in: [src/engine/render/components.ts:455](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L455)

Size of the out-of-focus blur (bokeh) shapes.

***

### brightness

```ts
brightness: number = 0;
```

Defined in: [src/engine/render/components.ts:422](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L422)

Brightness after exposure, in stops, -1 to 1 (0 = unchanged; +1 doubles; ADR 0722).

***

### chromaticAberration

```ts
chromaticAberration: boolean = false;
```

Defined in: [src/engine/render/components.ts:458](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L458)

Splits red, green and blue at the screen edges.

***

### chromaticAberrationAmount

```ts
chromaticAberrationAmount: number = 0.002;
```

Defined in: [src/engine/render/components.ts:460](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L460)

Offset of the colour split, as a fraction of the screen (0.002 = default).

***

### contrast

```ts
contrast: number = 0;
```

Defined in: [src/engine/render/components.ts:424](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L424)

Contrast around mid grey (0.18, after exposure), -1 to 1 (0 = unchanged; ADR 0722).

***

### depthOfField

```ts
depthOfField: boolean = false;
```

Defined in: [src/engine/render/components.ts:449](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L449)

Blurs what is out of focus.

***

### exposure

```ts
exposure: number = 1;
```

Defined in: [src/engine/render/components.ts:374](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L374)

Exposure multiplier applied before tone mapping (1 = unchanged), in `manual` mode.

***

### exposureCompensation

```ts
exposureCompensation: number = 0;
```

Defined in: [src/engine/render/components.ts:382](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L382)

Physical and automatic: stops added to the exposure (+1 = twice as bright).

***

### exposureMode

```ts
exposureMode: ExposureMode = "manual";
```

Defined in: [src/engine/render/components.ts:372](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L372)

ADR 0686: `manual` multiplies by `exposure`; `physical` exposes like a camera (`aperture`, `shutterSpeed`, `iso`);
`automatic` adapts to the scene's brightness like an eye.

***

### filmGrain

```ts
filmGrain: FilmGrainType = "off";
```

Defined in: [src/engine/render/components.ts:508](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L508)

ADR 0785 §4.5 (HDRP's Film Grain): noise added in the final pass, after tone mapping. `fine`, `medium` and `large`
are procedural; `custom` tiles `filmGrainTexture`.

***

### filmGrainIntensity

```ts
filmGrainIntensity: number = 0.3;
```

Defined in: [src/engine/render/components.ts:512](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L512)

How strong the grain is, 0 to 1 (0.3 = default).

***

### filmGrainResponse

```ts
filmGrainResponse: number = 0.8;
```

Defined in: [src/engine/render/components.ts:514](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L514)

How much brighter areas get less grain, 0 (the same everywhere) to 1 (HDRP's Response; 0.8 = default).

***

### filmGrainTexture

```ts
filmGrainTexture: string = "";
```

Defined in: [src/engine/render/components.ts:510](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L510)

Custom grain: a tileable greyscale texture.

***

### focusDistance

```ts
focusDistance: number = 10;
```

Defined in: [src/engine/render/components.ts:451](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L451)

Distance to the focused plane, in metres.

***

### focusRange

```ts
focusRange: number = 5;
```

Defined in: [src/engine/render/components.ts:453](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L453)

Depth range around the focus distance that stays sharp, in metres.

***

### hue

```ts
hue: number = 0;
```

Defined in: [src/engine/render/components.ts:428](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L428)

Hue rotation in degrees (0 = unchanged).

***

### iso

```ts
iso: number = 100;
```

Defined in: [src/engine/render/components.ts:380](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L380)

Physical: the sensor's sensitivity.

***

### lut

```ts
lut: string = "";
```

Defined in: [src/engine/render/components.ts:437](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L437)

A colour lookup table (`.cube`, ADR 0111) applied to the final, tone-mapped image, as exported by
grading tools (DaVinci Resolve, Photoshop). Empty: none.

***

### lutIntensity

```ts
lutIntensity: number = 1;
```

Defined in: [src/engine/render/components.ts:439](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L439)

How much of the lookup table's look to apply, 0 to 1.

***

### motionBlur

```ts
motionBlur: boolean = false;
```

Defined in: [src/engine/render/components.ts:463](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L463)

Blurs moving objects along their motion (ADR 0685; the quality tier must allow it).

***

### motionBlurIntensity

```ts
motionBlurIntensity: number = 0.5;
```

Defined in: [src/engine/render/components.ts:465](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L465)

The shutter, as a fraction of the frame, 0 to 1 (0.5 = default): how far the blur reaches along the motion.

***

### motionBlurSamples

```ts
motionBlurSamples: number = 16;
```

Defined in: [src/engine/render/components.ts:467](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L467)

The most samples taken along a pixel's motion, 2 to 64 (16 = default).

***

### panini

```ts
panini: boolean = false;
```

Defined in: [src/engine/render/components.ts:497](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L497)

ADR 0785 §4.4 (HDRP's Panini Projection, Sharpless 2010): a cylindrical remap that keeps vertical lines straight and
squeezes the stretched edges of a wide field of view. Runs after the upscaler; skipped when `paniniDistance` is 0 or
the horizontal field of view is under 60 degrees.

***

### paniniCropToFit

```ts
paniniCropToFit: number = 1;
```

Defined in: [src/engine/render/components.ts:501](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L501)

How much the remap is cropped so the image fills the screen, 0 (no crop) to 1 (fills the screen; HDRP's Crop to Fit).

***

### paniniDistance

```ts
paniniDistance: number = 1;
```

Defined in: [src/engine/render/components.ts:499](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L499)

How strong the Panini remap is, 0 (none) to 1 (full; HDRP's Distance).

***

### saturation

```ts
saturation: number = 0;
```

Defined in: [src/engine/render/components.ts:426](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L426)

Saturation, -1 (greyscale) to 1 (0 = unchanged).

***

### screenSpaceGI

```ts
screenSpaceGI: boolean = false;
```

Defined in: [src/engine/render/components.ts:479](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L479)

Screen-space global illumination: light bounced from what's on screen (ADR 0687; the quality tier must allow it).

***

### screenSpaceLensFlare

```ts
screenSpaceLensFlare: boolean = false;
```

Defined in: [src/engine/render/components.ts:520](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L520)

ADR 0785 §4.3 (HDRP's Screen Space Lens Flare): ghosts, a halo and streaks made from the bloom image. Runs where the
quality tier's `screenSpaceLensFlare` is on and bloom runs.

***

### screenSpaceReflections

```ts
screenSpaceReflections: boolean = false;
```

Defined in: [src/engine/render/components.ts:470](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L470)

Screen-space reflections of what's on screen (ADR 0687; the quality tier must allow it). Misses keep the probe or environment reflection.

***

### sharpening

```ts
sharpening: number = 0.25;
```

Defined in: [src/engine/render/components.ts:490](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L490)

ADR 0780 §1.7: how strongly the temporal upscaler sharpens its output (FSR's RCAS), 0 to 1 (0.25 = default; 0 turns
the sharpen pass off). Artistic and per camera; it applies where the camera's tier anti-aliases with TAA, which
upscales (or reconstructs at native resolution with Native AA).

***

### shutterSpeed

```ts
shutterSpeed: number = 0.01;
```

Defined in: [src/engine/render/components.ts:378](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L378)

Physical: the shutter time in seconds.

***

### ssgiIntensity

```ts
ssgiIntensity: number = 1;
```

Defined in: [src/engine/render/components.ts:481](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L481)

Strength of the bounced light (1 = default).

***

### ssgiRadius

```ts
ssgiRadius: number = 5;
```

Defined in: [src/engine/render/components.ts:483](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L483)

How far the bounce rays reach, in metres.

***

### sslfChromaticAberration

```ts
sslfChromaticAberration: number = 0;
```

Defined in: [src/engine/render/components.ts:540](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L540)

How much the colours split along the effect, 0 (none) to 1.

***

### sslfIntensity

```ts
sslfIntensity: number = 1;
```

Defined in: [src/engine/render/components.ts:522](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L522)

Strength of the whole effect (1 = default).

***

### sslfRegular

```ts
sslfRegular: number = 1;
```

Defined in: [src/engine/render/components.ts:526](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L526)

Multiplier of the regular ghosts (the image flipped through the centre; 1 = default).

***

### sslfReversed

```ts
sslfReversed: number = 1;
```

Defined in: [src/engine/render/components.ts:528](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L528)

Multiplier of the reversed ghosts (1 = default).

***

### sslfStreakAngle

```ts
sslfStreakAngle: number = 0;
```

Defined in: [src/engine/render/components.ts:536](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L536)

The streaks' angle in degrees (0 = horizontal).

***

### sslfStreakLength

```ts
sslfStreakLength: number = 0.5;
```

Defined in: [src/engine/render/components.ts:534](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L534)

How long the streaks are, 0 to 1 (0.5 = default).

***

### sslfStreaks

```ts
sslfStreaks: number = 1;
```

Defined in: [src/engine/render/components.ts:532](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L532)

Multiplier of the streaks (1 = default).

***

### sslfStreakThreshold

```ts
sslfStreakThreshold: number = 0.25;
```

Defined in: [src/engine/render/components.ts:538](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L538)

How bright a pixel must be, after exposure, to make a streak, 0 to 1 (0.25 = default).

***

### sslfTint

```ts
sslfTint: Color = Color.white;
```

Defined in: [src/engine/render/components.ts:524](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L524)

Colour the effect is multiplied by.

***

### sslfWarped

```ts
sslfWarped: number = 1;
```

Defined in: [src/engine/render/components.ts:530](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L530)

Multiplier of the warped halo (1 = default).

***

### ssrIntensity

```ts
ssrIntensity: number = 1;
```

Defined in: [src/engine/render/components.ts:472](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L472)

Strength of the screen-space reflections (1 = default).

***

### ssrMaxDistance

```ts
ssrMaxDistance: number = 50;
```

Defined in: [src/engine/render/components.ts:474](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L474)

The farthest a reflected ray travels, in metres.

***

### ssrThickness

```ts
ssrThickness: number = 0.5;
```

Defined in: [src/engine/render/components.ts:476](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L476)

How thick surfaces are assumed to be behind the depth buffer, in metres: thicker hides gaps, thinner avoids false hits.

***

### temperature

```ts
temperature: number = 0;
```

Defined in: [src/engine/render/components.ts:430](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L430)

White balance temperature, -100 (cooler, bluer) to 100 (warmer, yellower); 0 = unchanged (ADR 0722, HDRP's).

***

### tint

```ts
tint: number = 0;
```

Defined in: [src/engine/render/components.ts:432](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L432)

White balance tint, -100 (greener) to 100 (magenta); 0 = unchanged (ADR 0722, HDRP's).

***

### toneMapping

```ts
toneMapping: ToneMapping = "agx";
```

Defined in: [src/engine/render/components.ts:366](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L366)

Tone mapping curve applied to the HDR scene.

***

### vignette

```ts
vignette: boolean = false;
```

Defined in: [src/engine/render/components.ts:442](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L442)

Darkens the edges of the screen.

***

### vignetteDarkness

```ts
vignetteDarkness: number = 0.5;
```

Defined in: [src/engine/render/components.ts:444](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L444)

How dark the vignette gets, 0 to 1.

***

### vignetteOffset

```ts
vignetteOffset: number = 0.5;
```

Defined in: [src/engine/render/components.ts:446](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/components.ts#L446)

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
