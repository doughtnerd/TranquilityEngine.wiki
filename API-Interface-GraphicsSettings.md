# Interface: GraphicsSettings

Defined in: [src/engine/core/graphics.ts:122](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L122)

## Properties

### autoDetect

```ts
autoDetect: boolean;
```

Defined in: [src/engine/core/graphics.ts:128](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L128)

Pick the tier from the GPU on first run, and step down if the frame rate falls short (ADR 0055).

***

### defaultTier

```ts
defaultTier: string;
```

Defined in: [src/engine/core/graphics.ts:126](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L126)

The tier used until the player picks one.

***

### platformDefaults?

```ts
platformDefaults?: Partial<Record<Platform, string>>;
```

Defined in: [src/engine/core/graphics.ts:132](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L132)

Per-platform default tiers (ADR 0050): used instead of `defaultTier` on that platform, until the player picks one. Absent when none is set.

***

### targetFrameRate

```ts
targetFrameRate: number;
```

Defined in: [src/engine/core/graphics.ts:130](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L130)

The frame rate automatic detection aims for (20–240).

***

### tiers

```ts
tiers: QualityTier[];
```

Defined in: [src/engine/core/graphics.ts:124](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L124)

From lowest to highest. At least one.
