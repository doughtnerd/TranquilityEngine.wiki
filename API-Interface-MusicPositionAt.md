# Interface: MusicPositionAt

Defined in: [src/engine/core/musicEvents.ts:82](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/musicEvents.ts#L82)

`handle.music.positionAt(performanceTime)` (§1.1, M4c).

## Properties

### bar

```ts
bar: number;
```

Defined in: [src/engine/core/musicEvents.ts:85](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/musicEvents.ts#L85)

***

### beat

```ts
beat: number;
```

Defined in: [src/engine/core/musicEvents.ts:86](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/musicEvents.ts#L86)

***

### beatFraction

```ts
beatFraction: number;
```

Defined in: [src/engine/core/musicEvents.ts:88](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/musicEvents.ts#L88)

0..1 through the beat.

***

### judged

```ts
judged: number;
```

Defined in: [src/engine/core/musicEvents.ts:94](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/musicEvents.ts#L94)

`offset - Audio.calibration` (seconds): what a rhythm game compares.

***

### nearestBeatTime

```ts
nearestBeatTime: number;
```

Defined in: [src/engine/core/musicEvents.ts:90](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/musicEvents.ts#L90)

Seconds: the nearest beat's heard time.

***

### offset

```ts
offset: number;
```

Defined in: [src/engine/core/musicEvents.ts:92](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/musicEvents.ts#L92)

Seconds, signed: positive means the input was late; raw, before calibration.

***

### segment

```ts
segment: string | null;
```

Defined in: [src/engine/core/musicEvents.ts:84](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/musicEvents.ts#L84)

Null: the music is not playing at that instant.
