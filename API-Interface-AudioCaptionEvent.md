# Interface: AudioCaptionEvent

Defined in: [src/plugins/audio/runtime/localisation/captions.ts:18](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/localisation/captions.ts#L18)

`Audio.onCaption`'s event.

## Properties

### duration

```ts
duration: number | null;
```

Defined in: [src/plugins/audio/runtime/localisation/captions.ts:28](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/localisation/captions.ts#L28)

Seconds; null for a looping or open-ended instance.

***

### key

```ts
key: string;
```

Defined in: [src/plugins/audio/runtime/localisation/captions.ts:22](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/localisation/captions.ts#L22)

***

### pan

```ts
pan: number | null;
```

Defined in: [src/plugins/audio/runtime/localisation/captions.ts:30](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/localisation/captions.ts#L30)

-1..1 relative to the listener for a positioned instance, else null.

***

### phase

```ts
phase: "start" | "end";
```

Defined in: [src/plugins/audio/runtime/localisation/captions.ts:19](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/localisation/captions.ts#L19)

***

### playlist

```ts
playlist: string;
```

Defined in: [src/plugins/audio/runtime/localisation/captions.ts:21](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/localisation/captions.ts#L21)

The playlist's project path.

***

### text

```ts
text: string | null;
```

Defined in: [src/plugins/audio/runtime/localisation/captions.ts:24](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/localisation/captions.ts#L24)

In the subtitle language; null when the captions table has no text for the key.

***

### time

```ts
time: number;
```

Defined in: [src/plugins/audio/runtime/localisation/captions.ts:26](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/localisation/captions.ts#L26)

Heard time (`Audio.time`'s base).
