# Interface: MusicHandle

Defined in: [src/engine/audio/musicTypes.ts:100](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/audio/musicTypes.ts#L100)

`handle.music` (§1.2): readable from M4a. Every getter is main-side state, no call to the core; the getters share one
snapshot per display frame, recomputed on first read.

## Properties

### bar

```ts
readonly bar: number;
```

Defined in: [src/engine/audio/musicTypes.ts:103](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/audio/musicTypes.ts#L103)

***

### beat

```ts
readonly beat: number;
```

Defined in: [src/engine/audio/musicTypes.ts:104](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/audio/musicTypes.ts#L104)

***

### beatFraction

```ts
readonly beatFraction: number;
```

Defined in: [src/engine/audio/musicTypes.ts:105](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/audio/musicTypes.ts#L105)

***

### beatsPerBar

```ts
readonly beatsPerBar: number;
```

Defined in: [src/engine/audio/musicTypes.ts:108](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/audio/musicTypes.ts#L108)

***

### beatUnit

```ts
readonly beatUnit: number;
```

Defined in: [src/engine/audio/musicTypes.ts:110](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/audio/musicTypes.ts#L110)

The metre's note value (4 in 3/4).

***

### segment

```ts
readonly segment: string | null;
```

Defined in: [src/engine/audio/musicTypes.ts:102](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/audio/musicTypes.ts#L102)

Id of the playing segment; null while priming the first one.

***

### tempo

```ts
readonly tempo: number;
```

Defined in: [src/engine/audio/musicTypes.ts:107](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/audio/musicTypes.ts#L107)

Beats per minute.

***

### time

```ts
readonly time: number;
```

Defined in: [src/engine/audio/musicTypes.ts:112](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/audio/musicTypes.ts#L112)

Heard time (seconds) of the position above: this display frame's `Audio.time`.

***

### transition

```ts
readonly transition: 
  | {
  time: number;
  to: string;
}
  | null;
```

Defined in: [src/engine/audio/musicTypes.ts:114](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/audio/musicTypes.ts#L114)

The pending change, or null: target child id and the heard time (seconds) it lands.

## Methods

### nextGrid()

```ts
nextGrid(spec): GridPoint | null;
```

Defined in: [src/engine/audio/musicTypes.ts:119](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/audio/musicTypes.ts#L119)

Next grid point of that spec. For a pending change the points after `transition.time` are the new segment's
(`GridPoint.segment` says which). Null when not playing.

#### Parameters

##### spec

[`GridSpec`](API-Type-GridSpec)

#### Returns

[`GridPoint`](API-Interface-GridPoint) \| `null`

***

### positionAt()

```ts
positionAt(performanceTime): MusicPositionAt;
```

Defined in: [src/engine/audio/musicTypes.ts:121](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/audio/musicTypes.ts#L121)

Map an input timestamp (`performance.now()` ms) to the music (M4c); `segment` is null when not playing at that instant.

#### Parameters

##### performanceTime

`number`

#### Returns

[`MusicPositionAt`](API-Interface-MusicPositionAt)

***

### seek()

```ts
seek(to): MusicSeekResult;
```

Defined in: [src/engine/audio/musicTypes.ts:126](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/audio/musicTypes.ts#L126)

Jump to a musical position `"bar:beat:tick"` (§2.2) within the segment playing when the seek lands (M4b; owner
decision 4; behaviour [ARCH §3.9], ruling R25).

#### Parameters

##### to

`string`

#### Returns

[`MusicSeekResult`](API-Type-MusicSeekResult)
