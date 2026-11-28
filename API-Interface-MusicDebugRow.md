# Interface: MusicDebugRow

Defined in: [src/plugins/audio/runtime/debugTypes.ts:256](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L256)

One playing music instance in `Audio.debug().music` (api-and-models §1.6, architecture §9, C11). Every field states its unit.

## Properties

### asset

```ts
asset: string;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:260](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L260)

The event asset path.

***

### bar

```ts
bar: number;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:267](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L267)

1-based position; `tick` 0..(ticks per beat - 1), §2.2.

***

### beat

```ts
beat: number;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:268](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L268)

***

### beatsPerBar

```ts
beatsPerBar: number;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:272](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L272)

***

### groups

```ts
groups: object[];
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:278](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L278)

Live groups: id, state, primed members of `of`.

#### id

```ts
id: number;
```

#### of

```ts
of: number;
```

#### primed

```ts
primed: number;
```

#### state

```ts
state: "playing" | "held" | "priming" | "ending" | "admitted" | "stamped";
```

***

### groupsHeld

```ts
groupsHeld: number;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:291](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L291)

***

### groupTimeouts

```ts
groupTimeouts: number;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:292](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L292)

***

### id

```ts
id: number;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:258](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L258)

The event instance id (as `AudioDebugInfo.events[].id`).

***

### lastSlipFrames

```ts
lastSlipFrames: number;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:294](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L294)

Audio frames: the slip of the last late or held group.

***

### lateGroups

```ts
lateGroups: number;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:290](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L290)

Counts: groups that started late, groups held by a starving member, groups the core gave up on.

***

### leadMs

```ts
leadMs: number;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:284](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L284)

***

### missedBeats

```ts
missedBeats: number;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:298](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L298)

Beats coalesced into `missed` since the instance started.

***

### pass

```ts
pass: number;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:265](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L265)

The playing segment's pass (loop count), from 1.

***

### pending

```ts
pending: MusicDebugPending | null;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:276](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L276)

The pending change and the rule that supplied it, or null.

***

### primeEmaMs

```ts
primeEmaMs: number;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:283](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L283)

***

### primeLastMs

```ts
primeLastMs: number;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:282](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L282)

Milliseconds: the last group prime time, the estimator Ê, and the prime lead (1.25 Ê + L + Δ̄, ADR 0167 §1.2).

***

### recoveries

```ts
recoveries: Record<string, number>;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:296](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L296)

Recoveries by cause (`rebuild`, `hidden`, `reload`, `crash`); counts.

***

### refusals

```ts
refusals: Record<string, number>;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:288](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L288)

Refusals by cause (`poolFull`, `neverFits`, `tailRefused`, ...); counts.

***

### replans

```ts
replans: Record<string, number>;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:286](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L286)

Re-plans by reason (`deadline`, `primeLate`, `groupLate`, `groupHeld`, `rebuild`, ...); counts.

***

### segment

```ts
segment: string | null;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:263](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L263)

Node id of the playing segment; null while priming the first one.

***

### state

```ts
state: MusicDebugState;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:261](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L261)

***

### stems

```ts
stems: object[];
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:280](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L280)

Stems of the playing segment: track name, primed, streamed, the music ring (index in the pool) or null.

#### name

```ts
name: string;
```

#### primed

```ts
primed: boolean;
```

#### ring

```ts
ring: number | null;
```

#### streamed

```ts
streamed: boolean;
```

***

### stingers

```ts
stingers: object;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:300](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L300)

Stinger outcomes; counts.

#### dropped

```ts
dropped: number;
```

#### late

```ts
late: number;
```

#### played

```ts
played: number;
```

#### skipped

```ts
skipped: number;
```

***

### tempo

```ts
tempo: number;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:271](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L271)

Beats per minute.

***

### tick

```ts
tick: number;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:269](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L269)

***

### time

```ts
time: number;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:274](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L274)

Heard time of the position, seconds.
