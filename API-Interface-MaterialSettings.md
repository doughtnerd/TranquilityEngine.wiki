# Interface: MaterialSettings

Defined in: [src/engine/scene/material.ts:186](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L186)

A material asset's settings.

## Extends

- `Record`\<`MaterialMapKey`, `string`\>
- `SurfaceAuthoring`

## Properties

### alphaCutoff

```ts
alphaCutoff: number;
```

Defined in: [src/engine/scene/material.ts:208](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L208)

`cutout` (and hair, and blended surfaces with `depthPrepass`): alpha below this is cut out.

***

### alphaMode

```ts
alphaMode: MaterialAlphaMode;
```

Defined in: [src/engine/scene/material.ts:206](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L206)

***

### anisotropy

```ts
anisotropy: number;
```

Defined in: [src/engine/scene/material.ts:232](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L232)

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

Defined in: [src/engine/scene/material.ts:233](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L233)

***

### attenuationColor

```ts
attenuationColor: Color;
```

Defined in: [src/engine/scene/material.ts:212](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L212)

Physical only: the colour light inside a transmissive volume turns after `attenuationDistance` metres (0: no tint).

***

### attenuationDistance

```ts
attenuationDistance: number;
```

Defined in: [src/engine/scene/material.ts:213](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L213)

***

### backThenFront

```ts
backThenFront: boolean;
```

Defined in: [src/engine/scene/surfaceSettings.ts:44](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/surfaceSettings.ts#L44)

ADR 0785 §7 (HDRP's "Back Then Front Rendering"): a double-sided transparent surface draws its back faces, then its
front faces. Cleared where `depthPrepass` is on (the prepass writes the front faces' depth, hiding the back ones).

#### Inherited from

`SurfaceAuthoring.backThenFront`

***

### blendMode

```ts
blendMode: SurfaceBlendMode;
```

Defined in: [src/engine/scene/surfaceSettings.ts:37](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/surfaceSettings.ts#L37)

Transparent only: how it combines with what is behind it.

#### Inherited from

`SurfaceAuthoring.blendMode`

***

### clearcoat

```ts
clearcoat: number;
```

Defined in: [src/engine/scene/material.ts:218](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L218)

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

Defined in: [src/engine/scene/material.ts:210](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L210)

The clearcoat normal map's strength. Physical only.

***

### clearcoatRoughness

```ts
clearcoatRoughness: number;
```

Defined in: [src/engine/scene/material.ts:219](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L219)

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

Defined in: [src/engine/scene/material.ts:189](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L189)

Base colour; its alpha below 1 makes the material see-through.

***

### corneaIOR

```ts
corneaIOR: number;
```

Defined in: [src/engine/scene/material.ts:281](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L281)

***

### corneaRoughness

```ts
corneaRoughness: number;
```

Defined in: [src/engine/scene/material.ts:282](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L282)

***

### curvatureMap

```ts
curvatureMap: string;
```

#### Inherited from

`Record.curvatureMap`

***

### depthPrepass

```ts
depthPrepass: boolean;
```

Defined in: [src/engine/scene/surfaceSettings.ts:39](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/surfaceSettings.ts#L39)

Transparent only: pixels at or above the cutoff draw into the geometry pass and the shadow maps.

#### Inherited from

`SurfaceAuthoring.depthPrepass`

***

### diffusionProfile

```ts
diffusionProfile: string;
```

Defined in: [src/engine/scene/material.ts:266](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L266)

Skin, eye (its sclera) and subsurface (ADR 0785 §5.2): the diffusion profile asset (`*.diffusion.json`, or a built-in
`builtin:diffusion/…`). Empty: a skin or eye material scatters by its inline `scatteringColor` and
`scatteringRadius` (an anonymous profile, as before profiles); a subsurface material by the built-in Skin profile.
A profile's `ior` sets the material's F0 unless `specularIntensity` is away from the shader's default.

***

### doubleSided

```ts
doubleSided: boolean;
```

Defined in: [src/engine/scene/material.ts:292](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L292)

***

### emission

```ts
emission: Color;
```

Defined in: [src/engine/scene/material.ts:199](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L199)

Emitted colour (black: none). Lit only.

***

### emissionIntensity

```ts
emissionIntensity: number;
```

Defined in: [src/engine/scene/material.ts:201](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L201)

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

Defined in: [src/engine/scene/material.ts:294](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L294)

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

Defined in: [src/engine/scene/material.ts:290](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L290)

Lit and physical (ADR 0691 §1): how far the deepest point of `heightMap` shifts the UVs, in UV units (Babylon's
parallax scale), and how the height map draws. `parallax` applies only with a height map (`parallaxMode`).

***

### instancing

```ts
instancing: MaterialInstancing;
```

Defined in: [src/engine/scene/material.ts:300](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L300)

How renderers drawing this material batch (ADR 0108): instanced (default), one thin-instance buffer, or one mesh each.

***

### ior

```ts
ior: number;
```

Defined in: [src/engine/scene/material.ts:227](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L227)

***

### iridescence

```ts
iridescence: number;
```

Defined in: [src/engine/scene/material.ts:229](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L229)

Physical only: thin-film rainbow 0–1 and the film's index of refraction (1–2.333).

***

### iridescenceIOR

```ts
iridescenceIOR: number;
```

Defined in: [src/engine/scene/material.ts:230](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L230)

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

Defined in: [src/engine/scene/material.ts:216](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L216)

***

### iridescenceThicknessMin

```ts
iridescenceThicknessMin: number;
```

Defined in: [src/engine/scene/material.ts:215](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L215)

Physical only: iridescence film thickness range in nanometres (the thickness map picks between them).

***

### irisDepth

```ts
irisDepth: number;
```

Defined in: [src/engine/scene/material.ts:279](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L279)

***

### irisRadius

```ts
irisRadius: number;
```

Defined in: [src/engine/scene/material.ts:278](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L278)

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

Defined in: [src/engine/scene/material.ts:298](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L298)

Shader graph and shader asset materials: keyword values by name (the rest use their defaults, ADR 0106).

***

### limbalRingColor

```ts
limbalRingColor: Color;
```

Defined in: [src/engine/scene/material.ts:285](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L285)

***

### limbalRingWidth

```ts
limbalRingWidth: number;
```

Defined in: [src/engine/scene/material.ts:284](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L284)

Eye only: the limbal ring (the dark band at the iris's edge), its half-width in iris radii (0–1) and colour.

***

### lobeMix

```ts
lobeMix: number;
```

Defined in: [src/engine/scene/material.ts:259](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L259)

Skin only: the second specular lobe's share, 0–1 (Unreal's dual-lobe skin specular).

***

### metalness

```ts
metalness: number;
```

Defined in: [src/engine/scene/material.ts:196](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L196)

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

Defined in: [src/engine/scene/material.ts:195](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L195)

Tangent-space normal map (`asset:` path), or empty for none. Lit only.

***

### normalScale

```ts
normalScale: number;
```

Defined in: [src/engine/scene/material.ts:203](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L203)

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

Defined in: [src/engine/scene/material.ts:205](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L205)

The occlusion map's strength, 0–1.

***

### parallax

```ts
parallax: MaterialParallax;
```

Defined in: [src/engine/scene/material.ts:291](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L291)

***

### primaryRoughness

```ts
primaryRoughness: number;
```

Defined in: [src/engine/scene/material.ts:244](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L244)

***

### primaryShift

```ts
primaryShift: number;
```

Defined in: [src/engine/scene/material.ts:242](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L242)

Hair only (ADR 0691): the primary (R, untinted) and secondary (TRT, tinted) highlights' shift along the strand
(the cuticle tilt, in radians of the longitudinal angle; R negative, TRT the other way) and roughness. Hair also
reads `transmission` (the backlit glow, TT; hair's default 0.5) and `alphaCutoff` (always cut out; hashed with TAA).

***

### properties

```ts
properties: Record<string, GraphValue>;
```

Defined in: [src/engine/scene/material.ts:296](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L296)

Shader graph materials: values for the graph's properties, by name (the rest use the graph's defaults).

***

### pupilScale

```ts
pupilScale: number;
```

Defined in: [src/engine/scene/material.ts:280](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L280)

***

### reactive

```ts
reactive: number;
```

Defined in: [src/engine/scene/surfaceSettings.ts:51](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/surfaceSettings.ts#L51)

ADR 0780 §1.4, 0–1: how much the temporal upscaler trusts this frame over its history where the surface draws
(`Surface.reactive`). 0, the default, leaves it to the upscaler.

#### Inherited from

`SurfaceAuthoring.reactive`

***

### renderPriority

```ts
renderPriority: number;
```

Defined in: [src/engine/scene/surfaceSettings.ts:46](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/surfaceSettings.ts#L46)

Sorts within its queue before distance; higher draws later. Whole, −128…127.

#### Inherited from

`SurfaceAuthoring.renderPriority`

***

### rimTint

```ts
rimTint: Color;
```

Defined in: [src/engine/scene/material.ts:247](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L247)

Hair only: tint of the backlit glow (TT).

***

### roughness

```ts
roughness: number;
```

Defined in: [src/engine/scene/material.ts:197](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L197)

***

### scatteringColor

```ts
scatteringColor: Color;
```

Defined in: [src/engine/scene/material.ts:254](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L254)

Skin only (ADR 0691 §2): how far each of red, green and blue scatters under the surface, as a tint (linear 0–1 per
channel times `scatteringRadius`), and that radius in millimetres. Skin also reads `specularIntensity` (skin's
default 0.7: F0 0.028), `secondaryRoughness` (its second specular lobe; skin's default 0.6), `thicknessMap` and
the skin maps (`specularMap`, `curvatureMap`).

***

### scatteringRadius

```ts
scatteringRadius: number;
```

Defined in: [src/engine/scene/material.ts:255](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L255)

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

Defined in: [src/engine/scene/material.ts:245](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L245)

***

### secondaryShift

```ts
secondaryShift: number;
```

Defined in: [src/engine/scene/material.ts:243](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L243)

***

### shader

```ts
shader: MaterialShader;
```

Defined in: [src/engine/scene/material.ts:187](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L187)

***

### sheen

```ts
sheen: number;
```

Defined in: [src/engine/scene/material.ts:221](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L221)

Physical only: cloth-like sheen strength 0–1, its tint and roughness.

***

### sheenColor

```ts
sheenColor: Color;
```

Defined in: [src/engine/scene/material.ts:222](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L222)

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

Defined in: [src/engine/scene/material.ts:223](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L223)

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

Defined in: [src/engine/scene/material.ts:236](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L236)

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

Defined in: [src/engine/scene/material.ts:235](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L235)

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

### subsurfaceMask

```ts
subsurfaceMask: number;
```

Defined in: [src/engine/scene/material.ts:268](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L268)

Subsurface only: how much of the blur applies, 0–1 (times `subsurfaceMaskMap`'s red).

***

### subsurfaceMaskMap

```ts
subsurfaceMaskMap: string;
```

#### Inherited from

`Record.subsurfaceMaskMap`

***

### subsurfaceMode

```ts
subsurfaceMode: SubsurfaceMode;
```

Defined in: [src/engine/scene/material.ts:270](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L270)

Subsurface only: scattered and transmitted, or transmitted only.

***

### texture

```ts
texture: string;
```

Defined in: [src/engine/scene/material.ts:191](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L191)

Base colour texture (`asset:` path), or empty for none.

***

### thickness

```ts
thickness: number;
```

Defined in: [src/engine/scene/material.ts:226](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L226)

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

Defined in: [src/engine/scene/material.ts:193](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L193)

Texture repeats across the mesh's UVs, `[x, y]`.

***

### translucency

```ts
translucency: number;
```

Defined in: [src/engine/scene/material.ts:257](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L257)

Skin only: light through thin parts (Babylon's translucency, tinted by `scatteringColor`), 0–1.

***

### transmission

```ts
transmission: number;
```

Defined in: [src/engine/scene/material.ts:225](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L225)

Physical only: how see-through (glass) 0–1, the volume's thickness (>= 0) and index of refraction (1–2.333).

***

### transmissionMap

```ts
transmissionMap: string;
```

#### Inherited from

`Record.transmissionMap`
