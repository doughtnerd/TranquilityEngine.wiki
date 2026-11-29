# Interface: TimeState

Defined in: [src/engine/core/World.ts:54](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/World.ts#L54)

## Properties

### deltaTime

```ts
deltaTime: number;
```

Defined in: [src/engine/core/World.ts:58](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/World.ts#L58)

Scaled seconds since the last frame (0 while paused).

***

### fixedAlpha

```ts
fixedAlpha: number;
```

Defined in: [src/engine/core/World.ts:65](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/World.ts#L65)

0..1 progress between the last fixed step and the next; used for interpolation.

***

### fixedDeltaTime

```ts
fixedDeltaTime: number;
```

Defined in: [src/engine/core/World.ts:61](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/World.ts#L61)

***

### fixedStepCount

```ts
fixedStepCount: number;
```

Defined in: [src/engine/core/World.ts:68](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/World.ts#L68)

***

### fixedTime

```ts
fixedTime: number;
```

Defined in: [src/engine/core/World.ts:63](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/World.ts#L63)

Scaled time at the current fixed step.

***

### frameCount

```ts
frameCount: number;
```

Defined in: [src/engine/core/World.ts:67](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/World.ts#L67)

***

### network?

```ts
network?: NetworkTime;
```

Defined in: [src/engine/core/World.ts:71](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/World.ts#L71)

Network ticks and round-trip time, on Worlds linked by a transport (ADR 0033); undefined otherwise.

***

### realtimeSinceStartup

```ts
realtimeSinceStartup: number;
```

Defined in: [src/engine/core/World.ts:69](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/World.ts#L69)

***

### time

```ts
time: number;
```

Defined in: [src/engine/core/World.ts:56](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/World.ts#L56)

Scaled game time in seconds since the world started.

***

### timeScale

```ts
timeScale: number;
```

Defined in: [src/engine/core/World.ts:66](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/World.ts#L66)

***

### unscaledDeltaTime

```ts
unscaledDeltaTime: number;
```

Defined in: [src/engine/core/World.ts:60](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/World.ts#L60)

Real seconds since the last frame, clamped to `maxFrameTime`.
