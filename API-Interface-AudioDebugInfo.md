# Interface: AudioDebugInfo

Defined in: [src/plugins/audio/runtime/debugTypes.ts:171](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L171)

A copy of the audio state for tools and "why is there no sound?" (§1, architecture §8).

## Properties

### background

```ts
background: AudioBackground;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:175](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L175)

***

### beds?

```ts
beds?: AudioBedDebug[];
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:185](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L185)

ADR 0162 §1.6 (K0): bed slots (filled by A5; absent on a backend without beds).

***

### buses

```ts
buses: object[];
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:178](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L178)

ADR 0162 (K0) adds `bed` (the bus's `bed` setting), `bedHost` (the bus whose bed it mixes into) and `bedLost` (it asked for a bed and has none).

#### bed?

```ts
bed?: "none" | "own" | "parent";
```

#### bedHost?

```ts
bedHost?: string | null;
```

#### bedLost?

```ts
bedLost?: boolean;
```

#### effectiveGain

```ts
effectiveGain: number;
```

#### gain

```ts
gain: number;
```

#### lastRampStartFrame?

```ts
lastRampStartFrame?: number;
```

#### maxVoices

```ts
maxVoices: number | null;
```

#### name

```ts
name: string;
```

#### peakL

```ts
peakL: number;
```

#### peakR

```ts
peakR: number;
```

#### voices

```ts
voices: number;
```

***

### core

```ts
core: Record<string, number | string | boolean>;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:181](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L181)

Architecture 8: context state, latencies, lookahead, transport, memory and health groups.

***

### coreUnavailable?

```ts
coreUnavailable?: string;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:214](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L214)

ADR 0341: why the audio core couldn't run here (a missing AudioWorklet or WebAssembly simd128, a failed load or
start), in the engine's words, once the engine has said so; absent while the core runs or is still loading.
`Audio.debug()` adds it; a backend leaves it out.

***

### counters

```ts
counters: object & AudioM3Counters;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:176](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L176)

#### Type Declaration

##### droppedPlays

```ts
droppedPlays: number;
```

##### hrtfLoadFailure

```ts
hrtfLoadFailure: number;
```

##### hrtfVoices

```ts
hrtfVoices: number;
```

##### lateCommands

```ts
lateCommands: number;
```

##### logicalVoices

```ts
logicalVoices: number;
```

##### minSlackFrames

```ts
minSlackFrames: number;
```

##### mixedCap

```ts
mixedCap: number;
```

##### mixedVoices

```ts
mixedVoices: number;
```

##### queuedPlays

```ts
queuedPlays: number;
```

##### refusedLoads

```ts
refusedLoads: number;
```

##### traps

```ts
traps: number;
```

##### underruns

```ts
underruns: number;
```

##### workUnits

```ts
workUnits: number;
```

##### workUnitsMax

```ts
workUnitsMax: number;
```

***

### cpu?

```ts
cpu?: AudioCpuDebug;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:202](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L202)

ADR 0171 §1.3 (K0; Cp2): the CPU figure.

***

### events?

```ts
events?: object[];
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:183](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L183)

ADR 0158: playing event instances (`Audio.debug()` adds them; a backend leaves it out).

#### asset

```ts
asset: string;
```

#### id

```ts
id: number;
```

#### parameters

```ts
parameters: Record<string, number | string>;
```

#### voices

```ts
voices: number;
```

#### world

```ts
world: number;
```

***

### memory?

```ts
memory?: AudioMemoryDebug;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:191](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L191)

ADR 0162 §1.6 (K0): M3's fixed memory (filled by D5 from the core's preset).

***

### mix?

```ts
mix?: AudioMixDebug;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:204](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L204)

ADR 0171 §1.3 (K0; Dbg1): the slot table, monitor and ladder state, mix counters, ducking.

***

### mixCaps?

```ts
mixCaps?: AudioMixCaps;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:200](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L200)

ADR 0171 §1.3 (K0; Dbg1): what the backend can do for the mix. Optional until Dbg1 gives every backend one.

***

### music?

```ts
music?: MusicDebugRow[];
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:196](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L196)

ADR 0166 §1.6, C11: one row per playing music instance. ADR 0249: `Audio.debug()` adds them above the seam
(`audioRows.ts`, from the players and `MusicBackend.debugView`); a backend leaves them out. Absent without music.

***

### musicTotals?

```ts
musicTotals?: MusicDebugTotals;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:198](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L198)

ADR 0166 §1.6, C11: engine-wide music totals (ADR 0249: added by `Audio.debug()` as `music` is).

***

### occlusion?

```ts
occlusion?: AudioOcclusionDebug;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:189](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L189)

ADR 0162 §1.6 (K0): the occlusion pass (filled by D2a).

***

### plugins?

```ts
plugins?: AudioPluginDebug[];
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:208](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L208)

ADR 0352 §6: one row per registered plugin effect (the core's; absent on a backend without plugin effects).

***

### recorder?

```ts
recorder?: AudioRecorderDebug | null;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:206](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L206)

ADR 0171 §1.3 (K0; Rc2): the shared capture ring, null while none runs.

***

### sampleRate

```ts
sampleRate: number;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:173](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L173)

***

### status

```ts
status: AudioStatus;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:172](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L172)

***

### time

```ts
time: number;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:174](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L174)

***

### voices

```ts
voices: (object & AudioVoiceM3Debug)[];
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:179](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L179)

***

### zones?

```ts
zones?: AudioZoneDebug[];
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:187](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L187)

ADR 0162 §1.6 (K0): reverb zones (filled by C5; absent on the Babylon fallback, where zones are inert).
