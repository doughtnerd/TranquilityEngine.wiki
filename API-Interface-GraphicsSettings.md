# Interface: GraphicsSettings

Defined in: [src/engine/core/graphics.ts:394](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L394)

## Properties

### autoDetect

```ts
autoDetect: boolean;
```

Defined in: [src/engine/core/graphics.ts:400](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L400)

Pick the tier from the GPU on first run, and step down if the frame rate falls short (ADR 0055).

***

### defaultTier

```ts
defaultTier: string;
```

Defined in: [src/engine/core/graphics.ts:398](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L398)

The tier used until the player picks one.

***

### platformDefaults?

```ts
platformDefaults?: Partial<Record<Platform, string>>;
```

Defined in: [src/engine/core/graphics.ts:404](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L404)

Per-platform default tiers (ADR 0050): used instead of `defaultTier` on that platform, until the player picks one. Absent when none is set.

***

### targetFrameRate

```ts
targetFrameRate: number;
```

Defined in: [src/engine/core/graphics.ts:402](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L402)

The frame rate a tier without a `targetFrameRate` of its own aims for (20–240; ADR 0824): dynamic resolution's budget and automatic detection's bar.

***

### textureMipBias?

```ts
textureMipBias?: number;
```

Defined in: [src/engine/core/graphics.ts:409](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L409)

ADR 0780 §1.2: added to every material texture's mip bias (−2…2; Godot's `texture_mipmap_bias`): below 0 sharper,
above 0 softer. Absent reads 0.

***

### tiers

```ts
tiers: QualityTier[];
```

Defined in: [src/engine/core/graphics.ts:396](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L396)

From lowest to highest. At least one.
