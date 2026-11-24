# Interface: MusicDebugTotals

Defined in: [src/plugins/audio/runtime/debugTypes.ts:323](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L323)

`Audio.debug().musicTotals` (§1.6): engine-wide; counts unless stated.

## Properties

### curvePoolFull

```ts
curvePoolFull: number;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:344](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L344)

***

### encodedOverBudget

```ts
encodedOverBudget: number;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:348](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L348)

The worker's encoded music cache went over its budget with nothing evictable (F-5; counts).

***

### groupsAbandoned

```ts
groupsAbandoned: number;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:338](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L338)

***

### groupsHeld

```ts
groupsHeld: number;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:337](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L337)

***

### groupsLate

```ts
groupsLate: number;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:336](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L336)

The core's group counters (STATUS, cumulative, saturating at 65535): groups that started late, groups held by a starving
member (counted when the hold begins, so a hold in progress shows), and groups given up on. The rows' `lateGroups`,
`groupsHeld` and `groupTimeouts` are main's per-instance counts of the same reports, which arrive when the group starts,
resumes or is abandoned.

***

### groupTableFull

```ts
groupTableFull: number;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:346](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L346)

A PLAY whose group found no core table entry (a bug signal, architecture §4.3).

***

### maxSlipFrames

```ts
maxSlipFrames: number;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:340](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L340)

Audio frames: the largest slip since init.

***

### musicRingRefused

```ts
musicRingRefused: number;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:328](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L328)

***

### poolHighWater

```ts
poolHighWater: number;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:327](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L327)

***

### poolSize

```ts
poolSize: number;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:326](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L326)

***

### poolUsed

```ts
poolUsed: number;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:325](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L325)

Music rings in use, the pool's size (`music.rings`), and the most ever in use at once.

***

### recoveries

```ts
recoveries: Record<string, number>;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:356](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L356)

***

### refusals

```ts
refusals: Record<string, number>;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:355](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L355)

***

### replans

```ts
replans: Record<string, number>;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:354](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L354)

ADR 0220: main's per-instance counters summed over the audio session, the instances that ended included (the core keeps
no total of these, and a row's own counts go with its instance): re-plans by reason, refusals by cause, recoveries by
cause and stinger outcomes; counts.

***

### splitQuanta

```ts
splitQuanta: number;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:342](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L342)

Whole-quantum splits and voice-local splits, cumulative (R3).

***

### stingers

```ts
stingers: object;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:357](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L357)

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

### streamStartsLate

```ts
streamStartsLate: number;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:329](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L329)

***

### voiceSplits

```ts
voiceSplits: number;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:343](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L343)
