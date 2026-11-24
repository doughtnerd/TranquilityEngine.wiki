# Interface: QualityTier

Defined in: [src/engine/core/graphics.ts:54](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L54)

One quality tier.

## Properties

### ambientOcclusion

```ts
ambientOcclusion: AOQuality;
```

Defined in: [src/engine/core/graphics.ts:84](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L84)

The ambient occlusion quality allowed (needs `postProcessing`; "off" disallows it).

***

### anisotropy

```ts
anisotropy: number;
```

Defined in: [src/engine/core/graphics.ts:74](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L74)

Texture filtering at grazing angles: 1 (off) to 16, capped at what the GPU supports.

***

### antialias

```ts
antialias: AntialiasMode;
```

Defined in: [src/engine/core/graphics.ts:59](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L59)

***

### bloom

```ts
bloom: boolean;
```

Defined in: [src/engine/core/graphics.ts:82](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L82)

Whether bloom may run (needs `postProcessing`; a camera's PostProcessing component must ask for it).

***

### cascadedLights

```ts
cascadedLights: number;
```

Defined in: [src/engine/core/graphics.ts:70](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L70)

How many directional lights with shadows get cascaded shadow maps when `shadowCascades` is
above 1 (a whole number, 1 to 4); further ones get a plain shadow map.

***

### depthOfField

```ts
depthOfField: boolean;
```

Defined in: [src/engine/core/graphics.ts:86](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L86)

Whether depth of field may run (needs `postProcessing`; a camera's PostProcessing component must ask for it).

***

### name

```ts
name: string;
```

Defined in: [src/engine/core/graphics.ts:56](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L56)

Shown in menus and used to pick the tier (`Graphics.quality = "High"`). Unique.

***

### particles

```ts
particles: ParticleQuality;
```

Defined in: [src/engine/core/graphics.ts:90](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L90)

Particle budget (ADR 0057): scales every ParticleSystem's emission and max particles by `PARTICLE_SCALE`.

***

### postProcessing

```ts
postProcessing: boolean;
```

Defined in: [src/engine/core/graphics.ts:80](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L80)

Whether post-processing runs at all (ADR 0051). An effect runs only when a camera's
PostProcessing component asks for it and the tier allows it; `false` turns every effect off.

***

### reflectionProbes

```ts
reflectionProbes: ProbeQualityName;
```

Defined in: [src/engine/core/graphics.ts:88](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L88)

Reflection probe capture resolution (ADR 0054): "off" ignores probes; low/medium/high capture 128/256/512 px per face.

***

### renderScale

```ts
renderScale: number;
```

Defined in: [src/engine/core/graphics.ts:58](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L58)

Rendering resolution as a share of the screen's (0.25–2); the screen's pixel ratio is capped at 2 first.

***

### shaderLevel

```ts
shaderLevel: ShaderLevel;
```

Defined in: [src/engine/core/graphics.ts:75](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L75)

***

### shadowCascades

```ts
shadowCascades: number;
```

Defined in: [src/engine/core/graphics.ts:65](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L65)

Cascaded shadow maps (ADR 0053), 1 to 4 (a whole number). Above 1, the first directional
light with shadows is drawn with cascaded shadow maps following the main camera; 1 is off.

***

### shadowDistance

```ts
shadowDistance: number;
```

Defined in: [src/engine/core/graphics.ts:72](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L72)

How far the shadow cascades reach from the camera, in metres (10–1000).

***

### shadows

```ts
shadows: ShadowQuality;
```

Defined in: [src/engine/core/graphics.ts:60](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L60)
