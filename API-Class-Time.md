# Class: Time

Defined in: [src/engine/core/Time.ts:5](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Time.ts#L5)

Frame timing for the current World (ADR 0011, 0032): each World has its own clock.

## Constructors

### Constructor

```ts
new Time(): Time;
```

#### Returns

`Time`

## Accessors

### deltaTime

#### Get Signature

```ts
get static deltaTime(): number;
```

Defined in: [src/engine/core/Time.ts:7](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Time.ts#L7)

Scaled seconds since the last frame (0 while paused).

##### Returns

`number`

***

### fixedAlpha

#### Get Signature

```ts
get static fixedAlpha(): number;
```

Defined in: [src/engine/core/Time.ts:21](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Time.ts#L21)

0..1 progress between fixed steps.

##### Returns

`number`

***

### fixedDeltaTime

#### Get Signature

```ts
get static fixedDeltaTime(): number;
```

Defined in: [src/engine/core/Time.ts:11](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Time.ts#L11)

Seconds per fixed step (default 1/60).

##### Returns

`number`

#### Set Signature

```ts
set static fixedDeltaTime(value): void;
```

Defined in: [src/engine/core/Time.ts:13](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Time.ts#L13)

Throws a RangeError for 0, a negative or a non-finite step (ADR 0635): fixed steps need time to pass.

##### Parameters

###### value

`number`

##### Returns

`void`

***

### fixedTime

#### Get Signature

```ts
get static fixedTime(): number;
```

Defined in: [src/engine/core/Time.ts:19](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Time.ts#L19)

##### Returns

`number`

***

### frameCount

#### Get Signature

```ts
get static frameCount(): number;
```

Defined in: [src/engine/core/Time.ts:29](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Time.ts#L29)

##### Returns

`number`

***

### network

#### Get Signature

```ts
get static network(): NetworkTime | undefined;
```

Defined in: [src/engine/core/Time.ts:32](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Time.ts#L32)

Network ticks and round-trip time on a World linked by a transport (ADR 0033); undefined otherwise.

##### Returns

[`NetworkTime`](API-Interface-NetworkTime) \| `undefined`

***

### realtimeSinceStartup

#### Get Signature

```ts
get static realtimeSinceStartup(): number;
```

Defined in: [src/engine/core/Time.ts:30](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Time.ts#L30)

##### Returns

`number`

***

### time

#### Get Signature

```ts
get static time(): number;
```

Defined in: [src/engine/core/Time.ts:18](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Time.ts#L18)

Scaled seconds since the world started.

##### Returns

`number`

***

### timeScale

#### Get Signature

```ts
get static timeScale(): number;
```

Defined in: [src/engine/core/Time.ts:23](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Time.ts#L23)

1 = normal speed, 0 = paused (fixed steps stop; update keeps running with deltaTime 0).

##### Returns

`number`

#### Set Signature

```ts
set static timeScale(value): void;
```

Defined in: [src/engine/core/Time.ts:25](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Time.ts#L25)

Negative values count as 0; NaN and Infinity throw a RangeError (ADR 0635): they'd make game time NaN.

##### Parameters

###### value

`number`

##### Returns

`void`

***

### unscaledDeltaTime

#### Get Signature

```ts
get static unscaledDeltaTime(): number;
```

Defined in: [src/engine/core/Time.ts:9](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Time.ts#L9)

Real seconds since the last frame, clamped to `maxFrameTime`.

##### Returns

`number`
