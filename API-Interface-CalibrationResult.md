# Interface: CalibrationResult

Defined in: [src/engine/audio/musicTypes.ts:130](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/audio/musicTypes.ts#L130)

`Calibration.fromTaps`'s result (§1.5). Seconds unless stated.

## Properties

### confidence

```ts
confidence: number;
```

Defined in: [src/engine/audio/musicTypes.ts:136](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/audio/musicTypes.ts#L136)

`clamp01(1 - spread / 0.040) x min(1, used / 16)`.

***

### discarded

```ts
discarded: number;
```

Defined in: [src/engine/audio/musicTypes.ts:140](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/audio/musicTypes.ts#L140)

Offsets dropped (the warm-up, non-finite values).

***

### offset

```ts
offset: number;
```

Defined in: [src/engine/audio/musicTypes.ts:132](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/audio/musicTypes.ts#L132)

The median of the kept offsets.

***

### spread

```ts
spread: number;
```

Defined in: [src/engine/audio/musicTypes.ts:134](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/audio/musicTypes.ts#L134)

Their median absolute deviation.

***

### steady

```ts
steady: boolean;
```

Defined in: [src/engine/audio/musicTypes.ts:142](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/audio/musicTypes.ts#L142)

`spread <= 0.040` and `used >= 8`.

***

### used

```ts
used: number;
```

Defined in: [src/engine/audio/musicTypes.ts:138](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/audio/musicTypes.ts#L138)

Offsets kept after the warm-up.
