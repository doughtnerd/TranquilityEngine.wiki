# Interface: QualityTier

Defined in: [src/engine/core/graphics.ts:146](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L146)

One quality tier.

## Properties

### ambientOcclusion

```ts
ambientOcclusion: AOQuality;
```

Defined in: [src/engine/core/graphics.ts:176](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L176)

The ambient occlusion quality allowed (needs `postProcessing`; "off" disallows it).

***

### anisotropy

```ts
anisotropy: number;
```

Defined in: [src/engine/core/graphics.ts:166](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L166)

Texture filtering at grazing angles: 1 (off) to 16, capped at what the GPU supports.

***

### antialias

```ts
antialias: AntialiasMode;
```

Defined in: [src/engine/core/graphics.ts:151](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L151)

***

### areaLights

```ts
areaLights: number;
```

Defined in: [src/engine/core/graphics.ts:223](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L223)

The most area lights a camera draws, nearest first (ADR 0688; a whole number, 0–16).

***

### bloom

```ts
bloom: boolean;
```

Defined in: [src/engine/core/graphics.ts:174](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L174)

Whether bloom may run (needs `postProcessing`; a camera's PostProcessing component must ask for it).

***

### cascadedLights

```ts
cascadedLights: number;
```

Defined in: [src/engine/core/graphics.ts:162](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L162)

How many directional lights with shadows get cascaded shadow maps when `shadowCascades` is
above 1 (a whole number, 1 to 4); further ones get a plain shadow map.

***

### contactShadows

```ts
contactShadows: boolean;
```

Defined in: [src/engine/core/graphics.ts:221](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L221)

Whether lights with `contactShadows` get screen-space contact shadows (ADR 0688).

***

### depthOfField

```ts
depthOfField: boolean;
```

Defined in: [src/engine/core/graphics.ts:178](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L178)

Whether depth of field may run (needs `postProcessing`; a camera's PostProcessing component must ask for it).

***

### halfResParticles

```ts
halfResParticles: boolean;
```

Defined in: [src/engine/core/graphics.ts:211](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L211)

Whether particle outputs set to half resolution draw at half resolution (ADR 0673); off, they draw at full
resolution like the rest.

***

### lights2D

```ts
lights2D: Lights2DQuality;
```

Defined in: [src/engine/core/graphics.ts:184](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L184)

2D lighting quality (ADR 0399): light texture scale, shadowed lights, soft shadows, normal maps, layer batches (`LIGHTS_2D_QUALITY`).

***

### lodBias

```ts
lodBias: number;
```

Defined in: [src/engine/core/graphics.ts:191](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L191)

Multiplies every `LODGroup`'s screen-relative height before its level is chosen (ADR 0542 §5; 0.1–5): above 1 keeps
detail longer, below 1 drops it sooner.

***

### lodCrossfade

```ts
lodCrossfade: boolean;
```

Defined in: [src/engine/core/graphics.ts:200](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L200)

Whether `LODGroup`s with `fade: "crossfade"` crossfade between levels (ADR 0542 §4); off, they switch at once.

***

### lodFirstLevel

```ts
lodFirstLevel: number;
```

Defined in: [src/engine/core/graphics.ts:193](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L193)

The most detailed LOD level this tier draws (ADR 0542 §5; a whole number, 0–7): 1 never draws LOD0.

***

### motionBlur

```ts
motionBlur: boolean;
```

Defined in: [src/engine/core/graphics.ts:213](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L213)

Whether cameras' PostProcessing motion blur may run (ADR 0685; needs `postProcessing`).

***

### name

```ts
name: string;
```

Defined in: [src/engine/core/graphics.ts:148](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L148)

Shown in menus and used to pick the tier (`Graphics.quality = "High"`). Unique.

***

### occluderBudget

```ts
occluderBudget: number;
```

Defined in: [src/engine/core/graphics.ts:204](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L204)

Occluder triangles rasterised per view (ADR 0543 §5; a whole number, 0–200000).

***

### occlusionBuffer

```ts
occlusionBuffer: OcclusionBufferQuality;
```

Defined in: [src/engine/core/graphics.ts:202](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L202)

The occlusion culling depth buffer (ADR 0543 §5): off, low (256×128) or high (320×180).

***

### occlusionViews

```ts
occlusionViews: number;
```

Defined in: [src/engine/core/graphics.ts:206](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L206)

How many views per frame run occlusion culling (ADR 0543 §4; a whole number, 0–8): 1 is the main camera.

***

### parallaxSteps

```ts
parallaxSteps: number;
```

Defined in: [src/engine/core/graphics.ts:237](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L237)

Parallax occlusion mapping's most ray-march steps (ADR 0691 §1; a whole number, 0–64): 0 draws materials set to
`occlusion` with the single-offset parallax instead. Low 0, Medium 8, High 16, Ultra 32.

***

### particles

```ts
particles: ParticleQuality;
```

Defined in: [src/engine/core/graphics.ts:182](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L182)

Particle budget (ADR 0057): scales every ParticleSystem's emission rates and bursts by `PARTICLE_SCALE` (not its particle limit).

***

### postProcessing

```ts
postProcessing: boolean;
```

Defined in: [src/engine/core/graphics.ts:172](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L172)

Whether post-processing runs at all (ADR 0051). An effect runs only when a camera's
PostProcessing component asks for it and the tier allows it; `false` turns every effect off.

***

### reflectionProbes

```ts
reflectionProbes: ProbeQualityName;
```

Defined in: [src/engine/core/graphics.ts:180](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L180)

Reflection probe capture resolution (ADR 0054): "off" ignores probes; low/medium/high capture 128/256/512 px per face.

***

### renderScale

```ts
renderScale: number;
```

Defined in: [src/engine/core/graphics.ts:150](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L150)

Rendering resolution as a share of the screen's (0.25–2); the screen's pixel ratio is capped at 2 first.

***

### shaderLevel

```ts
shaderLevel: ShaderLevel;
```

Defined in: [src/engine/core/graphics.ts:167](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L167)

***

### shadowCascades

```ts
shadowCascades: number;
```

Defined in: [src/engine/core/graphics.ts:157](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L157)

Cascaded shadow maps (ADR 0053), 1 to 4 (a whole number). Above 1, the first directional
light with shadows is drawn with cascaded shadow maps following the main camera; 1 is off.

***

### shadowDistance

```ts
shadowDistance: number;
```

Defined in: [src/engine/core/graphics.ts:164](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L164)

How far the shadow cascades reach from the camera, in metres (10–1000).

***

### shadows

```ts
shadows: ShadowQuality;
```

Defined in: [src/engine/core/graphics.ts:152](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L152)

***

### softShadows

```ts
softShadows: boolean;
```

Defined in: [src/engine/core/graphics.ts:219](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L219)

Whether lights with `shadowQuality: "pcss"` get contact-hardening soft shadows (ADR 0688); off, they use PCF.

***

### ssgi

```ts
ssgi: ScreenEffectQuality;
```

Defined in: [src/engine/core/graphics.ts:217](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L217)

Screen-space global illumination (ADR 0687; needs `postProcessing`): off, or low (quarter-res, 1 ray), medium (half-res, 1 ray), high (half-res, 2 rays).

***

### ssr

```ts
ssr: ScreenEffectQuality;
```

Defined in: [src/engine/core/graphics.ts:215](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L215)

Screen-space reflections (ADR 0687; needs `postProcessing`): off, or low (half-res, 32 steps), medium (half-res, 64), high (full-res, 128).

***

### subsurface

```ts
subsurface: SubsurfaceQuality;
```

Defined in: [src/engine/core/graphics.ts:232](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L232)

Skin's subsurface scattering (ADR 0691 §2): off uses the pre-integrated lookup (no pass); low/medium/high run the
screen-space pass with 11/21/32 samples per pixel.

***

### terrainDetail

```ts
terrainDetail: TerrainDetail;
```

Defined in: [src/engine/core/graphics.ts:227](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L227)

Terrain detail (ADR 0689): a terrain patch splits past 8 (low), 4 (medium) or 2 (high) pixels of error.

***

### volumetricClouds

```ts
volumetricClouds: VolumetricCloudQuality;
```

Defined in: [src/engine/core/graphics.ts:225](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L225)

Volumetric clouds (ADR 0689): off draws volumetric cloud layers flat; low/medium/high march 48/64/96 steps.

***

### volumetricFog

```ts
volumetricFog: VolumetricFogQuality;
```

Defined in: [src/engine/core/graphics.ts:198](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L198)

Volumetric fog (ADR 0675): off, or the froxel grid a Fog with `volumetric` lights its fog in (`VOLUMETRIC_FOG_GRID`:
low 96×54×32, medium 128×72×48, high 160×90×64).

***

### water

```ts
water: WaterQuality;
```

Defined in: [src/engine/core/graphics.ts:186](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L186)

Water interaction quality (ADR 0663 §4): the wake field's size, disturbers, contact foam and wall impact points (`WATER_QUALITY`).
