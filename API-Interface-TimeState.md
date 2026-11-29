# Interface: TimeState

Defined in: [src/engine/core/World.ts:42](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/World.ts#L42)

## Properties

### deltaTime

```ts
deltaTime: number;
```

Defined in: [src/engine/core/World.ts:46](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/World.ts#L46)

Scaled seconds since the last frame (0 while paused).

***

### fixedAlpha

```ts
fixedAlpha: number;
```

Defined in: [src/engine/core/World.ts:53](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/World.ts#L53)

0..1 progress between the last fixed step and the next; used for interpolation.

***

### fixedDeltaTime

```ts
fixedDeltaTime: number;
```

Defined in: [src/engine/core/World.ts:49](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/World.ts#L49)

***

### fixedStepCount

```ts
fixedStepCount: number;
```

Defined in: [src/engine/core/World.ts:56](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/World.ts#L56)

***

### fixedTime

```ts
fixedTime: number;
```

Defined in: [src/engine/core/World.ts:51](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/World.ts#L51)

Scaled time at the current fixed step.

***

### frameCount

```ts
frameCount: number;
```

Defined in: [src/engine/core/World.ts:55](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/World.ts#L55)

***

### network?

```ts
network?: NetworkTime;
```

Defined in: [src/engine/core/World.ts:59](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/World.ts#L59)

Network ticks and round-trip time, on Worlds linked by a transport (ADR 0033); undefined otherwise.

***

### realtimeSinceStartup

```ts
realtimeSinceStartup: number;
```

Defined in: [src/engine/core/World.ts:57](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/World.ts#L57)

***

### time

```ts
time: number;
```

Defined in: [src/engine/core/World.ts:44](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/World.ts#L44)

Scaled game time in seconds since the world started.

***

### timeScale

```ts
timeScale: number;
```

Defined in: [src/engine/core/World.ts:54](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/World.ts#L54)

***

### unscaledDeltaTime

```ts
unscaledDeltaTime: number;
```

Defined in: [src/engine/core/World.ts:48](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/World.ts#L48)

Real seconds since the last frame, clamped to `maxFrameTime`.
