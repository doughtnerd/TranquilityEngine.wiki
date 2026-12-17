# Interface: GraphicsSettings

Defined in: [src/engine/core/graphics.ts:357](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L357)

## Properties

### autoDetect

```ts
autoDetect: boolean;
```

Defined in: [src/engine/core/graphics.ts:363](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L363)

Pick the tier from the GPU on first run, and step down if the frame rate falls short (ADR 0055).

***

### defaultTier

```ts
defaultTier: string;
```

Defined in: [src/engine/core/graphics.ts:361](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L361)

The tier used until the player picks one.

***

### platformDefaults?

```ts
platformDefaults?: Partial<Record<Platform, string>>;
```

Defined in: [src/engine/core/graphics.ts:367](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L367)

Per-platform default tiers (ADR 0050): used instead of `defaultTier` on that platform, until the player picks one. Absent when none is set.

***

### targetFrameRate

```ts
targetFrameRate: number;
```

Defined in: [src/engine/core/graphics.ts:365](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L365)

The frame rate automatic detection aims for (20–240).

***

### textureMipBias?

```ts
textureMipBias?: number;
```

Defined in: [src/engine/core/graphics.ts:372](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L372)

ADR 0780 §1.2: added to every material texture's mip bias (−2…2; Godot's `texture_mipmap_bias`): below 0 sharper,
above 0 softer. Absent reads 0.

***

### tiers

```ts
tiers: QualityTier[];
```

Defined in: [src/engine/core/graphics.ts:359](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L359)

From lowest to highest. At least one.
