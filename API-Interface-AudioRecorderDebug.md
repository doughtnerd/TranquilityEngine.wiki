# Interface: AudioRecorderDebug

Defined in: [src/plugins/audio/runtime/debugTypes.ts:160](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L160)

`Audio.debug().recorder` (§1.3; Rc2 fills it): the shared capture ring, null while none runs.

## Properties

### bytes

```ts
bytes: number;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:164](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L164)

***

### evicted

```ts
evicted: number;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:166](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L166)

***

### owners

```ts
owners: number;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:163](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L163)

Owners holding the ring (the Profiler panel, `Audio.capture`, the export's trigger).

***

### segments

```ts
segments: number;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:165](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L165)

***

### state

```ts
state: string;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:161](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L161)

***

### truncated

```ts
truncated: boolean;
```

Defined in: [src/plugins/audio/runtime/debugTypes.ts:167](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/debugTypes.ts#L167)
