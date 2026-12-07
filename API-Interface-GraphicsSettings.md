# Interface: GraphicsSettings

Defined in: [src/engine/core/graphics.ts:226](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L226)

## Properties

### autoDetect

```ts
autoDetect: boolean;
```

Defined in: [src/engine/core/graphics.ts:232](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L232)

Pick the tier from the GPU on first run, and step down if the frame rate falls short (ADR 0055).

***

### defaultTier

```ts
defaultTier: string;
```

Defined in: [src/engine/core/graphics.ts:230](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L230)

The tier used until the player picks one.

***

### platformDefaults?

```ts
platformDefaults?: Partial<Record<Platform, string>>;
```

Defined in: [src/engine/core/graphics.ts:236](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L236)

Per-platform default tiers (ADR 0050): used instead of `defaultTier` on that platform, until the player picks one. Absent when none is set.

***

### targetFrameRate

```ts
targetFrameRate: number;
```

Defined in: [src/engine/core/graphics.ts:234](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L234)

The frame rate automatic detection aims for (20–240).

***

### tiers

```ts
tiers: QualityTier[];
```

Defined in: [src/engine/core/graphics.ts:228](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L228)

From lowest to highest. At least one.
