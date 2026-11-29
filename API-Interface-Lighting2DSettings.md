# Interface: Lighting2DSettings

Defined in: [src/engine/render/lights2D/settings.ts:35](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/lights2D/settings.ts#L35)

## Properties

### blendStyles

```ts
blendStyles: LightBlendStyle[];
```

Defined in: [src/engine/render/lights2D/settings.ts:37](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/lights2D/settings.ts#L37)

1 to `MAX_BLEND_STYLES` styles; lights name one, the first when they name none that exists.

***

### shadowLayers

```ts
shadowLayers: string[];
```

Defined in: [src/engine/render/lights2D/settings.ts:42](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/render/lights2D/settings.ts#L42)

Shadow layers (ADR 0415): names lights' and casters' `shadowMask` take. A caster shadows a light when their masks
share a layer, or either mask is empty (every layer). At least one; default `["Default"]`.
