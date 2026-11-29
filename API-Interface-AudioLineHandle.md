# Interface: AudioLineHandle

Defined in: [src/plugins/audio/runtime/localisation/lines.ts:54](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/localisation/lines.ts#L54)

ADR 0354 §5, 0355 §5: a voice-over line's handle (`Audio.line`, `Audio.say`).

## Extends

- [`AudioPlaylistHandle`](API-Interface-AudioPlaylistHandle)

## Properties

### duration

```ts
readonly duration: number;
```

Defined in: [src/plugins/audio/runtime/localisation/lines.ts:62](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/localisation/lines.ts#L62)

Seconds of the heard file, or the subtitle's reading time for a subtitle-only line.

***

### event

```ts
readonly event: string | null;
```

Defined in: [src/plugins/audio/runtime/localisation/lines.ts:67](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/localisation/lines.ts#L67)

ADR 0355 §5: the dialogue event that said it; null for `Audio.line`.

***

### finished

```ts
readonly finished: Promise<LineEnd>;
```

Defined in: [src/plugins/audio/runtime/localisation/lines.ts:63](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/localisation/lines.ts#L63)

***

### key

```ts
readonly key: string;
```

Defined in: [src/plugins/audio/runtime/localisation/lines.ts:55](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/localisation/lines.ts#L55)

***

### language

```ts
readonly language: string | null;
```

Defined in: [src/plugins/audio/runtime/localisation/lines.ts:58](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/localisation/lines.ts#L58)

The language actually heard (after fallback); null when nothing plays (subtitle-only, refused).

***

### music

```ts
readonly music: MusicHandle | undefined;
```

Defined in: [src/engine/core/musicEvents.ts:45](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/musicEvents.ts#L45)

The music state; undefined unless the event's root is a segment, playlist or musicSwitch.

#### Inherited from

[`AudioPlaylistHandle`](API-Interface-AudioPlaylistHandle).[`music`](API-Interface-AudioPlaylistHandle#music)

***

### occlusion

```ts
readonly occlusion: number;
```

Defined in: [src/plugins/audio/runtime/backendSeam.ts:62](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/backendSeam.ts#L62)

ADR 0162 §1.1: the smoothed dry occlusion gain (1 open, lower as walls muffle it), read from the main-thread mirror.

#### Inherited from

[`AudioPlaylistHandle`](API-Interface-AudioPlaylistHandle).[`occlusion`](API-Interface-AudioPlaylistHandle#occlusion)

***

### panner

```ts
readonly panner: AudioPanner | null;
```

Defined in: [src/plugins/audio/runtime/backendSeam.ts:60](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/backendSeam.ts#L60)

ADR 0162 §1.1: the panner the sound uses ("flat", "equalPower", "hrtf", "bed" or "ambisonic"), read from the main-thread mirror; null once it has ended.

#### Inherited from

[`AudioPlaylistHandle`](API-Interface-AudioPlaylistHandle).[`panner`](API-Interface-AudioPlaylistHandle#panner)

***

### path

```ts
readonly path: readonly string[] | null;
```

Defined in: [src/plugins/audio/runtime/localisation/lines.ts:69](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/localisation/lines.ts#L69)

ADR 0355 §5: the event's path that matched; null for `Audio.line`.

***

### paused

```ts
readonly paused: boolean;
```

Defined in: [src/plugins/audio/runtime/backendSeam.ts:269](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/backendSeam.ts#L269)

ADR 0362 §1: true from `pause()` until `resume()` or `stop()`.

#### Inherited from

[`AudioPlaylistHandle`](API-Interface-AudioPlaylistHandle).[`paused`](API-Interface-AudioPlaylistHandle#paused)

***

### playing

```ts
readonly playing: boolean;
```

Defined in: [src/plugins/audio/runtime/backendSeam.ts:52](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/backendSeam.ts#L52)

True from the call to `playOneShot` until the sound ends or is stopped. Virtual, bus-muted, locked and waiting-for-data sounds are playing (they exist and keep time). Stolen and failed sounds are not. Natural ends are seen up to one frame late.

#### Inherited from

[`AudioPlaylistHandle`](API-Interface-AudioPlaylistHandle).[`playing`](API-Interface-AudioPlaylistHandle#playing)

***

### position

```ts
position: Vec3Like | null;
```

Defined in: [src/plugins/audio/runtime/backendSeam.ts:247](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/backendSeam.ts#L247)

Where a spatial playlist plays; set it to move it. Null for a flat one.

#### Inherited from

[`AudioPlaylistHandle`](API-Interface-AudioPlaylistHandle).[`position`](API-Interface-AudioPlaylistHandle#position)

***

### reason

```ts
readonly reason: AudioReason | null;
```

Defined in: [src/plugins/audio/runtime/backendSeam.ts:54](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/backendSeam.ts#L54)

Why it isn't audible (while `playing`) or why it ended early ("stolen", "failed"); null when audible, or finished or stopped normally.

#### Inherited from

[`AudioPlaylistHandle`](API-Interface-AudioPlaylistHandle).[`reason`](API-Interface-AudioPlaylistHandle#reason)

***

### speaker

```ts
readonly speaker: string | null;
```

Defined in: [src/plugins/audio/runtime/localisation/lines.ts:56](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/localisation/lines.ts#L56)

***

### state

```ts
readonly state: "playing" | "ended" | "queued";
```

Defined in: [src/plugins/audio/runtime/localisation/lines.ts:65](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/localisation/lines.ts#L65)

ADR 0355 §5: waiting in its speaker channel's queue, playing, or over.

***

### text

```ts
readonly text: string | null;
```

Defined in: [src/plugins/audio/runtime/localisation/lines.ts:60](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/localisation/lines.ts#L60)

The subtitle in the subtitle language, read live; null without one.

## Methods

### fade()

```ts
fade(to, seconds): void;
```

Defined in: [src/plugins/audio/runtime/backendSeam.ts:58](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/backendSeam.ts#L58)

Ease this sound's own gain multiplier to `to` (linear, 0..4) over `seconds` (0 = at once).

#### Parameters

##### to

`number`

##### seconds

`number`

#### Returns

`void`

#### Inherited from

[`AudioPlaylistHandle`](API-Interface-AudioPlaylistHandle).[`fade`](API-Interface-AudioPlaylistHandle#fade)

***

### getParameter()

```ts
getParameter(name): string | number | undefined;
```

Defined in: [src/plugins/audio/runtime/backendSeam.ts:245](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/backendSeam.ts#L245)

One of the playlist's parameters, else a global one; undefined if neither.

#### Parameters

##### name

`string`

#### Returns

`string` \| `number` \| `undefined`

#### Inherited from

[`AudioPlaylistHandle`](API-Interface-AudioPlaylistHandle).[`getParameter`](API-Interface-AudioPlaylistHandle#getparameter)

***

### onMarker()

```ts
onMarker(type, fn): () => void;
```

Defined in: [src/plugins/audio/runtime/backendSeam.ts:258](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/backendSeam.ts#L258)

Call `fn` each time a Cue, Exit or Hit marker of a playing sample, or a sequence's `cue` or `exit` marker, passes.
Returns an unsubscribe function. Markers are found on main from the planned playhead or voice position and reported on
the first frame whose heard clock has passed them (`e.time` is the exact heard time).

#### Parameters

##### type

[`AudioMarkerType`](API-Type-AudioMarkerType)

##### fn

(`e`) => `void`

#### Returns

() => `void`

#### Inherited from

[`AudioPlaylistHandle`](API-Interface-AudioPlaylistHandle).[`onMarker`](API-Interface-AudioPlaylistHandle#onmarker)

***

### onMusic()

```ts
onMusic(kind, fn): () => void;
```

Defined in: [src/engine/core/musicEvents.ts:50](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/musicEvents.ts#L50)

Subscribe to beat, bar or cue events of this music instance, for scripts that `Audio.play` music with no node (M4c;
owner decision 3). Returns an unsubscribe function. A non-music handle returns a no-op function.

#### Parameters

##### kind

[`MusicKind`](API-Type-MusicKind)

##### fn

(`e`) => `void`

#### Returns

() => `void`

#### Inherited from

[`AudioPlaylistHandle`](API-Interface-AudioPlaylistHandle).[`onMusic`](API-Interface-AudioPlaylistHandle#onmusic)

***

### pause()

```ts
pause(): void;
```

Defined in: [src/plugins/audio/runtime/backendSeam.ts:265](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/backendSeam.ts#L265)

ADR 0362 §1: hold the playback where it is: its voices, timers, sequence clock and pending picks wait, and `resume()`
continues it from that same position (the musical clock, markers and beat callbacks hold too). Pausing a paused
playback, or resuming one that isn't paused, does nothing; `stop()` stops a paused one. Changes to its parameters
while paused take effect when it resumes.

#### Returns

`void`

#### Inherited from

[`AudioPlaylistHandle`](API-Interface-AudioPlaylistHandle).[`pause`](API-Interface-AudioPlaylistHandle#pause)

***

### release()

```ts
release(): void;
```

Defined in: [src/plugins/audio/runtime/backendSeam.ts:252](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/backendSeam.ts#L252)

Key-off: held loops end by their exit settings, a Blend's envelope releases, a continuous Queue stops picking; the
instance ends when its voices do (an `untilStopped` playlist too). A no-op without any of those.

#### Returns

`void`

#### Inherited from

[`AudioPlaylistHandle`](API-Interface-AudioPlaylistHandle).[`release`](API-Interface-AudioPlaylistHandle#release)

***

### resume()

```ts
resume(): void;
```

Defined in: [src/plugins/audio/runtime/backendSeam.ts:267](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/backendSeam.ts#L267)

ADR 0362 §1: continue a paused playback from where it held. A no-op when it isn't paused.

#### Returns

`void`

#### Inherited from

[`AudioPlaylistHandle`](API-Interface-AudioPlaylistHandle).[`resume`](API-Interface-AudioPlaylistHandle#resume)

***

### setParameter()

```ts
setParameter(name, value): void;
```

Defined in: [src/plugins/audio/runtime/backendSeam.ts:243](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/backendSeam.ts#L243)

Set one of the playlist's own parameters (labelled ones by label). Unknown names warn once.

#### Parameters

##### name

`string`

##### value

`string` \| `number`

#### Returns

`void`

#### Inherited from

[`AudioPlaylistHandle`](API-Interface-AudioPlaylistHandle).[`setParameter`](API-Interface-AudioPlaylistHandle#setparameter)

***

### stop()

```ts
stop(fadeSeconds?): void;
```

Defined in: [src/plugins/audio/runtime/backendSeam.ts:56](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/backendSeam.ts#L56)

Stop now, or fade to silence over `fadeSeconds` (default 0) and stop. A second call is a no-op.

#### Parameters

##### fadeSeconds?

`number`

#### Returns

`void`

#### Inherited from

[`AudioPlaylistHandle`](API-Interface-AudioPlaylistHandle).[`stop`](API-Interface-AudioPlaylistHandle#stop)

***

### trigger()

```ts
trigger(name): boolean;
```

Defined in: [src/engine/core/musicEvents.ts:55](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/musicEvents.ts#L55)

Fire the stinger whose `trigger` is `name`. True when accepted; false when unknown, dropped by `dontRepeat` or
`ifTooLate: "skip"`, or the pool refused it (the debug rows say which).

#### Parameters

##### name

`string`

#### Returns

`boolean`

#### Inherited from

[`AudioPlaylistHandle`](API-Interface-AudioPlaylistHandle).[`trigger`](API-Interface-AudioPlaylistHandle#trigger)

***

### viseme()

```ts
viseme(): AudioViseme | null;
```

Defined in: [src/plugins/audio/runtime/localisation/lines.ts:71](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/localisation/lines.ts#L71)

The mouth shape at the heard time (ADR 0354 §7); null without lip-sync data or while nothing plays.

#### Returns

[`AudioViseme`](API-Interface-AudioViseme) \| `null`
