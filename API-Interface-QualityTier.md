# Interface: QualityTier

Defined in: [src/engine/core/graphics.ts:81](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L81)

One quality tier.

## Properties

### ambientOcclusion

```ts
ambientOcclusion: AOQuality;
```

Defined in: [src/engine/core/graphics.ts:111](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L111)

The ambient occlusion quality allowed (needs `postProcessing`; "off" disallows it).

***

### anisotropy

```ts
anisotropy: number;
```

Defined in: [src/engine/core/graphics.ts:101](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L101)

Texture filtering at grazing angles: 1 (off) to 16, capped at what the GPU supports.

***

### antialias

```ts
antialias: AntialiasMode;
```

Defined in: [src/engine/core/graphics.ts:86](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L86)

***

### bloom

```ts
bloom: boolean;
```

Defined in: [src/engine/core/graphics.ts:109](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L109)

Whether bloom may run (needs `postProcessing`; a camera's PostProcessing component must ask for it).

***

### cascadedLights

```ts
cascadedLights: number;
```

Defined in: [src/engine/core/graphics.ts:97](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L97)

How many directional lights with shadows get cascaded shadow maps when `shadowCascades` is
above 1 (a whole number, 1 to 4); further ones get a plain shadow map.

***

### depthOfField

```ts
depthOfField: boolean;
```

Defined in: [src/engine/core/graphics.ts:113](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L113)

Whether depth of field may run (needs `postProcessing`; a camera's PostProcessing component must ask for it).

***

### lights2D

```ts
lights2D: Lights2DQuality;
```

Defined in: [src/engine/core/graphics.ts:119](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L119)

2D lighting quality (ADR 0399): light texture scale, shadowed lights, soft shadows, normal maps, layer batches (`LIGHTS_2D_QUALITY`).

***

### lodBias

```ts
lodBias: number;
```

Defined in: [src/engine/core/graphics.ts:124](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L124)

Multiplies every `LODGroup`'s screen-relative height before its level is chosen (ADR 0542 §5; 0.1–5): above 1 keeps
detail longer, below 1 drops it sooner.

***

### lodCrossfade

```ts
lodCrossfade: boolean;
```

Defined in: [src/engine/core/graphics.ts:128](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L128)

Whether `LODGroup`s with `fade: "crossfade"` crossfade between levels (ADR 0542 §4); off, they switch at once.

***

### lodFirstLevel

```ts
lodFirstLevel: number;
```

Defined in: [src/engine/core/graphics.ts:126](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L126)

The most detailed LOD level this tier draws (ADR 0542 §5; a whole number, 0–7): 1 never draws LOD0.

***

### name

```ts
name: string;
```

Defined in: [src/engine/core/graphics.ts:83](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L83)

Shown in menus and used to pick the tier (`Graphics.quality = "High"`). Unique.

***

### occluderBudget

```ts
occluderBudget: number;
```

Defined in: [src/engine/core/graphics.ts:132](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L132)

Occluder triangles rasterised per view (ADR 0543 §5; a whole number, 0–200000).

***

### occlusionBuffer

```ts
occlusionBuffer: OcclusionBufferQuality;
```

Defined in: [src/engine/core/graphics.ts:130](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L130)

The occlusion culling depth buffer (ADR 0543 §5): off, low (256×128) or high (320×180).

***

### occlusionViews

```ts
occlusionViews: number;
```

Defined in: [src/engine/core/graphics.ts:134](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L134)

How many views per frame run occlusion culling (ADR 0543 §4; a whole number, 0–8): 1 is the main camera.

***

### particles

```ts
particles: ParticleQuality;
```

Defined in: [src/engine/core/graphics.ts:117](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L117)

Particle budget (ADR 0057): scales every ParticleSystem's emission rates and bursts by `PARTICLE_SCALE` (not its particle limit).

***

### postProcessing

```ts
postProcessing: boolean;
```

Defined in: [src/engine/core/graphics.ts:107](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L107)

Whether post-processing runs at all (ADR 0051). An effect runs only when a camera's
PostProcessing component asks for it and the tier allows it; `false` turns every effect off.

***

### reflectionProbes

```ts
reflectionProbes: ProbeQualityName;
```

Defined in: [src/engine/core/graphics.ts:115](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L115)

Reflection probe capture resolution (ADR 0054): "off" ignores probes; low/medium/high capture 128/256/512 px per face.

***

### renderScale

```ts
renderScale: number;
```

Defined in: [src/engine/core/graphics.ts:85](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L85)

Rendering resolution as a share of the screen's (0.25–2); the screen's pixel ratio is capped at 2 first.

***

### shaderLevel

```ts
shaderLevel: ShaderLevel;
```

Defined in: [src/engine/core/graphics.ts:102](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L102)

***

### shadowCascades

```ts
shadowCascades: number;
```

Defined in: [src/engine/core/graphics.ts:92](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L92)

Cascaded shadow maps (ADR 0053), 1 to 4 (a whole number). Above 1, the first directional
light with shadows is drawn with cascaded shadow maps following the main camera; 1 is off.

***

### shadowDistance

```ts
shadowDistance: number;
```

Defined in: [src/engine/core/graphics.ts:99](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L99)

How far the shadow cascades reach from the camera, in metres (10–1000).

***

### shadows

```ts
shadows: ShadowQuality;
```

Defined in: [src/engine/core/graphics.ts:87](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L87)
