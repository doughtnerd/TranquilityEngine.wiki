# Interface: AudioLineEvent

Defined in: [src/plugins/audio/runtime/localisation/lines.ts:75](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/localisation/lines.ts#L75)

`Audio.onLine`'s event (ADR 0354 §5, 0357 §1, 0355 §5).

## Properties

### duration

```ts
duration: number;
```

Defined in: [src/plugins/audio/runtime/localisation/lines.ts:83](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/localisation/lines.ts#L83)

***

### event?

```ts
event?: string;
```

Defined in: [src/plugins/audio/runtime/localisation/lines.ts:91](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/localisation/lines.ts#L91)

The dialogue event that said it (absent for `Audio.line`).

***

### key

```ts
key: string;
```

Defined in: [src/plugins/audio/runtime/localisation/lines.ts:77](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/localisation/lines.ts#L77)

***

### language

```ts
language: string | null;
```

Defined in: [src/plugins/audio/runtime/localisation/lines.ts:79](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/localisation/lines.ts#L79)

***

### marker?

```ts
marker?: AudioMarkerEvent;
```

Defined in: [src/plugins/audio/runtime/localisation/lines.ts:87](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/localisation/lines.ts#L87)

Phase `marker`: a Cue marker of the line's file.

***

### phase

```ts
phase: "start" | "end" | "marker";
```

Defined in: [src/plugins/audio/runtime/localisation/lines.ts:76](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/localisation/lines.ts#L76)

***

### reason?

```ts
reason?: "ended" | "stopped" | "interrupted";
```

Defined in: [src/plugins/audio/runtime/localisation/lines.ts:89](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/localisation/lines.ts#L89)

Phase `end`.

***

### speaker

```ts
speaker: string | null;
```

Defined in: [src/plugins/audio/runtime/localisation/lines.ts:78](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/localisation/lines.ts#L78)

***

### text

```ts
text: string | null;
```

Defined in: [src/plugins/audio/runtime/localisation/lines.ts:80](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/localisation/lines.ts#L80)

***

### textKey

```ts
textKey: string | null;
```

Defined in: [src/plugins/audio/runtime/localisation/lines.ts:82](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/localisation/lines.ts#L82)

The subtitle's string key, so a display can re-resolve it on a language change; null when never subtitled.

***

### time

```ts
time: number;
```

Defined in: [src/plugins/audio/runtime/localisation/lines.ts:85](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/localisation/lines.ts#L85)

Heard time (`Audio.time`'s base).
