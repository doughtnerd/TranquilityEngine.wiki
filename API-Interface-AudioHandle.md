# Interface: AudioHandle

Defined in: [src/plugins/audio/runtime/backend.ts:51](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/backend.ts#L51)

One sound started with `Audio.playOneShot` (§1). A value, safe to keep: once the voice ends or its slot is reused, every call is a no-op.

## Extended by

- [`AudioPlaylistHandle`](API-Interface-AudioPlaylistHandle)

## Properties

### occlusion

```ts
readonly occlusion: number;
```

Defined in: [src/plugins/audio/runtime/backend.ts:63](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/backend.ts#L63)

ADR 0162 §1.1: the smoothed dry occlusion gain (1 open, lower as walls muffle it), read from the main-thread mirror.

***

### panner

```ts
readonly panner: AudioPanner | null;
```

Defined in: [src/plugins/audio/runtime/backend.ts:61](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/backend.ts#L61)

ADR 0162 §1.1: the panner the sound uses ("flat", "equalPower", "hrtf", "bed" or "ambisonic"), read from the main-thread mirror; null once it has ended.

***

### playing

```ts
readonly playing: boolean;
```

Defined in: [src/plugins/audio/runtime/backend.ts:53](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/backend.ts#L53)

True from the call to `playOneShot` until the sound ends or is stopped. Virtual, bus-muted, locked and waiting-for-data sounds are playing (they exist and keep time). Stolen and failed sounds are not. Natural ends are seen up to one frame late.

***

### reason

```ts
readonly reason: AudioReason | null;
```

Defined in: [src/plugins/audio/runtime/backend.ts:55](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/backend.ts#L55)

Why it isn't audible (while `playing`) or why it ended early ("stolen", "failed"); null when audible, or finished or stopped normally.

## Methods

### fade()

```ts
fade(to, seconds): void;
```

Defined in: [src/plugins/audio/runtime/backend.ts:59](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/backend.ts#L59)

Ease this sound's own gain multiplier to `to` (linear, 0..4) over `seconds` (0 = at once).

#### Parameters

##### to

`number`

##### seconds

`number`

#### Returns

`void`

***

### stop()

```ts
stop(fadeSeconds?): void;
```

Defined in: [src/plugins/audio/runtime/backend.ts:57](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/backend.ts#L57)

Stop now, or fade to silence over `fadeSeconds` (default 0) and stop. A second call is a no-op.

#### Parameters

##### fadeSeconds?

`number`

#### Returns

`void`
