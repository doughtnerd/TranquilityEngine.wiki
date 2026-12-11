# Interface: GraphicsSettings

Defined in: [src/engine/core/graphics.ts:260](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L260)

## Properties

### autoDetect

```ts
autoDetect: boolean;
```

Defined in: [src/engine/core/graphics.ts:266](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L266)

Pick the tier from the GPU on first run, and step down if the frame rate falls short (ADR 0055).

***

### defaultTier

```ts
defaultTier: string;
```

Defined in: [src/engine/core/graphics.ts:264](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L264)

The tier used until the player picks one.

***

### platformDefaults?

```ts
platformDefaults?: Partial<Record<Platform, string>>;
```

Defined in: [src/engine/core/graphics.ts:270](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L270)

Per-platform default tiers (ADR 0050): used instead of `defaultTier` on that platform, until the player picks one. Absent when none is set.

***

### targetFrameRate

```ts
targetFrameRate: number;
```

Defined in: [src/engine/core/graphics.ts:268](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L268)

The frame rate automatic detection aims for (20–240).

***

### tiers

```ts
tiers: QualityTier[];
```

Defined in: [src/engine/core/graphics.ts:262](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L262)

From lowest to highest. At least one.
