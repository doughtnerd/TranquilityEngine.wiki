# Interface: AudioMarkerEvent

Defined in: [src/engine/audio/markerTypes.ts:13](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/audio/markerTypes.ts#L13)

What `onMarker` and `onAudioMarker` pass: the marker, the sample it is in and its heard time.

## Properties

### name

```ts
name: string;
```

Defined in: [src/engine/audio/markerTypes.ts:16](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/audio/markerTypes.ts#L16)

The marker's name.

***

### sample

```ts
sample: string;
```

Defined in: [src/engine/audio/markerTypes.ts:18](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/audio/markerTypes.ts#L18)

The sample path it is in.

***

### time

```ts
time: number;
```

Defined in: [src/engine/audio/markerTypes.ts:20](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/audio/markerTypes.ts#L20)

Heard time (seconds, `Audio.time`'s base) it passed at.

***

### type

```ts
type: AudioMarkerType;
```

Defined in: [src/engine/audio/markerTypes.ts:14](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/audio/markerTypes.ts#L14)
