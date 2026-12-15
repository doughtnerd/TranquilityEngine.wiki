# Interface: GraphicsSettings

Defined in: [src/engine/core/graphics.ts:267](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L267)

## Properties

### autoDetect

```ts
autoDetect: boolean;
```

Defined in: [src/engine/core/graphics.ts:273](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L273)

Pick the tier from the GPU on first run, and step down if the frame rate falls short (ADR 0055).

***

### defaultTier

```ts
defaultTier: string;
```

Defined in: [src/engine/core/graphics.ts:271](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L271)

The tier used until the player picks one.

***

### platformDefaults?

```ts
platformDefaults?: Partial<Record<Platform, string>>;
```

Defined in: [src/engine/core/graphics.ts:277](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L277)

Per-platform default tiers (ADR 0050): used instead of `defaultTier` on that platform, until the player picks one. Absent when none is set.

***

### targetFrameRate

```ts
targetFrameRate: number;
```

Defined in: [src/engine/core/graphics.ts:275](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L275)

The frame rate automatic detection aims for (20–240).

***

### tiers

```ts
tiers: QualityTier[];
```

Defined in: [src/engine/core/graphics.ts:269](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L269)

From lowest to highest. At least one.
