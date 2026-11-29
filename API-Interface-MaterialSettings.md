# Interface: MaterialSettings

Defined in: [src/engine/scene/material.ts:120](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L120)

A material asset's settings.

## Extends

- `Record`\<`MaterialMapKey`, `string`\>

## Properties

### alphaCutoff

```ts
alphaCutoff: number;
```

Defined in: [src/engine/scene/material.ts:142](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L142)

`mask`: alpha below this is cut out.

***

### alphaMode

```ts
alphaMode: MaterialAlphaMode;
```

Defined in: [src/engine/scene/material.ts:140](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L140)

***

### anisotropy

```ts
anisotropy: number;
```

Defined in: [src/engine/scene/material.ts:166](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L166)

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

Defined in: [src/engine/scene/material.ts:167](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L167)

***

### attenuationColor

```ts
attenuationColor: Color;
```

Defined in: [src/engine/scene/material.ts:146](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L146)

Physical only: the colour light inside a transmissive volume turns after `attenuationDistance` metres (0: no tint).

***

### attenuationDistance

```ts
attenuationDistance: number;
```

Defined in: [src/engine/scene/material.ts:147](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L147)

***

### clearcoat

```ts
clearcoat: number;
```

Defined in: [src/engine/scene/material.ts:152](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L152)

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

Defined in: [src/engine/scene/material.ts:144](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L144)

The clearcoat normal map's strength. Physical only.

***

### clearcoatRoughness

```ts
clearcoatRoughness: number;
```

Defined in: [src/engine/scene/material.ts:153](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L153)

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

Defined in: [src/engine/scene/material.ts:123](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L123)

Base colour; its alpha below 1 makes the material see-through.

***

### doubleSided

```ts
doubleSided: boolean;
```

Defined in: [src/engine/scene/material.ts:171](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L171)

***

### emission

```ts
emission: Color;
```

Defined in: [src/engine/scene/material.ts:133](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L133)

Emitted colour (black: none). Lit only.

***

### emissionIntensity

```ts
emissionIntensity: number;
```

Defined in: [src/engine/scene/material.ts:135](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L135)

Multiplies the emission (above 1 for HDR glow, as glTF's emissive strength). Lit only.

***

### emissionMap

```ts
emissionMap: string;
```

#### Inherited from

`Record.emissionMap`

***

### fog

```ts
fog: boolean;
```

Defined in: [src/engine/scene/material.ts:173](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L173)

Take the World's Fog (ADR 0071).

***

### instancing

```ts
instancing: MaterialInstancing;
```

Defined in: [src/engine/scene/material.ts:179](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L179)

How renderers drawing this material batch (ADR 0108): instanced (default), one thin-instance buffer, or one mesh each.

***

### ior

```ts
ior: number;
```

Defined in: [src/engine/scene/material.ts:161](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L161)

***

### iridescence

```ts
iridescence: number;
```

Defined in: [src/engine/scene/material.ts:163](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L163)

Physical only: thin-film rainbow 0–1 and the film's index of refraction (1–2.333).

***

### iridescenceIOR

```ts
iridescenceIOR: number;
```

Defined in: [src/engine/scene/material.ts:164](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L164)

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

Defined in: [src/engine/scene/material.ts:150](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L150)

***

### iridescenceThicknessMin

```ts
iridescenceThicknessMin: number;
```

Defined in: [src/engine/scene/material.ts:149](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L149)

Physical only: iridescence film thickness range in nanometres (the thickness map picks between them).

***

### keywords

```ts
keywords: Record<string, KeywordValue>;
```

Defined in: [src/engine/scene/material.ts:177](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L177)

Shader graph and shader asset materials: keyword values by name (the rest use their defaults, ADR 0106).

***

### metalness

```ts
metalness: number;
```

Defined in: [src/engine/scene/material.ts:130](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L130)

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

Defined in: [src/engine/scene/material.ts:129](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L129)

Tangent-space normal map (`asset:` path), or empty for none. Lit only.

***

### normalScale

```ts
normalScale: number;
```

Defined in: [src/engine/scene/material.ts:137](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L137)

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

Defined in: [src/engine/scene/material.ts:139](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L139)

The occlusion map's strength, 0–1.

***

### properties

```ts
properties: Record<string, GraphValue>;
```

Defined in: [src/engine/scene/material.ts:175](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L175)

Shader graph materials: values for the graph's properties, by name (the rest use the graph's defaults).

***

### roughness

```ts
roughness: number;
```

Defined in: [src/engine/scene/material.ts:131](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L131)

***

### shader

```ts
shader: MaterialShader;
```

Defined in: [src/engine/scene/material.ts:121](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L121)

***

### sheen

```ts
sheen: number;
```

Defined in: [src/engine/scene/material.ts:155](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L155)

Physical only: cloth-like sheen strength 0–1, its tint and roughness.

***

### sheenColor

```ts
sheenColor: Color;
```

Defined in: [src/engine/scene/material.ts:156](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L156)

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

Defined in: [src/engine/scene/material.ts:157](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L157)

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

Defined in: [src/engine/scene/material.ts:170](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L170)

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

Defined in: [src/engine/scene/material.ts:169](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L169)

Physical only: strength 0–1 and tint of the specular reflection.

***

### specularIntensityMap

```ts
specularIntensityMap: string;
```

#### Inherited from

`Record.specularIntensityMap`

***

### texture

```ts
texture: string;
```

Defined in: [src/engine/scene/material.ts:125](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L125)

Base colour texture (`asset:` path), or empty for none.

***

### thickness

```ts
thickness: number;
```

Defined in: [src/engine/scene/material.ts:160](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L160)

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

Defined in: [src/engine/scene/material.ts:127](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L127)

Texture repeats across the mesh's UVs, `[x, y]`.

***

### transmission

```ts
transmission: number;
```

Defined in: [src/engine/scene/material.ts:159](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/material.ts#L159)

Physical only: how see-through (glass) 0–1, the volume's thickness (>= 0) and index of refraction (1–2.333).

***

### transmissionMap

```ts
transmissionMap: string;
```

#### Inherited from

`Record.transmissionMap`
