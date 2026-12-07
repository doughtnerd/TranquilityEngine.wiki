# Interface: MaterialSettings

Defined in: [src/engine/scene/material.ts:159](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L159)

A material asset's settings.

## Extends

- `Record`\<`MaterialMapKey`, `string`\>

## Properties

### alphaCutoff

```ts
alphaCutoff: number;
```

Defined in: [src/engine/scene/material.ts:181](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L181)

`mask`: alpha below this is cut out.

***

### alphaMode

```ts
alphaMode: MaterialAlphaMode;
```

Defined in: [src/engine/scene/material.ts:179](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L179)

***

### anisotropy

```ts
anisotropy: number;
```

Defined in: [src/engine/scene/material.ts:205](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L205)

Physical only: brushed-metal stretch 0–1 and its rotation in degrees.

***

### anisotropyMap

```ts
anisotropyMap: string;
```

#### Inherited from

`Record.anisotropyMap`

***

### anisotropyRotation

```ts
anisotropyRotation: number;
```

Defined in: [src/engine/scene/material.ts:206](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L206)

***

### attenuationColor

```ts
attenuationColor: Color;
```

Defined in: [src/engine/scene/material.ts:185](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L185)

Physical only: the colour light inside a transmissive volume turns after `attenuationDistance` metres (0: no tint).

***

### attenuationDistance

```ts
attenuationDistance: number;
```

Defined in: [src/engine/scene/material.ts:186](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L186)

***

### clearcoat

```ts
clearcoat: number;
```

Defined in: [src/engine/scene/material.ts:191](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L191)

Physical only: clear lacquer layer strength, 0–1, and its roughness.

***

### clearcoatMap

```ts
clearcoatMap: string;
```

#### Inherited from

`Record.clearcoatMap`

***

### clearcoatNormalMap

```ts
clearcoatNormalMap: string;
```

#### Inherited from

`Record.clearcoatNormalMap`

***

### clearcoatNormalScale

```ts
clearcoatNormalScale: number;
```

Defined in: [src/engine/scene/material.ts:183](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L183)

The clearcoat normal map's strength. Physical only.

***

### clearcoatRoughness

```ts
clearcoatRoughness: number;
```

Defined in: [src/engine/scene/material.ts:192](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L192)

***

### clearcoatRoughnessMap

```ts
clearcoatRoughnessMap: string;
```

#### Inherited from

`Record.clearcoatRoughnessMap`

***

### color

```ts
color: Color;
```

Defined in: [src/engine/scene/material.ts:162](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L162)

Base colour; its alpha below 1 makes the material see-through.

***

### corneaIOR

```ts
corneaIOR: number;
```

Defined in: [src/engine/scene/material.ts:243](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L243)

***

### corneaRoughness

```ts
corneaRoughness: number;
```

Defined in: [src/engine/scene/material.ts:244](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L244)

***

### curvatureMap

```ts
curvatureMap: string;
```

#### Inherited from

`Record.curvatureMap`

***

### doubleSided

```ts
doubleSided: boolean;
```

Defined in: [src/engine/scene/material.ts:254](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L254)

***

### emission

```ts
emission: Color;
```

Defined in: [src/engine/scene/material.ts:172](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L172)

Emitted colour (black: none). Lit only.

***

### emissionIntensity

```ts
emissionIntensity: number;
```

Defined in: [src/engine/scene/material.ts:174](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L174)

Multiplies the emission (above 1 for HDR glow, as glTF's emissive strength). Lit only.

***

### emissionMap

```ts
emissionMap: string;
```

#### Inherited from

`Record.emissionMap`

***

### flowMap

```ts
flowMap: string;
```

#### Inherited from

`Record.flowMap`

***

### fog

```ts
fog: boolean;
```

Defined in: [src/engine/scene/material.ts:256](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L256)

Take the World's Fog (ADR 0071).

***

### heightMap

```ts
heightMap: string;
```

#### Inherited from

`Record.heightMap`

***

### heightScale

```ts
heightScale: number;
```

Defined in: [src/engine/scene/material.ts:252](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L252)

Lit and physical (ADR 0691 §1): how far the deepest point of `heightMap` shifts the UVs, in UV units (Babylon's
parallax scale), and how the height map draws. `parallax` applies only with a height map (`parallaxMode`).

***

### instancing

```ts
instancing: MaterialInstancing;
```

Defined in: [src/engine/scene/material.ts:262](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L262)

How renderers drawing this material batch (ADR 0108): instanced (default), one thin-instance buffer, or one mesh each.

***

### ior

```ts
ior: number;
```

Defined in: [src/engine/scene/material.ts:200](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L200)

***

### iridescence

```ts
iridescence: number;
```

Defined in: [src/engine/scene/material.ts:202](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L202)

Physical only: thin-film rainbow 0–1 and the film's index of refraction (1–2.333).

***

### iridescenceIOR

```ts
iridescenceIOR: number;
```

Defined in: [src/engine/scene/material.ts:203](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L203)

***

### iridescenceMap

```ts
iridescenceMap: string;
```

#### Inherited from

`Record.iridescenceMap`

***

### iridescenceThicknessMap

```ts
iridescenceThicknessMap: string;
```

#### Inherited from

`Record.iridescenceThicknessMap`

***

### iridescenceThicknessMax

```ts
iridescenceThicknessMax: number;
```

Defined in: [src/engine/scene/material.ts:189](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L189)

***

### iridescenceThicknessMin

```ts
iridescenceThicknessMin: number;
```

Defined in: [src/engine/scene/material.ts:188](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L188)

Physical only: iridescence film thickness range in nanometres (the thickness map picks between them).

***

### irisDepth

```ts
irisDepth: number;
```

Defined in: [src/engine/scene/material.ts:241](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L241)

***

### irisRadius

```ts
irisRadius: number;
```

Defined in: [src/engine/scene/material.ts:240](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L240)

Eye only (ADR 0691 §4): the iris's radius in UV units around the pupil (UV 0.5, 0.5), 0–0.5; the depth of the iris
plane behind the cornea's apex in millimetres (the view refracts onto it); the pupil's scale (> 1 wider); the
cornea's index of refraction (1–2.333) and roughness (its clear coat), 0–1. The eye also reads the skin fields for
its sclera (with a lighter profile by default: `scatteringColor` #e6b0a0, `scatteringRadius` 1), and the
`irisTexture` and `scleraTexture` maps.

***

### irisTexture

```ts
irisTexture: string;
```

#### Inherited from

`Record.irisTexture`

***

### keywords

```ts
keywords: Record<string, KeywordValue>;
```

Defined in: [src/engine/scene/material.ts:260](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L260)

Shader graph and shader asset materials: keyword values by name (the rest use their defaults, ADR 0106).

***

### limbalRingColor

```ts
limbalRingColor: Color;
```

Defined in: [src/engine/scene/material.ts:247](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L247)

***

### limbalRingWidth

```ts
limbalRingWidth: number;
```

Defined in: [src/engine/scene/material.ts:246](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L246)

Eye only: the limbal ring (the dark band at the iris's edge), its half-width in iris radii (0–1) and colour.

***

### lobeMix

```ts
lobeMix: number;
```

Defined in: [src/engine/scene/material.ts:232](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L232)

Skin only: the second specular lobe's share, 0–1 (Unreal's dual-lobe skin specular).

***

### metalness

```ts
metalness: number;
```

Defined in: [src/engine/scene/material.ts:169](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L169)

***

### metalRoughMap

```ts
metalRoughMap: string;
```

#### Inherited from

`Record.metalRoughMap`

***

### normalMap

```ts
normalMap: string;
```

Defined in: [src/engine/scene/material.ts:168](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L168)

Tangent-space normal map (`asset:` path), or empty for none. Lit only.

***

### normalScale

```ts
normalScale: number;
```

Defined in: [src/engine/scene/material.ts:176](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L176)

The normal map's strength.

***

### occlusionMap

```ts
occlusionMap: string;
```

#### Inherited from

`Record.occlusionMap`

***

### occlusionStrength

```ts
occlusionStrength: number;
```

Defined in: [src/engine/scene/material.ts:178](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L178)

The occlusion map's strength, 0–1.

***

### parallax

```ts
parallax: MaterialParallax;
```

Defined in: [src/engine/scene/material.ts:253](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L253)

***

### primaryRoughness

```ts
primaryRoughness: number;
```

Defined in: [src/engine/scene/material.ts:217](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L217)

***

### primaryShift

```ts
primaryShift: number;
```

Defined in: [src/engine/scene/material.ts:215](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L215)

Hair only (ADR 0691): the primary (R, untinted) and secondary (TRT, tinted) highlights' shift along the strand
(the cuticle tilt, in radians of the longitudinal angle; R negative, TRT the other way) and roughness. Hair also
reads `transmission` (the backlit glow, TT; hair's default 0.5) and `alphaCutoff` (always cut out; hashed with TAA).

***

### properties

```ts
properties: Record<string, GraphValue>;
```

Defined in: [src/engine/scene/material.ts:258](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L258)

Shader graph materials: values for the graph's properties, by name (the rest use the graph's defaults).

***

### pupilScale

```ts
pupilScale: number;
```

Defined in: [src/engine/scene/material.ts:242](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L242)

***

### rimTint

```ts
rimTint: Color;
```

Defined in: [src/engine/scene/material.ts:220](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L220)

Hair only: tint of the backlit glow (TT).

***

### roughness

```ts
roughness: number;
```

Defined in: [src/engine/scene/material.ts:170](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L170)

***

### scatteringColor

```ts
scatteringColor: Color;
```

Defined in: [src/engine/scene/material.ts:227](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L227)

Skin only (ADR 0691 §2): how far each of red, green and blue scatters under the surface, as a tint (linear 0–1 per
channel times `scatteringRadius`), and that radius in millimetres. Skin also reads `specularIntensity` (skin's
default 0.7: F0 0.028), `secondaryRoughness` (its second specular lobe; skin's default 0.6), `thicknessMap` and
the skin maps (`specularMap`, `curvatureMap`).

***

### scatteringRadius

```ts
scatteringRadius: number;
```

Defined in: [src/engine/scene/material.ts:228](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L228)

***

### scleraTexture

```ts
scleraTexture: string;
```

#### Inherited from

`Record.scleraTexture`

***

### secondaryRoughness

```ts
secondaryRoughness: number;
```

Defined in: [src/engine/scene/material.ts:218](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L218)

***

### secondaryShift

```ts
secondaryShift: number;
```

Defined in: [src/engine/scene/material.ts:216](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L216)

***

### shader

```ts
shader: MaterialShader;
```

Defined in: [src/engine/scene/material.ts:160](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L160)

***

### sheen

```ts
sheen: number;
```

Defined in: [src/engine/scene/material.ts:194](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L194)

Physical only: cloth-like sheen strength 0–1, its tint and roughness.

***

### sheenColor

```ts
sheenColor: Color;
```

Defined in: [src/engine/scene/material.ts:195](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L195)

***

### sheenColorMap

```ts
sheenColorMap: string;
```

#### Inherited from

`Record.sheenColorMap`

***

### sheenRoughness

```ts
sheenRoughness: number;
```

Defined in: [src/engine/scene/material.ts:196](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L196)

***

### sheenRoughnessMap

```ts
sheenRoughnessMap: string;
```

#### Inherited from

`Record.sheenRoughnessMap`

***

### specularColor

```ts
specularColor: Color;
```

Defined in: [src/engine/scene/material.ts:209](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L209)

***

### specularColorMap

```ts
specularColorMap: string;
```

#### Inherited from

`Record.specularColorMap`

***

### specularIntensity

```ts
specularIntensity: number;
```

Defined in: [src/engine/scene/material.ts:208](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L208)

Physical only: strength 0–1 and tint of the specular reflection.

***

### specularIntensityMap

```ts
specularIntensityMap: string;
```

#### Inherited from

`Record.specularIntensityMap`

***

### specularMap

```ts
specularMap: string;
```

#### Inherited from

`Record.specularMap`

***

### texture

```ts
texture: string;
```

Defined in: [src/engine/scene/material.ts:164](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L164)

Base colour texture (`asset:` path), or empty for none.

***

### thickness

```ts
thickness: number;
```

Defined in: [src/engine/scene/material.ts:199](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L199)

***

### thicknessMap

```ts
thicknessMap: string;
```

#### Inherited from

`Record.thicknessMap`

***

### tiling

```ts
tiling: [number, number];
```

Defined in: [src/engine/scene/material.ts:166](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L166)

Texture repeats across the mesh's UVs, `[x, y]`.

***

### translucency

```ts
translucency: number;
```

Defined in: [src/engine/scene/material.ts:230](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L230)

Skin only: light through thin parts (Babylon's translucency, tinted by `scatteringColor`), 0–1.

***

### transmission

```ts
transmission: number;
```

Defined in: [src/engine/scene/material.ts:198](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L198)

Physical only: how see-through (glass) 0–1, the volume's thickness (>= 0) and index of refraction (1–2.333).

***

### transmissionMap

```ts
transmissionMap: string;
```

#### Inherited from

`Record.transmissionMap`
