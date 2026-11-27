# Interface: TimeState

Defined in: [src/engine/core/World.ts:35](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/World.ts#L35)

## Properties

### deltaTime

```ts
deltaTime: number;
```

Defined in: [src/engine/core/World.ts:39](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/World.ts#L39)

Scaled seconds since the last frame (0 while paused).

***

### fixedAlpha

```ts
fixedAlpha: number;
```

Defined in: [src/engine/core/World.ts:46](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/World.ts#L46)

0..1 progress between the last fixed step and the next; used for interpolation.

***

### fixedDeltaTime

```ts
fixedDeltaTime: number;
```

Defined in: [src/engine/core/World.ts:42](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/World.ts#L42)

***

### fixedStepCount

```ts
fixedStepCount: number;
```

Defined in: [src/engine/core/World.ts:49](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/World.ts#L49)

***

### fixedTime

```ts
fixedTime: number;
```

Defined in: [src/engine/core/World.ts:44](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/World.ts#L44)

Scaled time at the current fixed step.

***

### frameCount

```ts
frameCount: number;
```

Defined in: [src/engine/core/World.ts:48](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/World.ts#L48)

***

### network?

```ts
network?: NetworkTime;
```

Defined in: [src/engine/core/World.ts:52](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/World.ts#L52)

Network ticks and round-trip time, on Worlds linked by a transport (ADR 0033); undefined otherwise.

***

### realtimeSinceStartup

```ts
realtimeSinceStartup: number;
```

Defined in: [src/engine/core/World.ts:50](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/World.ts#L50)

***

### time

```ts
time: number;
```

Defined in: [src/engine/core/World.ts:37](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/World.ts#L37)

Scaled game time in seconds since the world started.

***

### timeScale

```ts
timeScale: number;
```

Defined in: [src/engine/core/World.ts:47](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/World.ts#L47)

***

### unscaledDeltaTime

```ts
unscaledDeltaTime: number;
```

Defined in: [src/engine/core/World.ts:41](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/World.ts#L41)

Real seconds since the last frame, clamped to `maxFrameTime`.
