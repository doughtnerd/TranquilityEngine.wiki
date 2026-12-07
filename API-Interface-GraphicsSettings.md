# Interface: GraphicsSettings

Defined in: [src/engine/core/graphics.ts:244](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L244)

## Properties

### autoDetect

```ts
autoDetect: boolean;
```

Defined in: [src/engine/core/graphics.ts:250](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L250)

Pick the tier from the GPU on first run, and step down if the frame rate falls short (ADR 0055).

***

### defaultTier

```ts
defaultTier: string;
```

Defined in: [src/engine/core/graphics.ts:248](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L248)

The tier used until the player picks one.

***

### platformDefaults?

```ts
platformDefaults?: Partial<Record<Platform, string>>;
```

Defined in: [src/engine/core/graphics.ts:254](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L254)

Per-platform default tiers (ADR 0050): used instead of `defaultTier` on that platform, until the player picks one. Absent when none is set.

***

### targetFrameRate

```ts
targetFrameRate: number;
```

Defined in: [src/engine/core/graphics.ts:252](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L252)

The frame rate automatic detection aims for (20–240).

***

### tiers

```ts
tiers: QualityTier[];
```

Defined in: [src/engine/core/graphics.ts:246](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L246)

From lowest to highest. At least one.
