# Interface: WaterImpactEvent

Defined in: [src/engine/core/waterEvents.ts:36](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/waterEvents.ts#L36)

What `onWaterImpact` passes: a wave struck a wall or a hull hard enough to throw spray. Visual feedback only (see the
hook): read it during the call; the object is reused.

## Properties

### kind

```ts
kind: WaterImpactKind;
```

Defined in: [src/engine/core/waterEvents.ts:37](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/waterEvents.ts#L37)

***

### normal

```ts
readonly normal: Vector3;
```

Defined in: [src/engine/core/waterEvents.ts:41](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/waterEvents.ts#L41)

The wall's or hull side's normal there, pointing out into the water (horizontal, unit length).

***

### position

```ts
readonly position: Vector3;
```

Defined in: [src/engine/core/waterEvents.ts:39](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/waterEvents.ts#L39)

Where the wave struck, on the water (world space).

***

### size

```ts
size: number;
```

Defined in: [src/engine/core/waterEvents.ts:47](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/waterEvents.ts#L47)

The spray burst's scale: about 1 for a 2 m/s hit by 2 m waves; storms go well above 1.

***

### strength

```ts
strength: number;
```

Defined in: [src/engine/core/waterEvents.ts:43](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/waterEvents.ts#L43)

How fast the water hit it (m/s, into the obstacle; over 1).

***

### surface

```ts
surface: WaterEventSurface;
```

Defined in: [src/engine/core/waterEvents.ts:49](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/waterEvents.ts#L49)

The water that struck.

***

### waveHeight

```ts
waveHeight: number;
```

Defined in: [src/engine/core/waterEvents.ts:45](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/waterEvents.ts#L45)

Crest-to-trough height of the waves there (m).
