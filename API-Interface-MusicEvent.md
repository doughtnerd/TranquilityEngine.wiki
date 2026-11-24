# Interface: MusicEvent

Defined in: [src/engine/audio/musicTypes.ts:58](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/audio/musicTypes.ts#L58)

What a beat, bar or cue callback carries (§1.1). Every field states its unit.

## Properties

### bar

```ts
bar: number;
```

Defined in: [src/engine/audio/musicTypes.ts:63](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/audio/musicTypes.ts#L63)

1-based integers; a bar event has beat 1.

***

### beat

```ts
beat: number;
```

Defined in: [src/engine/audio/musicTypes.ts:64](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/audio/musicTypes.ts#L64)

***

### beatsPerBar

```ts
beatsPerBar: number;
```

Defined in: [src/engine/audio/musicTypes.ts:69](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/audio/musicTypes.ts#L69)

***

### cue?

```ts
cue?: string;
```

Defined in: [src/engine/audio/musicTypes.ts:66](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/audio/musicTypes.ts#L66)

`onMusicCue` only: the cue's name.

***

### handle

```ts
handle: MusicEventHandle;
```

Defined in: [src/engine/audio/musicTypes.ts:59](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/audio/musicTypes.ts#L59)

***

### heardIn

```ts
heardIn: number;
```

Defined in: [src/engine/audio/musicTypes.ts:73](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/audio/musicTypes.ts#L73)

Seconds until it is heard: `time - Audio.time`; >= 0 unless `missed` > 0.

***

### missed

```ts
missed: number;
```

Defined in: [src/engine/audio/musicTypes.ts:75](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/audio/musicTypes.ts#L75)

Beats of this kind coalesced into this call; 0 normally.

***

### segment

```ts
segment: string;
```

Defined in: [src/engine/audio/musicTypes.ts:61](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/audio/musicTypes.ts#L61)

Node id of the playing segment.

***

### skippedCues?

```ts
skippedCues?: string[];
```

Defined in: [src/engine/audio/musicTypes.ts:77](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/audio/musicTypes.ts#L77)

Cue events only: the names of cues coalesced away (R20).

***

### tempo

```ts
tempo: number;
```

Defined in: [src/engine/audio/musicTypes.ts:68](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/audio/musicTypes.ts#L68)

Beats per minute at this point.

***

### time

```ts
time: number;
```

Defined in: [src/engine/audio/musicTypes.ts:71](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/audio/musicTypes.ts#L71)

Seconds: when this beat is heard, `Audio.time`'s base.
