# Interface: MusicPositionAt

Defined in: [src/engine/audio/musicTypes.ts:81](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/audio/musicTypes.ts#L81)

`handle.music.positionAt(performanceTime)` (§1.1, M4c).

## Properties

### bar

```ts
bar: number;
```

Defined in: [src/engine/audio/musicTypes.ts:84](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/audio/musicTypes.ts#L84)

***

### beat

```ts
beat: number;
```

Defined in: [src/engine/audio/musicTypes.ts:85](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/audio/musicTypes.ts#L85)

***

### beatFraction

```ts
beatFraction: number;
```

Defined in: [src/engine/audio/musicTypes.ts:87](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/audio/musicTypes.ts#L87)

0..1 through the beat.

***

### judged

```ts
judged: number;
```

Defined in: [src/engine/audio/musicTypes.ts:93](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/audio/musicTypes.ts#L93)

`offset - Audio.calibration` (seconds): what a rhythm game compares.

***

### nearestBeatTime

```ts
nearestBeatTime: number;
```

Defined in: [src/engine/audio/musicTypes.ts:89](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/audio/musicTypes.ts#L89)

Seconds: the nearest beat's heard time.

***

### offset

```ts
offset: number;
```

Defined in: [src/engine/audio/musicTypes.ts:91](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/audio/musicTypes.ts#L91)

Seconds, signed: positive means the input was late; raw, before calibration.

***

### segment

```ts
segment: string | null;
```

Defined in: [src/engine/audio/musicTypes.ts:83](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/audio/musicTypes.ts#L83)

Null: the music is not playing at that instant.
