# Interface: GraphicsSettings

Defined in: [src/engine/core/graphics.ts:93](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L93)

## Properties

### autoDetect

```ts
autoDetect: boolean;
```

Defined in: [src/engine/core/graphics.ts:99](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L99)

Pick the tier from the GPU on first run, and step down if the frame rate falls short (ADR 0055).

***

### defaultTier

```ts
defaultTier: string;
```

Defined in: [src/engine/core/graphics.ts:97](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L97)

The tier used until the player picks one.

***

### platformDefaults?

```ts
platformDefaults?: Partial<Record<Platform, string>>;
```

Defined in: [src/engine/core/graphics.ts:103](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L103)

Per-platform default tiers (ADR 0050): used instead of `defaultTier` on that platform, until the player picks one. Absent when none is set.

***

### targetFrameRate

```ts
targetFrameRate: number;
```

Defined in: [src/engine/core/graphics.ts:101](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L101)

The frame rate automatic detection aims for (20–240).

***

### tiers

```ts
tiers: QualityTier[];
```

Defined in: [src/engine/core/graphics.ts:95](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L95)

From lowest to highest. At least one.
