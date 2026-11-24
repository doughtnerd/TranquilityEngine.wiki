# Interface: AudioMixDebug

Defined in: [src/plugins/audio/runtime/debugTypes.ts:129](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L129)

`Audio.debug().mix` (§1.3; Dbg1 fills it). Counts are cumulative unless stated.

## Properties

### busRecordsEarly

```ts
busRecordsEarly: number;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:139](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L139)

STATUS `busRecordsEarly`: bus records applied at a quantum's start because the due list was full.

***

### ducking

```ts
ducking: object[];
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:156](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L156)

Each ducking rule's target gain now.

#### gain

```ts
gain: number;
```

#### mode

```ts
mode: "level" | "presence";
```

#### target

```ts
target: string;
```

#### trigger

```ts
trigger: string;
```

***

### fxStarved

```ts
fxStarved: number;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:146](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L146)

ADR 0345 (ABI 4.8): STATUS `fxStarved`: effects that asked for the core's effect memory and got none, so they pass
their signal through (cumulative). 0 on the Babylon fallback.

***

### fxStarvedOwner

```ts
fxStarvedOwner: string | null;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:148](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L148)

Whose effect starved last: a bus or return's name, or "instance submix N"; null before any.

***

### liveDeferred

```ts
liveDeferred: number;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:152](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L152)

Live adds deferred for want of a free slot (architecture §4.7, debug-only).

***

### liveDeferredPending

```ts
liveDeferredPending: number;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:154](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L154)

Live adds waiting for a slot now (of `liveDeferred`, those not yet applied).

***

### liveRefused

```ts
liveRefused: number;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:150](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L150)

Live edits refused.

***

### loudnessLadderStep

```ts
loudnessLadderStep: 0 | 1;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:137](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L137)

The ladder's loudness step in force (STATUS `loudShed`).

***

### metersPaused

```ts
metersPaused: number;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:135](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L135)

Meters paused now (by script or by the ladder).

***

### monitorActive

```ts
monitorActive: boolean;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:133](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L133)

A monitor mute or solo is on.

***

### sidechainLate

```ts
sidechainLate: number;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:141](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L141)

STATUS `sidechainLate`.

***

### slots

```ts
slots: AudioMixSlotDebug[];
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:131](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L131)

The session slot table (the identity layout until Ma1 wires the table in).
