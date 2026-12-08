# Interface: GraphicsSettings

Defined in: [src/engine/core/graphics.ts:257](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L257)

## Properties

### autoDetect

```ts
autoDetect: boolean;
```

Defined in: [src/engine/core/graphics.ts:263](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L263)

Pick the tier from the GPU on first run, and step down if the frame rate falls short (ADR 0055).

***

### defaultTier

```ts
defaultTier: string;
```

Defined in: [src/engine/core/graphics.ts:261](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L261)

The tier used until the player picks one.

***

### platformDefaults?

```ts
platformDefaults?: Partial<Record<Platform, string>>;
```

Defined in: [src/engine/core/graphics.ts:267](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L267)

Per-platform default tiers (ADR 0050): used instead of `defaultTier` on that platform, until the player picks one. Absent when none is set.

***

### targetFrameRate

```ts
targetFrameRate: number;
```

Defined in: [src/engine/core/graphics.ts:265](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L265)

The frame rate automatic detection aims for (20–240).

***

### tiers

```ts
tiers: QualityTier[];
```

Defined in: [src/engine/core/graphics.ts:259](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L259)

From lowest to highest. At least one.
