# Interface: GraphicsSettings

Defined in: [src/engine/core/graphics.ts:387](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L387)

## Properties

### autoDetect

```ts
autoDetect: boolean;
```

Defined in: [src/engine/core/graphics.ts:393](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L393)

Pick the tier from the GPU on first run, and step down if the frame rate falls short (ADR 0055).

***

### defaultTier

```ts
defaultTier: string;
```

Defined in: [src/engine/core/graphics.ts:391](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L391)

The tier used until the player picks one.

***

### platformDefaults?

```ts
platformDefaults?: Partial<Record<Platform, string>>;
```

Defined in: [src/engine/core/graphics.ts:397](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L397)

Per-platform default tiers (ADR 0050): used instead of `defaultTier` on that platform, until the player picks one. Absent when none is set.

***

### targetFrameRate

```ts
targetFrameRate: number;
```

Defined in: [src/engine/core/graphics.ts:395](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L395)

The frame rate automatic detection aims for (20–240).

***

### textureMipBias?

```ts
textureMipBias?: number;
```

Defined in: [src/engine/core/graphics.ts:402](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L402)

ADR 0780 §1.2: added to every material texture's mip bias (−2…2; Godot's `texture_mipmap_bias`): below 0 sharper,
above 0 softer. Absent reads 0.

***

### tiers

```ts
tiers: QualityTier[];
```

Defined in: [src/engine/core/graphics.ts:389](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L389)

From lowest to highest. At least one.
