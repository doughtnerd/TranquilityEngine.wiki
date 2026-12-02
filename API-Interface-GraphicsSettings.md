# Interface: GraphicsSettings

Defined in: [src/engine/core/graphics.ts:195](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L195)

## Properties

### autoDetect

```ts
autoDetect: boolean;
```

Defined in: [src/engine/core/graphics.ts:201](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L201)

Pick the tier from the GPU on first run, and step down if the frame rate falls short (ADR 0055).

***

### defaultTier

```ts
defaultTier: string;
```

Defined in: [src/engine/core/graphics.ts:199](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L199)

The tier used until the player picks one.

***

### platformDefaults?

```ts
platformDefaults?: Partial<Record<Platform, string>>;
```

Defined in: [src/engine/core/graphics.ts:205](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L205)

Per-platform default tiers (ADR 0050): used instead of `defaultTier` on that platform, until the player picks one. Absent when none is set.

***

### targetFrameRate

```ts
targetFrameRate: number;
```

Defined in: [src/engine/core/graphics.ts:203](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L203)

The frame rate automatic detection aims for (20–240).

***

### tiers

```ts
tiers: QualityTier[];
```

Defined in: [src/engine/core/graphics.ts:197](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L197)

From lowest to highest. At least one.
