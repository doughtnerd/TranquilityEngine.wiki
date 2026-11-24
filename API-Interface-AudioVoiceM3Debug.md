# Interface: AudioVoiceM3Debug

Defined in: [src/plugins/audio/runtime/debugTypes.ts:76](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L76)

ADR 0162 §1.6 (K0): what a voice row gains in `AudioDebugInfo.voices`. All optional until the tasks that fill them merge.

## Properties

### aux?

```ts
aux?: 
  | {
  bus: string;
  level: number;
}
  | null;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:86](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L86)

***

### bed?

```ts
bed?: number | null;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:79](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L79)

The bed slot this voice mixes into, or null.

***

### doppler?

```ts
doppler?: number;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:82](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L82)

The Doppler factor folded into its pitch (1 none).

***

### filter?

```ts
filter?: object;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:84](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L84)

#### highpassHz

```ts
highpassHz: number;
```

#### lowpassBy

```ts
lowpassBy: 
  | "occlusion"
  | "parent"
  | "event"
  | "automation"
  | "bus"
  | "snapshot"
  | null;
```

#### lowpassHz

```ts
lowpassHz: number;
```

***

### kindDwellMs?

```ts
kindDwellMs?: number;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:80](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L80)

***

### occlusion?

```ts
occlusion?: object;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:83](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L83)

#### ageFrames

```ts
ageFrames: number;
```

#### collider

```ts
collider: string | null;
```

#### cutoffHz

```ts
cutoffHz: number;
```

#### gain

```ts
gain: number;
```

#### hits

```ts
hits: number;
```

#### material

```ts
material: string;
```

***

### panner?

```ts
panner?: AudioPanner;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:77](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L77)

***

### sends?

```ts
sends?: object[];
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:85](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L85)

#### level

```ts
level: number;
```

#### zone

```ts
zone: string;
```
