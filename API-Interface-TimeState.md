# Interface: TimeState

Defined in: [src/engine/core/World.ts:34](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/World.ts#L34)

## Properties

### deltaTime

```ts
deltaTime: number;
```

Defined in: [src/engine/core/World.ts:38](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/World.ts#L38)

Scaled seconds since the last frame (0 while paused).

***

### fixedAlpha

```ts
fixedAlpha: number;
```

Defined in: [src/engine/core/World.ts:45](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/World.ts#L45)

0..1 progress between the last fixed step and the next; used for interpolation.

***

### fixedDeltaTime

```ts
fixedDeltaTime: number;
```

Defined in: [src/engine/core/World.ts:41](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/World.ts#L41)

***

### fixedStepCount

```ts
fixedStepCount: number;
```

Defined in: [src/engine/core/World.ts:48](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/World.ts#L48)

***

### fixedTime

```ts
fixedTime: number;
```

Defined in: [src/engine/core/World.ts:43](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/World.ts#L43)

Scaled time at the current fixed step.

***

### frameCount

```ts
frameCount: number;
```

Defined in: [src/engine/core/World.ts:47](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/World.ts#L47)

***

### network?

```ts
network?: NetworkTime;
```

Defined in: [src/engine/core/World.ts:51](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/World.ts#L51)

Network ticks and round-trip time, on Worlds linked by a transport (ADR 0033); undefined otherwise.

***

### realtimeSinceStartup

```ts
realtimeSinceStartup: number;
```

Defined in: [src/engine/core/World.ts:49](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/World.ts#L49)

***

### time

```ts
time: number;
```

Defined in: [src/engine/core/World.ts:36](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/World.ts#L36)

Scaled game time in seconds since the world started.

***

### timeScale

```ts
timeScale: number;
```

Defined in: [src/engine/core/World.ts:46](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/World.ts#L46)

***

### unscaledDeltaTime

```ts
unscaledDeltaTime: number;
```

Defined in: [src/engine/core/World.ts:40](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/World.ts#L40)

Real seconds since the last frame, clamped to `maxFrameTime`.
