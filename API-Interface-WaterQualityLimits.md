# Interface: WaterQualityLimits

Defined in: [src/engine/core/graphics.ts:103](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L103)

What each water quality allows (ADR 0663's table).

## Properties

### contactFoam

```ts
contactFoam: boolean;
```

Defined in: [src/engine/core/graphics.ts:111](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L111)

Foam where the scene depth meets the water (things not in the shore map).

***

### disturbers

```ts
disturbers: number;
```

Defined in: [src/engine/core/graphics.ts:109](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L109)

Disturbance footprints stamped into the field a frame (the nearest to the camera's focus).

***

### farWakes

```ts
farWakes: number;
```

Defined in: [src/engine/core/graphics.ts:115](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L115)

Most wakes drawn as trails beyond the field (ADR 0459's far LOD; 0: none), the nearest to the camera's focus.

***

### fieldResolution

```ts
fieldResolution: number;
```

Defined in: [src/engine/core/graphics.ts:105](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L105)

The wake field's cells per side.

***

### fieldSize

```ts
fieldSize: number;
```

Defined in: [src/engine/core/graphics.ts:107](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L107)

The wake field's side, in metres.

***

### wallImpactPoints

```ts
wallImpactPoints: number;
```

Defined in: [src/engine/core/graphics.ts:113](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L113)

Wall impact points checked for spray a frame (round-robin).
