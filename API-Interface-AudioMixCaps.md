# Interface: AudioMixCaps

Defined in: [src/plugins/audio/runtime/debugTypes.ts:92](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L92)

What a backend can do for the M5 mix (§1.3). The core: all true, `capture: "full"`; the Babylon fallback: false, `"mainSideOnly"`.

## Properties

### capture

```ts
capture: "full" | "mainSideOnly";
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:104](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L104)

What a capture records: everything, or main-side events and keyframes only (§9).

***

### cpu

```ts
cpu: boolean;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:98](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L98)

The CPU figure is available.

***

### cpuReason

```ts
cpuReason: string | null;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:100](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L100)

Why `cpu` is false ("Babylon fallback: no CPU line", "clock too coarse"), else null.

***

### levelDucking

```ts
levelDucking: boolean;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:96](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L96)

Level-mode ducking rules run (presence rules run everywhere).

***

### loudness

```ts
loudness: boolean;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:94](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L94)

Loudness meters (`Bus.loudness`).

***

### stampedBusRamps

```ts
stampedBusRamps: boolean;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:102](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L102)

Script fades and snapshots start on their stamp (`BUS_RAMP` class B).
