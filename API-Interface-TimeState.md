# Interface: TimeState

Defined in: [src/engine/core/World.ts:61](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/World.ts#L61)

## Properties

### deltaTime

```ts
deltaTime: number;
```

Defined in: [src/engine/core/World.ts:65](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/World.ts#L65)

Scaled seconds since the last frame (0 while paused).

***

### fixedAlpha

```ts
fixedAlpha: number;
```

Defined in: [src/engine/core/World.ts:72](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/World.ts#L72)

0..1 progress between the last fixed step and the next; used for interpolation.

***

### fixedDeltaTime

```ts
fixedDeltaTime: number;
```

Defined in: [src/engine/core/World.ts:68](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/World.ts#L68)

***

### fixedStepCount

```ts
fixedStepCount: number;
```

Defined in: [src/engine/core/World.ts:75](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/World.ts#L75)

***

### fixedTime

```ts
fixedTime: number;
```

Defined in: [src/engine/core/World.ts:70](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/World.ts#L70)

Scaled time at the current fixed step.

***

### frameCount

```ts
frameCount: number;
```

Defined in: [src/engine/core/World.ts:74](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/World.ts#L74)

***

### network?

```ts
network?: NetworkTime;
```

Defined in: [src/engine/core/World.ts:78](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/World.ts#L78)

Network ticks and round-trip time, on Worlds linked by a transport (ADR 0033); undefined otherwise.

***

### realtimeSinceStartup

```ts
realtimeSinceStartup: number;
```

Defined in: [src/engine/core/World.ts:76](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/World.ts#L76)

***

### time

```ts
time: number;
```

Defined in: [src/engine/core/World.ts:63](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/World.ts#L63)

Scaled game time in seconds since the world started.

***

### timeScale

```ts
timeScale: number;
```

Defined in: [src/engine/core/World.ts:73](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/World.ts#L73)

***

### unscaledDeltaTime

```ts
unscaledDeltaTime: number;
```

Defined in: [src/engine/core/World.ts:67](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/World.ts#L67)

Real seconds since the last frame, clamped to `maxFrameTime`.
