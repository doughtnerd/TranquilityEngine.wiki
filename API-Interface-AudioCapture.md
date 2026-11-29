# Interface: AudioCapture

Defined in: [src/plugins/audio/runtime/capture/capture.ts:65](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/capture/capture.ts#L65)

`Audio.capture` (§1.2).

## Properties

### bytes

```ts
readonly bytes: number;
```

Defined in: [src/plugins/audio/runtime/capture/capture.ts:70](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/capture/capture.ts#L70)

***

### seconds

```ts
readonly seconds: number;
```

Defined in: [src/plugins/audio/runtime/capture/capture.ts:69](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/capture/capture.ts#L69)

The ring's content, seconds; 0 while idle.

***

### state

```ts
readonly state: AudioCaptureState;
```

Defined in: [src/plugins/audio/runtime/capture/capture.ts:67](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/capture/capture.ts#L67)

"idle" -> "loading" (recorder chunk fetching) -> "recording" -> "stopped" (a take exists to save).

***

### truncated

```ts
readonly truncated: boolean;
```

Defined in: [src/plugins/audio/runtime/capture/capture.ts:72](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/capture/capture.ts#L72)

True when the ring wrapped over the take's start: the file begins at a later keyframe and is marked truncated.

## Methods

### mark()

```ts
mark(text): void;
```

Defined in: [src/plugins/audio/runtime/capture/capture.ts:78](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/capture/capture.ts#L78)

A timeline marker at the current frame, cut to `CAPTURE_MARKER_MAX_BYTES` (120) UTF-8 bytes. No-op while no ring runs.

#### Parameters

##### text

`string`

#### Returns

`void`

***

### save()

```ts
save(name?): Promise<string>;
```

Defined in: [src/plugins/audio/runtime/capture/capture.ts:80](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/capture/capture.ts#L80)

Compress and save the take; resolves with the web file name or the app-data path. Rejects with "nothing recorded: call Audio.capture.start() first" when there is no take.

#### Parameters

##### name?

`string`

#### Returns

`Promise`\<`string`\>

***

### start()

```ts
start(): Promise<void>;
```

Defined in: [src/plugins/audio/runtime/capture/capture.ts:74](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/capture/capture.ts#L74)

Load the recorder (a lazy chunk) and begin a take. Resolves once recording; rejects with a message if the chunk or the core is unavailable. A second call while recording joins it, writes a marker and resolves at once.

#### Returns

`Promise`\<`void`\>

***

### stop()

```ts
stop(): void;
```

Defined in: [src/plugins/audio/runtime/capture/capture.ts:76](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/capture/capture.ts#L76)

End the caller's hold. The ring keeps recording while the Profiler panel is open (one ring, shared).

#### Returns

`void`
