# Interface: TimeState

Defined in: [src/engine/core/World.ts:65](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/World.ts#L65)

## Properties

### deltaTime

```ts
deltaTime: number;
```

Defined in: [src/engine/core/World.ts:69](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/World.ts#L69)

Scaled seconds since the last frame (0 while paused).

***

### fixedAlpha

```ts
fixedAlpha: number;
```

Defined in: [src/engine/core/World.ts:76](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/World.ts#L76)

0..1 progress between the last fixed step and the next; used for interpolation.

***

### fixedDeltaTime

```ts
fixedDeltaTime: number;
```

Defined in: [src/engine/core/World.ts:72](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/World.ts#L72)

***

### fixedStepCount

```ts
fixedStepCount: number;
```

Defined in: [src/engine/core/World.ts:79](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/World.ts#L79)

***

### fixedTime

```ts
fixedTime: number;
```

Defined in: [src/engine/core/World.ts:74](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/World.ts#L74)

Scaled time at the current fixed step.

***

### frameCount

```ts
frameCount: number;
```

Defined in: [src/engine/core/World.ts:78](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/World.ts#L78)

***

### network?

```ts
network?: NetworkTime;
```

Defined in: [src/engine/core/World.ts:82](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/World.ts#L82)

Network ticks and round-trip time, on Worlds linked by a transport (ADR 0033); undefined otherwise.

***

### realtimeSinceStartup

```ts
realtimeSinceStartup: number;
```

Defined in: [src/engine/core/World.ts:80](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/World.ts#L80)

***

### time

```ts
time: number;
```

Defined in: [src/engine/core/World.ts:67](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/World.ts#L67)

Scaled game time in seconds since the world started.

***

### timeScale

```ts
timeScale: number;
```

Defined in: [src/engine/core/World.ts:77](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/World.ts#L77)

***

### unscaledDeltaTime

```ts
unscaledDeltaTime: number;
```

Defined in: [src/engine/core/World.ts:71](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/World.ts#L71)

Real seconds since the last frame, clamped to `maxFrameTime`.
