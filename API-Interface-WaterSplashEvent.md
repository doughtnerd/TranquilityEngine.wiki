# Interface: WaterSplashEvent

Defined in: [src/engine/core/waterEvents.ts:18](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/waterEvents.ts#L18)

What `onWaterSplash` passes: something fell into the water fast enough to splash. Visual feedback only (see the
hook): read it during the call; the object is reused.

## Properties

### position

```ts
readonly position: Vector3;
```

Defined in: [src/engine/core/waterEvents.ts:20](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/waterEvents.ts#L20)

Where it went in, on the water (world space).

***

### size

```ts
size: number;
```

Defined in: [src/engine/core/waterEvents.ts:24](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/waterEvents.ts#L24)

The burst's scale: about 1 for a 1 m² body going in at 5 m/s; bigger and faster bodies go above 1.

***

### speed

```ts
speed: number;
```

Defined in: [src/engine/core/waterEvents.ts:22](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/waterEvents.ts#L22)

How fast it was falling as it went in (m/s, downward; over 1.5).

***

### surface

```ts
surface: WaterEventSurface;
```

Defined in: [src/engine/core/waterEvents.ts:26](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/waterEvents.ts#L26)

The water it fell into.
