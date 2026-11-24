# Interface: AudioBedDebug

Defined in: [src/plugins/audio/runtime/debugTypes.ts:21](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L21)

ADR 0162 §1.6 (K0): one bed slot in `AudioDebugInfo.beds`.

## Properties

### bus

```ts
bus: string;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:24](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L24)

The bus that hosts the bed.

***

### clips

```ts
clips: number;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:31](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L31)

Ambisonic clips decoded into this bed.

***

### costUs

```ts
costUs: number;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:32](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L32)

***

### denied

```ts
denied: object[];
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:28](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L28)

Buses that asked for a bed and didn't get one, and why (C15).

#### bus

```ts
bus: string;
```

#### reason

```ts
reason: string;
```

***

### sharing

```ts
sharing: string[];
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:26](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L26)

Buses mixing into this bed (`parent` beds and buses folded in by gain).

***

### slot

```ts
slot: number;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:22](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L22)

***

### voices

```ts
voices: number;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:29](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L29)
