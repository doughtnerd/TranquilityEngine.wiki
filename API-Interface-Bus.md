# Interface: Bus

Defined in: [src/engine/audio/mixer.ts:205](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/audio/mixer.ts#L205)

A bus, as game code sees it: `Audio.bus("Music").volume = 0.5`. A return is reached the same way. Unknown names give an inert bus.

## Properties

### name

```ts
readonly name: string;
```

Defined in: [src/engine/audio/mixer.ts:207](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/audio/mixer.ts#L207)

## Accessors

### activeVoices

#### Get Signature

```ts
get activeVoices(): number;
```

Defined in: [src/engine/audio/mixer.ts:229](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/audio/mixer.ts#L229)

Sounds playing on this bus right now.

##### Returns

`number`

***

### authoredMute

#### Get Signature

```ts
get authoredMute(): boolean;
```

Defined in: [src/engine/audio/mixer.ts:227](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/audio/mixer.ts#L227)

The project's mute, read-only to scripts.

##### Returns

`boolean`

***

### authoredVolume

#### Get Signature

```ts
get authoredVolume(): number;
```

Defined in: [src/engine/audio/mixer.ts:219](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/audio/mixer.ts#L219)

The project's fader (`audio.json`'s `volumeDb`, as a gain), read-only to scripts; the editor changes it through `mixer.apply`.

##### Returns

`number`

***

### duckGain

#### Get Signature

```ts
get duckGain(): number;
```

Defined in: [src/engine/audio/mixer.ts:235](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/audio/mixer.ts#L235)

The duck lane's gain, 1 = not ducked, 0..1. On the core backend, STATUS's `busDuck` (a block old, ADR 0172 §1.1); on the Babylon fallback, main's presence-duck computation.

##### Returns

`number`

***

### effectiveGain

#### Get Signature

```ts
get effectiveGain(): number;
```

Defined in: [src/engine/audio/mixer.ts:233](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/audio/mixer.ts#L233)

Product of every gain up the tree, all lanes: the level reaching the speakers from this bus.

##### Returns

`number`

***

### exists

#### Get Signature

```ts
get exists(): boolean;
```

Defined in: [src/engine/audio/mixer.ts:210](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/audio/mixer.ts#L210)

Whether the project has a bus (or a return) with this name.

##### Returns

`boolean`

***

### loudness

#### Get Signature

```ts
get loudness(): BusLoudness;
```

Defined in: [src/engine/audio/mixer.ts:239](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/audio/mixer.ts#L239)

Loudness readings and controls; a stable object allocated once per bus, like `peak`.

##### Returns

`BusLoudness`

***

### mute

#### Get Signature

```ts
get mute(): boolean;
```

Defined in: [src/engine/audio/mixer.ts:221](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/audio/mixer.ts#L221)

Runtime switch set by scripts, default false; effective mute = authored mute OR this OR a monitor control. Mute silences the bus and its sends.

##### Returns

`boolean`

#### Set Signature

```ts
set mute(m): void;
```

Defined in: [src/engine/audio/mixer.ts:222](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/audio/mixer.ts#L222)

##### Parameters

###### m

`boolean`

##### Returns

`void`

***

### peak

#### Get Signature

```ts
get peak(): number;
```

Defined in: [src/engine/audio/mixer.ts:231](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/audio/mixer.ts#L231)

The newest peak level on this bus (max of L and R, linear, decayed for display); 0 while the audio is locked. Declared by A1.6 (K10); fed by the core backend from STATUS (0 on the Babylon backend).

##### Returns

`number`

***

### solo

#### Get Signature

```ts
get solo(): boolean;
```

Defined in: [src/engine/audio/mixer.ts:224](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/audio/mixer.ts#L224)

While any bus is soloed, only soloed buses (and the buses they feed and pass through, and returns) are heard. Default false.

##### Returns

`boolean`

#### Set Signature

```ts
set solo(m): void;
```

Defined in: [src/engine/audio/mixer.ts:225](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/audio/mixer.ts#L225)

##### Parameters

###### m

`boolean`

##### Returns

`void`

***

### volume

#### Get Signature

```ts
get volume(): number;
```

Defined in: [src/engine/audio/mixer.ts:216](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/audio/mixer.ts#L216)

Runtime multiplier, linear 0..2, default 1, set by scripts. Acts on top of `authoredVolume`; never written to
audio.json. Authored 2 x runtime 2 = 4 is legal; the master limiter catches it. A fade in progress reads its
current value on the heard clock.

##### Returns

`number`

#### Set Signature

```ts
set volume(v): void;
```

Defined in: [src/engine/audio/mixer.ts:217](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/audio/mixer.ts#L217)

##### Parameters

###### v

`number`

##### Returns

`void`

## Methods

### fadeTo()

```ts
fadeTo(v, seconds): void;
```

Defined in: [src/engine/audio/mixer.ts:237](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/audio/mixer.ts#L237)

Ease `volume` to `v` over `seconds` (0 jumps over `BUS_MIN_RAMP_MS`, never an unramped step). One ramp record, not one per display frame.

#### Parameters

##### v

`number`

##### seconds

`number`

#### Returns

`void`
