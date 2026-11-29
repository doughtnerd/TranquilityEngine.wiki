# Interface: CalibrationResult

Defined in: [src/engine/audio/musicTypes.ts:10](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/audio/musicTypes.ts#L10)

`Calibration.fromTaps`'s result (§1.5). Seconds unless stated.

## Properties

### confidence

```ts
confidence: number;
```

Defined in: [src/engine/audio/musicTypes.ts:16](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/audio/musicTypes.ts#L16)

`clamp01(1 - spread / 0.040) x min(1, used / 16)`.

***

### discarded

```ts
discarded: number;
```

Defined in: [src/engine/audio/musicTypes.ts:20](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/audio/musicTypes.ts#L20)

Offsets dropped (the warm-up, non-finite values).

***

### offset

```ts
offset: number;
```

Defined in: [src/engine/audio/musicTypes.ts:12](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/audio/musicTypes.ts#L12)

The median of the kept offsets.

***

### spread

```ts
spread: number;
```

Defined in: [src/engine/audio/musicTypes.ts:14](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/audio/musicTypes.ts#L14)

Their median absolute deviation.

***

### steady

```ts
steady: boolean;
```

Defined in: [src/engine/audio/musicTypes.ts:22](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/audio/musicTypes.ts#L22)

`spread <= 0.040` and `used >= 8`.

***

### used

```ts
used: number;
```

Defined in: [src/engine/audio/musicTypes.ts:18](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/audio/musicTypes.ts#L18)

Offsets kept after the warm-up.
