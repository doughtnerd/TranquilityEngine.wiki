# Interface: WaterQualityLimits

Defined in: [src/engine/core/graphics.ts:88](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L88)

What each water quality allows (ADR 0663's table).

## Properties

### contactFoam

```ts
contactFoam: boolean;
```

Defined in: [src/engine/core/graphics.ts:96](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L96)

Foam where the scene depth meets the water (things not in the shore map).

***

### disturbers

```ts
disturbers: number;
```

Defined in: [src/engine/core/graphics.ts:94](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L94)

Disturbance footprints stamped into the field a frame (the nearest to the camera's focus).

***

### farWakes

```ts
farWakes: number;
```

Defined in: [src/engine/core/graphics.ts:100](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L100)

Most wakes drawn as trails beyond the field (ADR 0459's far LOD; 0: none), the nearest to the camera's focus.

***

### fieldResolution

```ts
fieldResolution: number;
```

Defined in: [src/engine/core/graphics.ts:90](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L90)

The wake field's cells per side.

***

### fieldSize

```ts
fieldSize: number;
```

Defined in: [src/engine/core/graphics.ts:92](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L92)

The wake field's side, in metres.

***

### wallImpactPoints

```ts
wallImpactPoints: number;
```

Defined in: [src/engine/core/graphics.ts:98](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L98)

Wall impact points checked for spray a frame (round-robin).
