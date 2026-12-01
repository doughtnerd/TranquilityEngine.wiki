# Class: AudioSource

Defined in: [src/plugins/audio/runtime/AudioSource.ts:62](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/AudioSource.ts#L62)

Plays a clip from its node. With `spatial` on it sounds from the node's position, panning and
fading with distance from the World's AudioListener (ADR 0074).

## Extends

- [`Component`](API-Class-Component)

## Implements

- `AwakeWaiter`

## Constructors

### Constructor

```ts
new AudioSource(): AudioSource;
```

#### Returns

`AudioSource`

#### Inherited from

[`Component`](API-Class-Component).[`constructor`](API-Class-Component#constructor)

## Properties

### ambisonicYaw

```ts
ambisonicYaw: number = 0;
```

Defined in: [src/plugins/audio/runtime/AudioSource.ts:93](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/AudioSource.ts#L93)

***

### clip

```ts
clip: string = "";
```

Defined in: [src/plugins/audio/runtime/AudioSource.ts:68](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/AudioSource.ts#L68)

What to play: a clip (an audio file) or a playlist (`*.playlist.json`, ADR 0343). For a playlist, `loop` and `spatial`
come from the asset and `minDistance`/`maxDistance` stretch its attenuation; `volume` and `pitch` still apply on top.
An old audio event file (`*.audioevent.json`) is refused with a message naming the migration.

***

### dopplerLevel

```ts
dopplerLevel: number = 1;
```

Defined in: [src/plugins/audio/runtime/AudioSource.ts:90](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/AudioSource.ts#L90)

***

### loop

```ts
loop: boolean = false;
```

Defined in: [src/plugins/audio/runtime/AudioSource.ts:70](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/AudioSource.ts#L70)

***

### maxDistance

```ts
maxDistance: number = 100;
```

Defined in: [src/plugins/audio/runtime/AudioSource.ts:79](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/AudioSource.ts#L79)

Spatial: the distance where the falloff stops, in metres.

***

### minDistance

```ts
minDistance: number = 1;
```

Defined in: [src/plugins/audio/runtime/AudioSource.ts:77](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/AudioSource.ts#L77)

Spatial: full volume inside this distance, in metres.

***

### occlusion

```ts
occlusion: boolean = true;
```

Defined in: [src/plugins/audio/runtime/AudioSource.ts:89](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/AudioSource.ts#L89)

***

### output

```ts
output: string = "";
```

Defined in: [src/plugins/audio/runtime/AudioSource.ts:84](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/AudioSource.ts#L84)

The mixer bus this sound plays on (ADR 0097): a bus name from the project's Audio settings. Empty is Master.

***

### pitch

```ts
pitch: number = 1;
```

Defined in: [src/plugins/audio/runtime/AudioSource.ts:73](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/AudioSource.ts#L73)

Playback speed and pitch: 1 is normal, 2 an octave up.

***

### playOnAwake

```ts
playOnAwake: boolean = true;
```

Defined in: [src/plugins/audio/runtime/AudioSource.ts:71](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/AudioSource.ts#L71)

***

### priority

```ts
priority: number = 128;
```

Defined in: [src/plugins/audio/runtime/AudioSource.ts:86](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/AudioSource.ts#L86)

0..255. Mostly decides who is stolen when a voice limit is hit.

***

### reverbSend

```ts
reverbSend: number = 1;
```

Defined in: [src/plugins/audio/runtime/AudioSource.ts:91](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/AudioSource.ts#L91)

***

### reverbSendCurve

```ts
reverbSendCurve: Curve;
```

Defined in: [src/plugins/audio/runtime/AudioSource.ts:92](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/AudioSource.ts#L92)

***

### rolloff

```ts
rolloff: Rolloff = "inverse";
```

Defined in: [src/plugins/audio/runtime/AudioSource.ts:81](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/AudioSource.ts#L81)

Spatial: how volume falls between `minDistance` and `maxDistance`.

***

### spatial

```ts
spatial: boolean = false;
```

Defined in: [src/plugins/audio/runtime/AudioSource.ts:75](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/AudioSource.ts#L75)

Sound from the node's position instead of flat. On the Babylon fallback, clips that stream play flat.

***

### volume

```ts
volume: number = 1;
```

Defined in: [src/plugins/audio/runtime/AudioSource.ts:69](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/AudioSource.ts#L69)

## Accessors

### enabled

#### Get Signature

```ts
get enabled(): boolean;
```

Defined in: [src/engine/core/Component.ts:62](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L62)

##### Returns

`boolean`

#### Set Signature

```ts
set enabled(value): void;
```

Defined in: [src/engine/core/Component.ts:66](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L66)

##### Parameters

###### value

`boolean`

##### Returns

`void`

#### Inherited from

[`Component`](API-Class-Component).[`enabled`](API-Class-Component#enabled)

***

### gameObject

#### Get Signature

```ts
get gameObject(): GameObject;
```

Defined in: [src/engine/core/Component.ts:42](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L42)

Unity-style alias for `node`.

##### Returns

[`GameObject`](API-Class-GameObject)

#### Inherited from

[`Component`](API-Class-Component).[`gameObject`](API-Class-Component#gameobject)

***

### isActiveAndEnabled

#### Get Signature

```ts
get isActiveAndEnabled(): boolean;
```

Defined in: [src/engine/core/Component.ts:73](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L73)

True when enabled, the node is active in the hierarchy, and the node is in a loaded world.

##### Returns

`boolean`

#### Inherited from

[`Component`](API-Class-Component).[`isActiveAndEnabled`](API-Class-Component#isactiveandenabled)

***

### isPlaying

#### Get Signature

```ts
get isPlaying(): boolean;
```

Defined in: [src/plugins/audio/runtime/AudioSource.ts:137](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/AudioSource.ts#L137)

##### Returns

`boolean`

***

### node

#### Get Signature

```ts
get node(): GameObject;
```

Defined in: [src/engine/core/Component.ts:37](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L37)

The node this component is on.

##### Returns

[`GameObject`](API-Class-GameObject)

#### Inherited from

[`Component`](API-Class-Component).[`node`](API-Class-Component#node)

***

### occlusionGain

#### Get Signature

```ts
get occlusionGain(): number;
```

Defined in: [src/plugins/audio/runtime/AudioSource.ts:126](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/AudioSource.ts#L126)

ADR 0162 §1.2 (`occlusionGain`: the field `occlusion` holds the switch): the playing sound's smoothed dry occlusion gain, 1 open (and while not playing).

##### Returns

`number`

***

### owner

#### Get Signature

```ts
get owner(): GameObject;
```

Defined in: [src/engine/core/Component.ts:50](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L50)

The node this component acts for: the node itself when attached directly, or the parent
node when this component lives on a component node (ADR 0009).

##### Returns

[`GameObject`](API-Class-GameObject)

#### Inherited from

[`Component`](API-Class-Component).[`owner`](API-Class-Component#owner)

***

### panner

#### Get Signature

```ts
get panner(): AudioPanner | null;
```

Defined in: [src/plugins/audio/runtime/AudioSource.ts:132](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/AudioSource.ts#L132)

ADR 0162 §1.2: the panner the playing sound uses, or null when not playing (or on a backend without panners).

##### Returns

[`AudioPanner`](API-Type-AudioPanner) \| `null`

***

### time

#### Get Signature

```ts
get time(): Readonly<TimeState>;
```

Defined in: [src/engine/core/Component.ts:98](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L98)

This component's World's clock (ADR 0032): the same values as `Time`, but safe to read
outside the World's frame too (after an `await`, say).

##### Returns

`Readonly`\<[`TimeState`](API-Interface-TimeState)\>

#### Inherited from

[`Component`](API-Class-Component).[`time`](API-Class-Component#time)

***

### transform

#### Get Signature

```ts
get transform(): Transform;
```

Defined in: [src/engine/core/Component.ts:56](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L56)

The Transform of the node this component is on, if it has one.

##### Returns

[`Transform`](API-Class-Transform)

#### Inherited from

[`Component`](API-Class-Component).[`transform`](API-Class-Component#transform)

***

### velocity

#### Get Signature

```ts
get velocity(): Vector3;
```

Defined in: [src/plugins/audio/runtime/AudioSource.ts:118](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/AudioSource.ts#L118)

ADR 0162 §1.2: the source's velocity in world units per second (Doppler). Read-only: the Doppler pass's estimate (zero while not playing, or on a backend without it).

##### Returns

[`Vector3`](API-Class-Vector3)

***

### world

#### Get Signature

```ts
get world(): WorldHandle;
```

Defined in: [src/engine/core/Component.ts:87](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L87)

A handle on this component's World (ADR 0132): the same one `Engine.findWorld` returns. Load
a scene into it, pause, connect or destroy it: `this.world.loadScene("scenes/level2.scene.json")`.
Throws for a World no Engine owns.

##### Returns

[`WorldHandle`](API-Interface-WorldHandle)

#### Inherited from

[`Component`](API-Class-Component).[`world`](API-Class-Component#world)

## Methods

### getParameter()

```ts
getParameter(name): string | number | undefined;
```

Defined in: [src/plugins/audio/runtime/AudioSource.ts:212](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/AudioSource.ts#L212)

One of the playing playlist's parameters (else a global one); undefined for a clip or when not playing.

#### Parameters

##### name

`string`

#### Returns

`string` \| `number` \| `undefined`

***

### instantiate()

```ts
instantiate(prefabPath, options?): GameObject;
```

Defined in: [src/engine/core/Component.ts:108](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L108)

Instantiate a prefab in this component's World (ADR 0034), like `GameObject.instantiate`.
Use it in code that may run after an `await`: by then the frame is over and the current World
is the Engine's default one, which may not be this component's. A `parent` from another
World throws.

#### Parameters

##### prefabPath

`string`

##### options?

[`InstantiateOptions`](API-Interface-InstantiateOptions) = `{}`

#### Returns

[`GameObject`](API-Class-GameObject)

#### Inherited from

[`Component`](API-Class-Component).[`instantiate`](API-Class-Component#instantiate)

***

### pause()

```ts
pause(): void;
```

Defined in: [src/plugins/audio/runtime/AudioSource.ts:192](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/AudioSource.ts#L192)

#### Returns

`void`

***

### play()

```ts
play(): void;
```

Defined in: [src/plugins/audio/runtime/AudioSource.ts:142](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/AudioSource.ts#L142)

#### Returns

`void`

***

### release()

```ts
release(): void;
```

Defined in: [src/plugins/audio/runtime/AudioSource.ts:220](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/AudioSource.ts#L220)

Key-off: the playing playlist's held loops, or a looping sample's held loop (ADR 0342, its sidecar's first loop),
end by their exit settings. Does nothing for a clip without a held loop.

#### Returns

`void`

***

### resume()

```ts
resume(): void;
```

Defined in: [src/plugins/audio/runtime/AudioSource.ts:199](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/AudioSource.ts#L199)

#### Returns

`void`

***

### setParameter()

```ts
setParameter(name, value): void;
```

Defined in: [src/plugins/audio/runtime/AudioSource.ts:207](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/AudioSource.ts#L207)

Set one of the playing playlist's own parameters. Does nothing for a clip.

#### Parameters

##### name

`string`

##### value

`string` \| `number`

#### Returns

`void`

***

### stop()

```ts
stop(): void;
```

Defined in: [src/plugins/audio/runtime/AudioSource.ts:238](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/AudioSource.ts#L238)

#### Returns

`void`
