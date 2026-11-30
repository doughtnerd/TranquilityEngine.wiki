# Interface: AudioSnapshot

Defined in: [src/plugins/audio/runtime/mix/scriptMix.ts:34](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/mix/scriptMix.ts#L34)

ADR 0344: a snapshot of the project's mix, as game code reaches it (`Audio.snapshot(name)`).

## Properties

### active

```ts
readonly active: boolean;
```

Defined in: [src/plugins/audio/runtime/mix/scriptMix.ts:39](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/mix/scriptMix.ts#L39)

It is on now: fading in, on, held, or fading out.

***

### exists

```ts
readonly exists: boolean;
```

Defined in: [src/plugins/audio/runtime/mix/scriptMix.ts:37](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/mix/scriptMix.ts#L37)

The project has a snapshot by this name.

***

### name

```ts
readonly name: string;
```

Defined in: [src/plugins/audio/runtime/mix/scriptMix.ts:35](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/mix/scriptMix.ts#L35)

## Methods

### start()

```ts
start(fadeSeconds?): void;
```

Defined in: [src/plugins/audio/runtime/mix/scriptMix.ts:41](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/mix/scriptMix.ts#L41)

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

Defined in: [src/plugins/audio/runtime/mix/scriptMix.ts:43](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/mix/scriptMix.ts#L43)

Fade it out over its fade-out time (or `fadeSeconds`), once its hold time is over. A base snapshot is always on.

#### Parameters

##### fadeSeconds?

`number`

#### Returns

`void`
