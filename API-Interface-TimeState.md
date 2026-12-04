# Interface: TimeState

Defined in: [src/engine/core/World.ts:64](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/World.ts#L64)

## Properties

### deltaTime

```ts
deltaTime: number;
```

Defined in: [src/engine/core/World.ts:68](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/World.ts#L68)

Scaled seconds since the last frame (0 while paused).

***

### fixedAlpha

```ts
fixedAlpha: number;
```

Defined in: [src/engine/core/World.ts:75](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/World.ts#L75)

0..1 progress between the last fixed step and the next; used for interpolation.

***

### fixedDeltaTime

```ts
fixedDeltaTime: number;
```

Defined in: [src/engine/core/World.ts:71](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/World.ts#L71)

***

### fixedStepCount

```ts
fixedStepCount: number;
```

Defined in: [src/engine/core/World.ts:78](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/World.ts#L78)

***

### fixedTime

```ts
fixedTime: number;
```

Defined in: [src/engine/core/World.ts:73](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/World.ts#L73)

Scaled time at the current fixed step.

***

### frameCount

```ts
frameCount: number;
```

Defined in: [src/engine/core/World.ts:77](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/World.ts#L77)

***

### network?

```ts
network?: NetworkTime;
```

Defined in: [src/engine/core/World.ts:81](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/World.ts#L81)

Network ticks and round-trip time, on Worlds linked by a transport (ADR 0033); undefined otherwise.

***

### realtimeSinceStartup

```ts
realtimeSinceStartup: number;
```

Defined in: [src/engine/core/World.ts:79](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/World.ts#L79)

***

### time

```ts
time: number;
```

Defined in: [src/engine/core/World.ts:66](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/World.ts#L66)

Scaled game time in seconds since the world started.

***

### timeScale

```ts
timeScale: number;
```

Defined in: [src/engine/core/World.ts:76](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/World.ts#L76)

***

### unscaledDeltaTime

```ts
unscaledDeltaTime: number;
```

Defined in: [src/engine/core/World.ts:70](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/World.ts#L70)

Real seconds since the last frame, clamped to `maxFrameTime`.
