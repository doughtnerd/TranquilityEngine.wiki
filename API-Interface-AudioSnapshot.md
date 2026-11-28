# Interface: AudioSnapshot

Defined in: [src/plugins/audio/runtime/Audio.ts:213](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/Audio.ts#L213)

ADR 0344: a snapshot of the project's mix, as game code reaches it (`Audio.snapshot(name)`).

## Properties

### active

```ts
readonly active: boolean;
```

Defined in: [src/plugins/audio/runtime/Audio.ts:218](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/Audio.ts#L218)

It is on now: fading in, on, held, or fading out.

***

### exists

```ts
readonly exists: boolean;
```

Defined in: [src/plugins/audio/runtime/Audio.ts:216](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/Audio.ts#L216)

The project has a snapshot by this name.

***

### name

```ts
readonly name: string;
```

Defined in: [src/plugins/audio/runtime/Audio.ts:214](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/Audio.ts#L214)

## Methods

### start()

```ts
start(fadeSeconds?): void;
```

Defined in: [src/plugins/audio/runtime/Audio.ts:220](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/Audio.ts#L220)

Fade it in over its fade-in time (or `fadeSeconds`); the snapshots already on stay on and blend with it.

#### Parameters

##### fadeSeconds?

`number`

#### Returns

`void`

***

### stop()

```ts
stop(fadeSeconds?): void;
```

Defined in: [src/plugins/audio/runtime/Audio.ts:222](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/Audio.ts#L222)

Fade it out over its fade-out time (or `fadeSeconds`), once its hold time is over. A base snapshot is always on.

#### Parameters

##### fadeSeconds?

`number`

#### Returns

`void`
