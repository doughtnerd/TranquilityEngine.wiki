# Interface: AudioLineEvent

Defined in: [src/plugins/audio/runtime/localisation/lines.ts:76](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/localisation/lines.ts#L76)

`Audio.onLine`'s event (ADR 0354 §5, 0357 §1, 0355 §5).

## Properties

### duration

```ts
duration: number;
```

Defined in: [src/plugins/audio/runtime/localisation/lines.ts:84](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/localisation/lines.ts#L84)

***

### event?

```ts
event?: string;
```

Defined in: [src/plugins/audio/runtime/localisation/lines.ts:92](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/localisation/lines.ts#L92)

The dialogue event that said it (absent for `Audio.line`).

***

### key

```ts
key: string;
```

Defined in: [src/plugins/audio/runtime/localisation/lines.ts:78](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/localisation/lines.ts#L78)

***

### language

```ts
language: string | null;
```

Defined in: [src/plugins/audio/runtime/localisation/lines.ts:80](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/localisation/lines.ts#L80)

***

### marker?

```ts
marker?: AudioMarkerEvent;
```

Defined in: [src/plugins/audio/runtime/localisation/lines.ts:88](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/localisation/lines.ts#L88)

Phase `marker`: a Cue marker of the line's file.

***

### phase

```ts
phase: "start" | "end" | "marker";
```

Defined in: [src/plugins/audio/runtime/localisation/lines.ts:77](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/localisation/lines.ts#L77)

***

### reason?

```ts
reason?: "ended" | "stopped" | "interrupted";
```

Defined in: [src/plugins/audio/runtime/localisation/lines.ts:90](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/localisation/lines.ts#L90)

Phase `end`.

***

### speaker

```ts
speaker: string | null;
```

Defined in: [src/plugins/audio/runtime/localisation/lines.ts:79](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/localisation/lines.ts#L79)

***

### text

```ts
text: string | null;
```

Defined in: [src/plugins/audio/runtime/localisation/lines.ts:81](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/localisation/lines.ts#L81)

***

### textKey

```ts
textKey: string | null;
```

Defined in: [src/plugins/audio/runtime/localisation/lines.ts:83](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/localisation/lines.ts#L83)

The subtitle's string key, so a display can re-resolve it on a language change; null when never subtitled.

***

### time

```ts
time: number;
```

Defined in: [src/plugins/audio/runtime/localisation/lines.ts:86](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/localisation/lines.ts#L86)

Heard time (`Audio.time`'s base).
