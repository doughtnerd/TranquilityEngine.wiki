# Interface: AudioZoneDebug

Defined in: [src/plugins/audio/runtime/debugTypes.ts:36](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L36)

ADR 0162 §1.6 (K0): one reverb zone in `AudioDebugInfo.zones`.

## Properties

### by

```ts
by: "core" | "worker";
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:48](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L48)

Who prepared the kernel (C15).

***

### ir

```ts
ir: string;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:43](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L43)

The IR asset, or the preset name.

***

### irSeconds

```ts
irSeconds: number;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:44](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L44)

***

### kernelKB

```ts
kernelKB: number;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:45](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L45)

***

### node

```ts
node: string;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:37](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L37)

***

### prepareMs

```ts
prepareMs: number;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:46](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L46)

***

### rank

```ts
rank: number;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:50](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L50)

***

### sendEnergy

```ts
sendEnergy: number;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:49](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L49)

***

### slot

```ts
slot: number;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:40](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L40)

The core slot, or -1 without one.

***

### state

```ts
state: string;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:41](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L41)

***

### why

```ts
why: string;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:52](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L52)

Why the zone is silent ("faded: preset has 2 reverbs", "IR failed: …", "wet 0", "no sources inside"), or "".

***

### world

```ts
world: string | null;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:38](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L38)
