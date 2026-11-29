# Interface: MusicEvent

Defined in: [src/engine/core/musicEvents.ts:59](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/musicEvents.ts#L59)

What a beat, bar or cue callback carries (§1.1). Every field states its unit.

## Properties

### bar

```ts
bar: number;
```

Defined in: [src/engine/core/musicEvents.ts:64](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/musicEvents.ts#L64)

1-based integers; a bar event has beat 1.

***

### beat

```ts
beat: number;
```

Defined in: [src/engine/core/musicEvents.ts:65](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/musicEvents.ts#L65)

***

### beatsPerBar

```ts
beatsPerBar: number;
```

Defined in: [src/engine/core/musicEvents.ts:70](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/musicEvents.ts#L70)

***

### cue?

```ts
cue?: string;
```

Defined in: [src/engine/core/musicEvents.ts:67](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/musicEvents.ts#L67)

`onMusicCue` only: the cue's name.

***

### handle

```ts
handle: MusicEventHandle;
```

Defined in: [src/engine/core/musicEvents.ts:60](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/musicEvents.ts#L60)

***

### heardIn

```ts
heardIn: number;
```

Defined in: [src/engine/core/musicEvents.ts:74](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/musicEvents.ts#L74)

Seconds until it is heard: `time - Audio.time`; >= 0 unless `missed` > 0.

***

### missed

```ts
missed: number;
```

Defined in: [src/engine/core/musicEvents.ts:76](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/musicEvents.ts#L76)

Beats of this kind coalesced into this call; 0 normally.

***

### segment

```ts
segment: string;
```

Defined in: [src/engine/core/musicEvents.ts:62](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/musicEvents.ts#L62)

Node id of the playing segment.

***

### skippedCues?

```ts
skippedCues?: string[];
```

Defined in: [src/engine/core/musicEvents.ts:78](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/musicEvents.ts#L78)

Cue events only: the names of cues coalesced away (R20).

***

### tempo

```ts
tempo: number;
```

Defined in: [src/engine/core/musicEvents.ts:69](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/musicEvents.ts#L69)

Beats per minute at this point.

***

### time

```ts
time: number;
```

Defined in: [src/engine/core/musicEvents.ts:72](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/musicEvents.ts#L72)

Seconds: when this beat is heard, `Audio.time`'s base.
