# Interface: AudioM3Counters

Defined in: [src/plugins/audio/runtime/debugTypes.ts:11](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L11)

ADR 0162 §1.6 and contract C24 (K0): the M3 counters `AudioDebugInfo.counters` gains. All optional until the task
that fills each one merges; a backend without the feature leaves it out.

## Properties

### ambisonicVoices?

```ts
ambisonicVoices?: number;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:13](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L13)

***

### bedDenied?

```ts
bedDenied?: number;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:12](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L12)

***

### bedFilterLoadFailure?

```ts
bedFilterLoadFailure?: number;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:12](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L12)

***

### beds?

```ts
beds?: number;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:12](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L12)

***

### bedsRefused?

```ts
bedsRefused?: number;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:12](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L12)

***

### bedSwitches?

```ts
bedSwitches?: number;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:12](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L12)

***

### bedVoices?

```ts
bedVoices?: number;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:12](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L12)

***

### belowHorizonVoices?

```ts
belowHorizonVoices?: number;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:12](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L12)

***

### dopplerClamps?

```ts
dopplerClamps?: number;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:16](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L16)

***

### dopplerGuardTrips?

```ts
dopplerGuardTrips?: number;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:16](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L16)

***

### dopplerTeleports?

```ts
dopplerTeleports?: number;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:16](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L16)

***

### fxVoices?

```ts
fxVoices?: number;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:13](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L13)

***

### irFailures?

```ts
irFailures?: number;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:14](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L14)

***

### irPrepares?

```ts
irPrepares?: number;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:14](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L14)

***

### irPrepInCore?

```ts
irPrepInCore?: number;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:14](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L14)

***

### irTruncated?

```ts
irTruncated?: number;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:14](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L14)

***

### kernelRefused?

```ts
kernelRefused?: number;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:14](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L14)

***

### m3Shed?

```ts
m3Shed?: number;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:17](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L17)

***

### occlusionNoPhysics?

```ts
occlusionNoPhysics?: number;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:15](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L15)

***

### occlusionOverruns?

```ts
occlusionOverruns?: number;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:15](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L15)

***

### occlusionRays?

```ts
occlusionRays?: number;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:15](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L15)

***

### occlusionSources?

```ts
occlusionSources?: number;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:15](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L15)

***

### occlusionUsedMs?

```ts
occlusionUsedMs?: number;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:15](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L15)

***

### oldestOcclusionAgeFrames?

```ts
oldestOcclusionAgeFrames?: number;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:15](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L15)

***

### wideStarved?

```ts
wideStarved?: number;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:17](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L17)

***

### zoneMemoryKB?

```ts
zoneMemoryKB?: number;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:14](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L14)

***

### zonesActive?

```ts
zonesActive?: number;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:14](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L14)

***

### zonesFaded?

```ts
zonesFaded?: number;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:14](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L14)

***

### zonesRinging?

```ts
zonesRinging?: number;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:14](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L14)
