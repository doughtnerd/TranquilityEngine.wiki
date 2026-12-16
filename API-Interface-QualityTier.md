# Interface: QualityTier

Defined in: [src/engine/core/graphics.ts:157](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L157)

One quality tier.

## Properties

### ambientOcclusion

```ts
ambientOcclusion: AOQuality;
```

Defined in: [src/engine/core/graphics.ts:190](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L190)

The ambient occlusion quality allowed (needs `postProcessing`; "off" disallows it).

***

### anisotropy

```ts
anisotropy: number;
```

Defined in: [src/engine/core/graphics.ts:180](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L180)

Texture filtering at grazing angles: 1 (off) to 16, capped at what the GPU supports.

***

### antialias

```ts
antialias: AntialiasMode;
```

Defined in: [src/engine/core/graphics.ts:162](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L162)

***

### areaLights

```ts
areaLights: number;
```

Defined in: [src/engine/core/graphics.ts:237](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L237)

The most area lights a camera draws, nearest first (ADR 0688; a whole number, 0–16).

***

### bloom

```ts
bloom: boolean;
```

Defined in: [src/engine/core/graphics.ts:188](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L188)

Whether bloom may run (needs `postProcessing`; a camera's PostProcessing component must ask for it).

***

### cascadedLights

```ts
cascadedLights: number;
```

Defined in: [src/engine/core/graphics.ts:173](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L173)

How many directional lights with shadows get cascaded shadow maps when `shadowCascades` is
above 1 (a whole number, 1 to 4); further ones get a plain shadow map.

***

### contactShadows

```ts
contactShadows: boolean;
```

Defined in: [src/engine/core/graphics.ts:235](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L235)

Whether lights with `contactShadows` get screen-space contact shadows (ADR 0688).

***

### depthOfField

```ts
depthOfField: boolean;
```

Defined in: [src/engine/core/graphics.ts:192](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L192)

Whether depth of field may run (needs `postProcessing`; a camera's PostProcessing component must ask for it).

***

### detailDensity

```ts
detailDensity: number;
```

Defined in: [src/engine/core/graphics.ts:261](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L261)

Terrain details (ADR 0761 §6; 0–1): the share of a detail's grass and plants drawn, thinned with distance. Low 0.25,
Medium 0.5, High and Ultra 1.

***

### detailDistance

```ts
detailDistance: number;
```

Defined in: [src/engine/core/graphics.ts:263](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L263)

Scales every terrain detail's draw distance (ADR 0761 §6; 0.1–4). Low 0.5, Medium 0.75, High 1, Ultra 1.25.

***

### hairQuality

```ts
hairQuality: HairQuality;
```

Defined in: [src/engine/core/graphics.ts:256](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L256)

Hair quality (ADR 0691 §3): low draws hair with the alpha test only; high adds the depth prepass. A tier without it
follows its shader level (low: low; medium and high: high). Defaults: Low low, Medium to Ultra high.

***

### halfResParticles

```ts
halfResParticles: boolean;
```

Defined in: [src/engine/core/graphics.ts:225](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L225)

Whether particle outputs set to half resolution draw at half resolution (ADR 0673); off, they draw at full
resolution like the rest.

***

### lights2D

```ts
lights2D: Lights2DQuality;
```

Defined in: [src/engine/core/graphics.ts:198](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L198)

2D lighting quality (ADR 0399): light texture scale, shadowed lights, soft shadows, normal maps, layer batches (`LIGHTS_2D_QUALITY`).

***

### lodBias

```ts
lodBias: number;
```

Defined in: [src/engine/core/graphics.ts:205](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L205)

Multiplies every `LODGroup`'s screen-relative height before its level is chosen (ADR 0542 §5; 0.1–5): above 1 keeps
detail longer, below 1 drops it sooner.

***

### lodCrossfade

```ts
lodCrossfade: boolean;
```

Defined in: [src/engine/core/graphics.ts:214](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L214)

Whether `LODGroup`s with `fade: "crossfade"` crossfade between levels (ADR 0542 §4); off, they switch at once.

***

### lodFirstLevel

```ts
lodFirstLevel: number;
```

Defined in: [src/engine/core/graphics.ts:207](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L207)

The most detailed LOD level this tier draws (ADR 0542 §5; a whole number, 0–7): 1 never draws LOD0.

***

### motionBlur

```ts
motionBlur: boolean;
```

Defined in: [src/engine/core/graphics.ts:227](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L227)

Whether cameras' PostProcessing motion blur may run (ADR 0685; needs `postProcessing`).

***

### name

```ts
name: string;
```

Defined in: [src/engine/core/graphics.ts:159](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L159)

Shown in menus and used to pick the tier (`Graphics.quality = "High"`). Unique.

***

### occluderBudget

```ts
occluderBudget: number;
```

Defined in: [src/engine/core/graphics.ts:218](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L218)

Occluder triangles rasterised per view (ADR 0543 §5; a whole number, 0–200000).

***

### occlusionBuffer

```ts
occlusionBuffer: OcclusionBufferQuality;
```

Defined in: [src/engine/core/graphics.ts:216](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L216)

The occlusion culling depth buffer (ADR 0543 §5): off, low (256×128) or high (320×180).

***

### occlusionViews

```ts
occlusionViews: number;
```

Defined in: [src/engine/core/graphics.ts:220](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L220)

How many views per frame run occlusion culling (ADR 0543 §4; a whole number, 0–8): 1 is the main camera.

***

### parallaxSteps

```ts
parallaxSteps: number;
```

Defined in: [src/engine/core/graphics.ts:251](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L251)

Parallax occlusion mapping's most ray-march steps (ADR 0691 §1; a whole number, 0–64): 0 draws materials set to
`occlusion` with the single-offset parallax instead. Low 0, Medium 8, High 16, Ultra 32.

***

### particles

```ts
particles: ParticleQuality;
```

Defined in: [src/engine/core/graphics.ts:196](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L196)

Particle budget (ADR 0057): scales every ParticleSystem's emission rates and bursts by `PARTICLE_SCALE` (not its particle limit).

***

### postProcessing

```ts
postProcessing: boolean;
```

Defined in: [src/engine/core/graphics.ts:186](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L186)

Whether post-processing runs at all (ADR 0051). An effect runs only when a camera's
PostProcessing component asks for it and the tier allows it; `false` turns every effect off.

***

### reflectionProbes

```ts
reflectionProbes: ProbeQualityName;
```

Defined in: [src/engine/core/graphics.ts:194](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L194)

Reflection probe capture resolution (ADR 0054): "off" ignores probes; low/medium/high capture 128/256/512 px per face.

***

### renderScale

```ts
renderScale: number;
```

Defined in: [src/engine/core/graphics.ts:161](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L161)

Rendering resolution as a share of the screen's (0.25–2); the screen's pixel ratio is capped at 2 first.

***

### shaderLevel

```ts
shaderLevel: ShaderLevel;
```

Defined in: [src/engine/core/graphics.ts:181](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L181)

***

### shadowCascades

```ts
shadowCascades: number;
```

Defined in: [src/engine/core/graphics.ts:168](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L168)

Cascaded shadow maps (ADR 0053), 1 to 4 (a whole number). Above 1, the first directional
light with shadows is drawn with cascaded shadow maps following the main camera; 1 is off.

***

### shadowDistance

```ts
shadowDistance: number;
```

Defined in: [src/engine/core/graphics.ts:178](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L178)

How far the sun's shadows reach from the camera, in metres (10–1000): the cascades' reach, or with one cascade the
plain map's (ADR 0719, at most the Light's `shadowArea` wide).

***

### shadows

```ts
shadows: ShadowQuality;
```

Defined in: [src/engine/core/graphics.ts:163](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L163)

***

### softShadows

```ts
softShadows: boolean;
```

Defined in: [src/engine/core/graphics.ts:233](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L233)

Whether lights with `shadowQuality: "pcss"` get contact-hardening soft shadows (ADR 0688); off, they use PCF.

***

### ssgi

```ts
ssgi: ScreenEffectQuality;
```

Defined in: [src/engine/core/graphics.ts:231](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L231)

Screen-space global illumination (ADR 0687; needs `postProcessing`): off, or low (quarter-res, 1 ray), medium (half-res, 1 ray), high (half-res, 2 rays).

***

### ssr

```ts
ssr: ScreenEffectQuality;
```

Defined in: [src/engine/core/graphics.ts:229](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L229)

Screen-space reflections (ADR 0687; needs `postProcessing`): off, or low (half-res, 32 steps), medium (half-res, 64), high (full-res, 128).

***

### subsurface

```ts
subsurface: SubsurfaceQuality;
```

Defined in: [src/engine/core/graphics.ts:246](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L246)

Skin's subsurface scattering (ADR 0691 §2): off uses the pre-integrated lookup (no pass); low/medium/high run the
screen-space pass with 11/21/32 samples per pixel.

***

### terrainDetail

```ts
terrainDetail: TerrainDetail;
```

Defined in: [src/engine/core/graphics.ts:241](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L241)

Terrain detail (ADR 0689): a terrain patch splits past 8 (low), 4 (medium) or 2 (high) pixels of error.

***

### volumetricClouds

```ts
volumetricClouds: VolumetricCloudQuality;
```

Defined in: [src/engine/core/graphics.ts:239](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L239)

Volumetric clouds (ADR 0689): off draws volumetric cloud layers flat; low/medium/high march 48/64/96 steps.

***

### volumetricFog

```ts
volumetricFog: VolumetricFogQuality;
```

Defined in: [src/engine/core/graphics.ts:212](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L212)

Volumetric fog (ADR 0675): off, or how fine the froxel grid a Fog with `volumetric` lights its fog in is
(`VOLUMETRIC_FOG_FROXELS`, ADR 0771: low 16 px froxels and 64 slices, medium 12 px and 96, high 8 px and 128).

***

### water

```ts
water: WaterQuality;
```

Defined in: [src/engine/core/graphics.ts:200](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L200)

Water interaction quality (ADR 0663 §4): the wake field's size, disturbers, contact foam and wall impact points (`WATER_QUALITY`).
