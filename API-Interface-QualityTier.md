# Interface: QualityTier

Defined in: [src/engine/core/graphics.ts:123](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L123)

One quality tier.

## Properties

### ambientOcclusion

```ts
ambientOcclusion: AOQuality;
```

Defined in: [src/engine/core/graphics.ts:153](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L153)

The ambient occlusion quality allowed (needs `postProcessing`; "off" disallows it).

***

### anisotropy

```ts
anisotropy: number;
```

Defined in: [src/engine/core/graphics.ts:143](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L143)

Texture filtering at grazing angles: 1 (off) to 16, capped at what the GPU supports.

***

### antialias

```ts
antialias: AntialiasMode;
```

Defined in: [src/engine/core/graphics.ts:128](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L128)

***

### bloom

```ts
bloom: boolean;
```

Defined in: [src/engine/core/graphics.ts:151](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L151)

Whether bloom may run (needs `postProcessing`; a camera's PostProcessing component must ask for it).

***

### cascadedLights

```ts
cascadedLights: number;
```

Defined in: [src/engine/core/graphics.ts:139](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L139)

How many directional lights with shadows get cascaded shadow maps when `shadowCascades` is
above 1 (a whole number, 1 to 4); further ones get a plain shadow map.

***

### depthOfField

```ts
depthOfField: boolean;
```

Defined in: [src/engine/core/graphics.ts:155](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L155)

Whether depth of field may run (needs `postProcessing`; a camera's PostProcessing component must ask for it).

***

### halfResParticles

```ts
halfResParticles: boolean;
```

Defined in: [src/engine/core/graphics.ts:188](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L188)

Whether particle outputs set to half resolution draw at half resolution (ADR 0673); off, they draw at full
resolution like the rest.

***

### lights2D

```ts
lights2D: Lights2DQuality;
```

Defined in: [src/engine/core/graphics.ts:161](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L161)

2D lighting quality (ADR 0399): light texture scale, shadowed lights, soft shadows, normal maps, layer batches (`LIGHTS_2D_QUALITY`).

***

### lodBias

```ts
lodBias: number;
```

Defined in: [src/engine/core/graphics.ts:168](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L168)

Multiplies every `LODGroup`'s screen-relative height before its level is chosen (ADR 0542 §5; 0.1–5): above 1 keeps
detail longer, below 1 drops it sooner.

***

### lodCrossfade

```ts
lodCrossfade: boolean;
```

Defined in: [src/engine/core/graphics.ts:177](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L177)

Whether `LODGroup`s with `fade: "crossfade"` crossfade between levels (ADR 0542 §4); off, they switch at once.

***

### lodFirstLevel

```ts
lodFirstLevel: number;
```

Defined in: [src/engine/core/graphics.ts:170](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L170)

The most detailed LOD level this tier draws (ADR 0542 §5; a whole number, 0–7): 1 never draws LOD0.

***

### name

```ts
name: string;
```

Defined in: [src/engine/core/graphics.ts:125](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L125)

Shown in menus and used to pick the tier (`Graphics.quality = "High"`). Unique.

***

### occluderBudget

```ts
occluderBudget: number;
```

Defined in: [src/engine/core/graphics.ts:181](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L181)

Occluder triangles rasterised per view (ADR 0543 §5; a whole number, 0–200000).

***

### occlusionBuffer

```ts
occlusionBuffer: OcclusionBufferQuality;
```

Defined in: [src/engine/core/graphics.ts:179](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L179)

The occlusion culling depth buffer (ADR 0543 §5): off, low (256×128) or high (320×180).

***

### occlusionViews

```ts
occlusionViews: number;
```

Defined in: [src/engine/core/graphics.ts:183](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L183)

How many views per frame run occlusion culling (ADR 0543 §4; a whole number, 0–8): 1 is the main camera.

***

### particles

```ts
particles: ParticleQuality;
```

Defined in: [src/engine/core/graphics.ts:159](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L159)

Particle budget (ADR 0057): scales every ParticleSystem's emission rates and bursts by `PARTICLE_SCALE` (not its particle limit).

***

### postProcessing

```ts
postProcessing: boolean;
```

Defined in: [src/engine/core/graphics.ts:149](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L149)

Whether post-processing runs at all (ADR 0051). An effect runs only when a camera's
PostProcessing component asks for it and the tier allows it; `false` turns every effect off.

***

### reflectionProbes

```ts
reflectionProbes: ProbeQualityName;
```

Defined in: [src/engine/core/graphics.ts:157](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L157)

Reflection probe capture resolution (ADR 0054): "off" ignores probes; low/medium/high capture 128/256/512 px per face.

***

### renderScale

```ts
renderScale: number;
```

Defined in: [src/engine/core/graphics.ts:127](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L127)

Rendering resolution as a share of the screen's (0.25–2); the screen's pixel ratio is capped at 2 first.

***

### shaderLevel

```ts
shaderLevel: ShaderLevel;
```

Defined in: [src/engine/core/graphics.ts:144](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L144)

***

### shadowCascades

```ts
shadowCascades: number;
```

Defined in: [src/engine/core/graphics.ts:134](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L134)

Cascaded shadow maps (ADR 0053), 1 to 4 (a whole number). Above 1, the first directional
light with shadows is drawn with cascaded shadow maps following the main camera; 1 is off.

***

### shadowDistance

```ts
shadowDistance: number;
```

Defined in: [src/engine/core/graphics.ts:141](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L141)

How far the shadow cascades reach from the camera, in metres (10–1000).

***

### shadows

```ts
shadows: ShadowQuality;
```

Defined in: [src/engine/core/graphics.ts:129](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L129)

***

### volumetricFog

```ts
volumetricFog: VolumetricFogQuality;
```

Defined in: [src/engine/core/graphics.ts:175](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L175)

Volumetric fog (ADR 0675): off, or the froxel grid a Fog with `volumetric` lights its fog in (`VOLUMETRIC_FOG_GRID`:
low 96×54×32, medium 128×72×48, high 160×90×64).

***

### water

```ts
water: WaterQuality;
```

Defined in: [src/engine/core/graphics.ts:163](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L163)

Water interaction quality (ADR 0663 §4): the wake field's size, disturbers, contact foam and wall impact points (`WATER_QUALITY`).
