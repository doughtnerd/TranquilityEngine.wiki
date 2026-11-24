# Interface: CalibrationApi

Defined in: [src/engine/audio/musicTypes.ts:146](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/audio/musicTypes.ts#L146)

The `Calibration` namespace (§1.5): `fromTaps` over raw `MusicPositionAt.offset` values in seconds.

## Methods

### fromTaps()

```ts
fromTaps(offsets, options?): CalibrationResult;
```

Defined in: [src/engine/audio/musicTypes.ts:147](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/audio/musicTypes.ts#L147)

#### Parameters

##### offsets

readonly `number`[]

##### options?

###### warmup?

`number`

#### Returns

[`CalibrationResult`](API-Interface-CalibrationResult)
