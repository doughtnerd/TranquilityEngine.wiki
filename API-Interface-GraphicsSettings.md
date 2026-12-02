# Interface: GraphicsSettings

Defined in: [src/engine/core/graphics.ts:171](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L171)

## Properties

### autoDetect

```ts
autoDetect: boolean;
```

Defined in: [src/engine/core/graphics.ts:177](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L177)

Pick the tier from the GPU on first run, and step down if the frame rate falls short (ADR 0055).

***

### defaultTier

```ts
defaultTier: string;
```

Defined in: [src/engine/core/graphics.ts:175](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L175)

The tier used until the player picks one.

***

### platformDefaults?

```ts
platformDefaults?: Partial<Record<Platform, string>>;
```

Defined in: [src/engine/core/graphics.ts:181](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L181)

Per-platform default tiers (ADR 0050): used instead of `defaultTier` on that platform, until the player picks one. Absent when none is set.

***

### targetFrameRate

```ts
targetFrameRate: number;
```

Defined in: [src/engine/core/graphics.ts:179](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L179)

The frame rate automatic detection aims for (20–240).

***

### tiers

```ts
tiers: QualityTier[];
```

Defined in: [src/engine/core/graphics.ts:173](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L173)

From lowest to highest. At least one.
