# Interface: AudioSnapshot

Defined in: [src/plugins/audio/runtime/Audio.ts:214](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/Audio.ts#L214)

ADR 0344: a snapshot of the project's mix, as game code reaches it (`Audio.snapshot(name)`).

## Properties

### active

```ts
readonly active: boolean;
```

Defined in: [src/plugins/audio/runtime/Audio.ts:219](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/Audio.ts#L219)

It is on now: fading in, on, held, or fading out.

***

### exists

```ts
readonly exists: boolean;
```

Defined in: [src/plugins/audio/runtime/Audio.ts:217](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/Audio.ts#L217)

The project has a snapshot by this name.

***

### name

```ts
readonly name: string;
```

Defined in: [src/plugins/audio/runtime/Audio.ts:215](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/Audio.ts#L215)

## Methods

### start()

```ts
start(fadeSeconds?): void;
```

Defined in: [src/plugins/audio/runtime/Audio.ts:221](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/Audio.ts#L221)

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

Defined in: [src/plugins/audio/runtime/Audio.ts:223](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/Audio.ts#L223)

Fade it out over its fade-out time (or `fadeSeconds`), once its hold time is over. A base snapshot is always on.

#### Parameters

##### fadeSeconds?

`number`

#### Returns

`void`
