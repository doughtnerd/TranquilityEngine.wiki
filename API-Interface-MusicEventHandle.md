# Interface: MusicEventHandle

Defined in: [src/engine/audio/musicTypes.ts:40](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/audio/musicTypes.ts#L40)

The part of a playing event's handle that music callbacks carry (§1.2). The audio plugin's `AudioEventHandle`
extends this; the engine names only this shape so it never imports the plugin.

## Extended by

- [`AudioPlaylistHandle`](API-Interface-AudioPlaylistHandle)

## Properties

### music

```ts
readonly music: MusicHandle | undefined;
```

Defined in: [src/engine/audio/musicTypes.ts:44](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/audio/musicTypes.ts#L44)

The music state; undefined unless the event's root is a segment, playlist or musicSwitch.

***

### playing

```ts
readonly playing: boolean;
```

Defined in: [src/engine/audio/musicTypes.ts:42](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/audio/musicTypes.ts#L42)

True until the instance ends or is stopped.

## Methods

### onMusic()

```ts
onMusic(kind, fn): () => void;
```

Defined in: [src/engine/audio/musicTypes.ts:49](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/audio/musicTypes.ts#L49)

Subscribe to beat, bar or cue events of this music instance, for scripts that `Audio.play` music with no node (M4c;
owner decision 3). Returns an unsubscribe function. A non-music handle returns a no-op function.

#### Parameters

##### kind

[`MusicKind`](API-Type-MusicKind)

##### fn

(`e`) => `void`

#### Returns

() => `void`

***

### trigger()

```ts
trigger(name): boolean;
```

Defined in: [src/engine/audio/musicTypes.ts:54](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/audio/musicTypes.ts#L54)

Fire the stinger whose `trigger` is `name`. True when accepted; false when unknown, dropped by `dontRepeat` or
`ifTooLate: "skip"`, or the pool refused it (the debug rows say which).

#### Parameters

##### name

`string`

#### Returns

`boolean`
