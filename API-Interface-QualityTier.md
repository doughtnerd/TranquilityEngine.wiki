# Interface: QualityTier

Defined in: [src/engine/core/graphics.ts:165](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L165)

One quality tier.

## Properties

### ambientOcclusion

```ts
ambientOcclusion: AOQuality;
```

Defined in: [src/engine/core/graphics.ts:198](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L198)

The ambient occlusion quality allowed (needs `postProcessing`; "off" disallows it).

***

### anisotropy

```ts
anisotropy: number;
```

Defined in: [src/engine/core/graphics.ts:188](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L188)

Texture filtering at grazing angles: 1 (off) to 16, capped at what the GPU supports.

***

### antialias

```ts
antialias: AntialiasMode;
```

Defined in: [src/engine/core/graphics.ts:170](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L170)

***

### areaLights

```ts
areaLights: number;
```

Defined in: [src/engine/core/graphics.ts:245](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L245)

The most area lights a camera draws, nearest first (ADR 0688; a whole number, 0–16).

***

### bloom

```ts
bloom: boolean;
```

Defined in: [src/engine/core/graphics.ts:196](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L196)

Whether bloom may run (needs `postProcessing`; a camera's PostProcessing component must ask for it).

***

### cascadedLights

```ts
cascadedLights: number;
```

Defined in: [src/engine/core/graphics.ts:181](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L181)

How many directional lights with shadows get cascaded shadow maps when `shadowCascades` is
above 1 (a whole number, 1 to 4); further ones get a plain shadow map.

***

### clusterMemory

```ts
clusterMemory: number;
```

Defined in: [src/engine/core/graphics.ts:353](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L353)

The cluster geometry pool's budget in MB (ADR 0781 §6, §9; a whole number, 64–4096): pages past it are evicted, least
recently drawn first, and capped by the device's largest buffer. Low and Medium 256, High 512, Ultra 1024; a tier
written before it reads 256.

***

### clusterPixelError

```ts
clusterPixelError: number;
```

Defined in: [src/engine/core/graphics.ts:347](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L347)

Cluster meshes' LOD threshold in internal-resolution pixels of error (ADR 0781 §4.4; 0.25–8): a cluster is drawn
once its error projects under this ÷ `lodBias`. Low 2, Medium 1.5, High and Ultra 1; a tier written before it reads 1.

***

### collidersPerFrame

```ts
collidersPerFrame: number;
```

Defined in: [src/engine/core/graphics.ts:362](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L362)

Static colliders a streamed cell adds or removes a frame (ADR 0786 §1.5; a whole number, 16–4096). Low 128, others 256.

***

### contactShadows

```ts
contactShadows: boolean;
```

Defined in: [src/engine/core/graphics.ts:243](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L243)

Whether lights with `contactShadows` get screen-space contact shadows (ADR 0688).

***

### cookieAtlas

```ts
cookieAtlas: CookieAtlasSize;
```

Defined in: [src/engine/core/graphics.ts:307](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L307)

The cookie atlas's side in texels (ADR 0785 §2.2; 0: no atlas, no cookies). Low 1024, Medium and High 2048, Ultra
4096; a tier written before it reads 0.

***

### cookieLights

```ts
cookieLights: number;
```

Defined in: [src/engine/core/graphics.ts:312](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L312)

The most forward cookie lights a camera draws with their cookie, nearest first (ADR 0785 §2.4; a whole number,
0–64): past it a light draws without its cookie. Low 4, Medium 8, High 16, Ultra 32; a tier written before it reads 0.

***

### crowdDensity

```ts
crowdDensity: number;
```

Defined in: [src/engine/core/graphics.ts:371](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L371)

Scales crowds' agents per metre of lane (ADR 0786 §4.8; 0–4). Low 0.25, Medium 0.5, High 1, Ultra 1.5.

***

### crowdHeroes

```ts
crowdHeroes: number;
```

Defined in: [src/engine/core/graphics.ts:377](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L377)

Pooled entities near agents are promoted to (ADR 0786 §4.4; a whole number, 0–64). Low 4, Medium 8, High 16, Ultra 32.

***

### crowdMaxVisible

```ts
crowdMaxVisible: number;
```

Defined in: [src/engine/core/graphics.ts:375](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L375)

The most crowd agents drawn where the GPU can't cull them (WebGL2 and fallbacks; ADR 0786 §4.5; a whole number, 0–20000). Low 250, Medium 500, High 1000, Ultra 2000.

***

### crowdShadows

```ts
crowdShadows: CrowdShadows;
```

Defined in: [src/engine/core/graphics.ts:379](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L379)

Which crowd tiers cast shadows (ADR 0786 §4.6): `near` promoted and near skinned agents, `all` the skinned far ones too. Ultra `all`, others `near`.

***

### crowdTierDistances

```ts
crowdTierDistances: number;
```

Defined in: [src/engine/core/graphics.ts:373](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L373)

Scales the crowd tier distances (ADR 0786 §4.4; 0.25–4). Low 0.5, Medium 0.75, High 1, Ultra 1.25.

***

### depthOfField

```ts
depthOfField: boolean;
```

Defined in: [src/engine/core/graphics.ts:200](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L200)

Whether depth of field may run (needs `postProcessing`; a camera's PostProcessing component must ask for it).

***

### detailDensity

```ts
detailDensity: number;
```

Defined in: [src/engine/core/graphics.ts:269](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L269)

Terrain details (ADR 0761 §6; 0–1): the share of a detail's grass and plants drawn, thinned with distance. Low 0.25,
Medium 0.5, High and Ultra 1.

***

### detailDistance

```ts
detailDistance: number;
```

Defined in: [src/engine/core/graphics.ts:271](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L271)

Scales every terrain detail's draw distance (ADR 0761 §6; 0.1–4). Low 0.5, Medium 0.75, High 1, Ultra 1.25.

***

### dynamicResolution

```ts
dynamicResolution: boolean;
```

Defined in: [src/engine/core/graphics.ts:283](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L283)

Dynamic resolution (ADR 0780 Part 2): the internal resolution moves below the mode's, frame by frame, to hold the
target frame rate (GPU time). Only where the tier upscales (`antialias` `"taa"`). Defaults: off, off, on, on; a tier
written before it reads off.

***

### dynamicResolutionMin

```ts
dynamicResolutionMin: number;
```

Defined in: [src/engine/core/graphics.ts:285](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L285)

The lowest internal scale dynamic resolution goes to (ADR 0780 §2.3; 0.33–1, per axis). Default 0.5.

***

### globalIllumination

```ts
globalIllumination: ScreenEffectQuality;
```

Defined in: [src/engine/core/graphics.ts:336](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L336)

Dynamic global illumination on WebGPU (ADR 0784 §9): off; `low` world probes only (Lumen's Medium); `medium` and
`high` a screen-probe gather (1/8 and 1/4 rpp) over the global distance field, whose sizes `render/gi/giRules.ts`
gives. On, lightmaps and baked probe volumes aren't read and the SSGI pass leaves the plan. Reads off on WebGL2.
Low off, Medium `low`, High `medium`, Ultra `high`; a tier written before it reads off.

***

### hairQuality

```ts
hairQuality: HairQuality;
```

Defined in: [src/engine/core/graphics.ts:264](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L264)

Hair quality (ADR 0691 §3): low draws hair with the alpha test only; high adds the depth prepass. A tier without it
follows its shader level (low: low; medium and high: high). Defaults: Low low, Medium to Ultra high.

***

### halfResParticles

```ts
halfResParticles: boolean;
```

Defined in: [src/engine/core/graphics.ts:233](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L233)

Whether particle outputs set to half resolution draw at half resolution (ADR 0673); off, they draw at full
resolution like the rest.

***

### hlodFadeFrames

```ts
hlodFadeFrames: number;
```

Defined in: [src/engine/core/graphics.ts:369](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L369)

Frames an HLOD proxy and its cells crossfade over (ADR 0786 §2.1; a whole number, 0–32; 0 switches at once). Low 0, others 8.

***

### lights2D

```ts
lights2D: Lights2DQuality;
```

Defined in: [src/engine/core/graphics.ts:206](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L206)

2D lighting quality (ADR 0399): light texture scale, shadowed lights, soft shadows, normal maps, layer batches (`LIGHTS_2D_QUALITY`).

***

### lodBias

```ts
lodBias: number;
```

Defined in: [src/engine/core/graphics.ts:213](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L213)

Multiplies every `LODGroup`'s screen-relative height before its level is chosen (ADR 0542 §5; 0.1–5): above 1 keeps
detail longer, below 1 drops it sooner.

***

### lodCrossfade

```ts
lodCrossfade: boolean;
```

Defined in: [src/engine/core/graphics.ts:222](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L222)

Whether `LODGroup`s with `fade: "crossfade"` crossfade between levels (ADR 0542 §4); off, they switch at once.

***

### lodFirstLevel

```ts
lodFirstLevel: number;
```

Defined in: [src/engine/core/graphics.ts:215](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L215)

The most detailed LOD level this tier draws (ADR 0542 §5; a whole number, 0–7): 1 never draws LOD0.

***

### manyLights

```ts
manyLights: ScreenEffectQuality;
```

Defined in: [src/engine/core/graphics.ts:323](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L323)

Local lights sampled per pixel with traced shadows (ADR 0783 §9; WebGPU with the upscaler's `taa`): off keeps the
clustered loop; low, medium and high sample more (`render/lights/manyLightRules.ts`). Low and Medium off, High
medium, Ultra high; a tier written before it reads off.

***

### maxLoadingCells

```ts
maxLoadingCells: number;
```

Defined in: [src/engine/core/graphics.ts:360](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L360)

Cells loading at once (ADR 0786 §1.5; a whole number, 1–16; Unreal's `MaxLoadingStreamingCells`). Low 2, others 4.

***

### motionBlur

```ts
motionBlur: boolean;
```

Defined in: [src/engine/core/graphics.ts:235](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L235)

Whether cameras' PostProcessing motion blur may run (ADR 0685; needs `postProcessing`).

***

### name

```ts
name: string;
```

Defined in: [src/engine/core/graphics.ts:167](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L167)

Shown in menus and used to pick the tier (`Graphics.quality = "High"`). Unique.

***

### occluderBudget

```ts
occluderBudget: number;
```

Defined in: [src/engine/core/graphics.ts:226](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L226)

Occluder triangles rasterised per view (ADR 0543 §5; a whole number, 0–200000).

***

### occlusionBuffer

```ts
occlusionBuffer: OcclusionBufferQuality;
```

Defined in: [src/engine/core/graphics.ts:224](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L224)

The occlusion culling depth buffer (ADR 0543 §5): off, low (256×128) or high (320×180).

***

### occlusionViews

```ts
occlusionViews: number;
```

Defined in: [src/engine/core/graphics.ts:228](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L228)

How many views per frame run occlusion culling (ADR 0543 §4; a whole number, 0–8): 1 is the main camera.

***

### parallaxSteps

```ts
parallaxSteps: number;
```

Defined in: [src/engine/core/graphics.ts:259](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L259)

Parallax occlusion mapping's most ray-march steps (ADR 0691 §1; a whole number, 0–64): 0 draws materials set to
`occlusion` with the single-offset parallax instead. Low 0, Medium 8, High 16, Ultra 32.

***

### particles

```ts
particles: ParticleQuality;
```

Defined in: [src/engine/core/graphics.ts:204](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L204)

Particle budget (ADR 0057): scales every ParticleSystem's emission rates and bursts by `PARTICLE_SCALE` (not its particle limit).

***

### planarReflections

```ts
planarReflections: number;
```

Defined in: [src/engine/core/graphics.ts:297](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L297)

The most planar reflection probes a camera renders (ADR 0785 §1.5; a whole number, 0–4): the largest on screen win,
the rest fall back to reflection probes. Low 0, Medium 1, High 2, Ultra 4; a tier written before it reads 0.

***

### planarResolution

```ts
planarResolution: number;
```

Defined in: [src/engine/core/graphics.ts:302](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L302)

A planar probe's view size as a share of the camera's internal size (ADR 0785 §1.5; 0–1, 0 only where
`planarReflections` is 0). Low 0.25 (unused), Medium 0.25, High 0.5, Ultra 0.75; a tier written before it reads 0.

***

### postProcessing

```ts
postProcessing: boolean;
```

Defined in: [src/engine/core/graphics.ts:194](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L194)

Whether post-processing runs at all (ADR 0051). An effect runs only when a camera's
PostProcessing component asks for it and the tier allows it; `false` turns every effect off.

***

### reflectionProbes

```ts
reflectionProbes: ProbeQualityName;
```

Defined in: [src/engine/core/graphics.ts:202](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L202)

Reflection probe capture resolution (ADR 0054): "off" ignores probes; low/medium/high capture 128/256/512 px per face.

***

### renderScale

```ts
renderScale: number;
```

Defined in: [src/engine/core/graphics.ts:169](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L169)

Rendering resolution as a share of the screen's (0.25–2); the screen's pixel ratio is capped at 2 first.

***

### screenSpaceLensFlare

```ts
screenSpaceLensFlare: boolean;
```

Defined in: [src/engine/core/graphics.ts:317](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L317)

Whether cameras' PostProcessing screen-space lens flare may run (ADR 0785 §4.3; needs `postProcessing` and bloom).
Low and Medium off, High and Ultra on; a tier written before it reads off.

***

### shaderLevel

```ts
shaderLevel: ShaderLevel;
```

Defined in: [src/engine/core/graphics.ts:189](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L189)

***

### shadowCascades

```ts
shadowCascades: number;
```

Defined in: [src/engine/core/graphics.ts:176](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L176)

Cascaded shadow maps (ADR 0053), 1 to 4 (a whole number). Above 1, the first directional
light with shadows is drawn with cascaded shadow maps following the main camera; 1 is off.

***

### shadowDistance

```ts
shadowDistance: number;
```

Defined in: [src/engine/core/graphics.ts:186](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L186)

How far the sun's shadows reach from the camera, in metres (10–1000): the cascades' reach, or with one cascade the
plain map's (ADR 0719, at most the Light's `shadowArea` wide).

***

### shadows

```ts
shadows: ShadowQuality;
```

Defined in: [src/engine/core/graphics.ts:171](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L171)

***

### softShadows

```ts
softShadows: boolean;
```

Defined in: [src/engine/core/graphics.ts:241](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L241)

Whether lights with `shadowQuality: "pcss"` get contact-hardening soft shadows (ADR 0688); off, they use PCF.

***

### ssgi

```ts
ssgi: ScreenEffectQuality;
```

Defined in: [src/engine/core/graphics.ts:239](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L239)

Screen-space global illumination (ADR 0687; needs `postProcessing`): off, or low (quarter-res, 1 ray), medium (half-res, 1 ray), high (half-res, 2 rays).

***

### ssr

```ts
ssr: ScreenEffectQuality;
```

Defined in: [src/engine/core/graphics.ts:237](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L237)

Screen-space reflections (ADR 0687; needs `postProcessing`): off, or low (half-res, 32 steps), medium (half-res, 64), high (full-res, 128).

***

### streamingBudgetMs

```ts
streamingBudgetMs: number;
```

Defined in: [src/engine/core/graphics.ts:358](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L358)

World partition's streaming time on the game thread a frame, milliseconds (ADR 0786 §1.5, §1.11; 0.25–16): past it
the service starts no new work until the next frame. Low 1, Medium 1.5, High and Ultra 2.

***

### streamingMemory

```ts
streamingMemory: number;
```

Defined in: [src/engine/core/graphics.ts:367](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L367)

Streamed cells' and their assets' memory in MB (ADR 0786 §1.5, §1.11; a whole number, 128–16384): past it, assets
no loaded cell uses are released, oldest first. Low 256, Medium 512, High 1024, Ultra 2048.

***

### subsurface

```ts
subsurface: SubsurfaceQuality;
```

Defined in: [src/engine/core/graphics.ts:254](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L254)

Skin's subsurface scattering (ADR 0691 §2): off uses the pre-integrated lookup (no pass); low/medium/high run the
screen-space pass with 11/21/32 samples per pixel.

***

### targetFrameRate?

```ts
targetFrameRate?: number;
```

Defined in: [src/engine/core/graphics.ts:292](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L292)

The frame rate this tier aims for (ADR 0824; 20–240), as each of Unreal's scalability levels has one: while the
tier is active it is dynamic resolution's frame-time budget and the bar automatic quality steps down from.
Absent: the project's `targetFrameRate`. Defaults: Low, Medium and High 60, Ultra 30; a tier written before it has
none.

***

### terrainDetail

```ts
terrainDetail: TerrainDetail;
```

Defined in: [src/engine/core/graphics.ts:249](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L249)

Terrain detail (ADR 0689): a terrain patch splits past 8 (low), 4 (medium) or 2 (high) pixels of error.

***

### tracedReflections

```ts
tracedReflections: ScreenEffectQuality;
```

Defined in: [src/engine/core/graphics.ts:342](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L342)

Reflections traced against the distance field (ADR 0784 §7; needs `globalIllumination`): off keeps SSR; `medium`
traces one ray per 2 × 2 pixels, `high` one a pixel, for surfaces up to roughness 0.4. Reads off on WebGL2. Low and
Medium off, High `medium`, Ultra `high`; a tier written before it reads off.

***

### upscaling

```ts
upscaling: UpscaleMode;
```

Defined in: [src/engine/core/graphics.ts:277](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L277)

Temporal upscaling (ADR 0780 §1.7): the internal resolution a `taa` tier's perspective cameras render at, which the
upscaler reconstructs to the output (`nativeAA`: every pixel). Unused unless `antialias` is `"taa"`. Defaults: Low
and Medium `nativeAA` (unused), High `quality`, Ultra `nativeAA`; a tier written before it reads `nativeAA`.

***

### virtualShadows

```ts
virtualShadows: boolean;
```

Defined in: [src/engine/core/graphics.ts:329](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L329)

Virtual shadow maps on WebGPU (ADR 0782): the sun and up to 16 shadowed spot and point lights per camera cast through
paged 16k maps in one cached pool, sized by `shadows` (`medium` to `ultra`; `off` and `low` keep cascades).
WebGL2 always keeps cascades and plain maps. Low off, Medium to Ultra on; a tier written before it reads off.

***

### volumetricClouds

```ts
volumetricClouds: VolumetricCloudQuality;
```

Defined in: [src/engine/core/graphics.ts:247](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L247)

Volumetric clouds (ADR 0689): off draws volumetric cloud layers flat; low/medium/high march 48/64/96 steps.

***

### volumetricFog

```ts
volumetricFog: VolumetricFogQuality;
```

Defined in: [src/engine/core/graphics.ts:220](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L220)

Volumetric fog (ADR 0675): off, or how fine the froxel grid a Fog with `volumetric` lights its fog in is
(`VOLUMETRIC_FOG_FROXELS`, ADR 0771: low 16 px froxels and 64 slices, medium 12 px and 96, high 8 px and 128).

***

### water

```ts
water: WaterQuality;
```

Defined in: [src/engine/core/graphics.ts:208](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L208)

Water interaction quality (ADR 0663 §4): the wake field's size, disturbers, contact foam and wall impact points (`WATER_QUALITY`).
