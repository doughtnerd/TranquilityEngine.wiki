# Interface: WaterQualityLimits

Defined in: [src/engine/core/graphics.ts:127](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L127)

What each water quality allows (ADR 0663's table).

## Properties

### contactFoam

```ts
contactFoam: boolean;
```

Defined in: [src/engine/core/graphics.ts:135](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L135)

Foam where the scene depth meets the water (things not in the shore map).

***

### disturbers

```ts
disturbers: number;
```

Defined in: [src/engine/core/graphics.ts:133](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L133)

Disturbance footprints stamped into the field a frame (the nearest to the camera's focus).

***

### farWakes

```ts
farWakes: number;
```

Defined in: [src/engine/core/graphics.ts:139](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L139)

Most wakes drawn as trails beyond the field (ADR 0459's far LOD; 0: none), the nearest to the camera's focus.

***

### fieldResolution

```ts
fieldResolution: number;
```

Defined in: [src/engine/core/graphics.ts:129](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L129)

The wake field's cells per side.

***

### fieldSize

```ts
fieldSize: number;
```

Defined in: [src/engine/core/graphics.ts:131](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L131)

The wake field's side, in metres.

***

### wallImpactPoints

```ts
wallImpactPoints: number;
```

Defined in: [src/engine/core/graphics.ts:137](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/graphics.ts#L137)

Wall impact points checked for spray a frame (round-robin).
