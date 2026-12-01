# Interface: LineOptions

Defined in: [src/plugins/audio/runtime/localisation/lines.ts:46](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/localisation/lines.ts#L46)

Options for `Audio.line` (ADR 0354 §5): the play options, plus a node it plays from and follows.

## Extends

- [`EventOptions`](API-Interface-EventOptions)

## Extended by

- [`SayOptions`](API-Interface-SayOptions)

## Properties

### at?

```ts
at?: number;
```

Defined in: [src/plugins/audio/runtime/playlists/options.ts:22](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/playlists/options.ts#L22)

Start at this audio-clock time (seconds, `Audio.time`'s base).

#### Inherited from

[`EventOptions`](API-Interface-EventOptions).[`at`](API-Interface-EventOptions#at)

***

### bus?

```ts
bus?: string;
```

Defined in: [src/plugins/audio/runtime/playlists/options.ts:18](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/playlists/options.ts#L18)

Override the playlist's bus.

#### Inherited from

[`EventOptions`](API-Interface-EventOptions).[`bus`](API-Interface-EventOptions#bus)

***

### dopplerLevel?

```ts
dopplerLevel?: number;
```

Defined in: [src/plugins/audio/runtime/playlists/options.ts:37](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/playlists/options.ts#L37)

#### Inherited from

[`EventOptions`](API-Interface-EventOptions).[`dopplerLevel`](API-Interface-EventOptions#dopplerlevel)

***

### line?

```ts
line?: string;
```

Defined in: [src/plugins/audio/runtime/playlists/options.ts:51](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/playlists/options.ts#L51)

ADR 0354 §5: the line key a programmer line entry (`{ "line": null }`) plays (FMOD's programmer instrument); a
playlist without one ignores it. A line table's template playlist gets each line's key this way.

#### Inherited from

[`EventOptions`](API-Interface-EventOptions).[`line`](API-Interface-EventOptions#line)

***

### maxDistance?

```ts
maxDistance?: number;
```

Defined in: [src/plugins/audio/runtime/playlists/options.ts:46](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/playlists/options.ts#L46)

#### Inherited from

[`EventOptions`](API-Interface-EventOptions).[`maxDistance`](API-Interface-EventOptions#maxdistance)

***

### minDistance?

```ts
minDistance?: number;
```

Defined in: [src/plugins/audio/runtime/playlists/options.ts:45](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/playlists/options.ts#L45)

ADR 0347: distance overrides for a spatial playlist, metres. Its attenuation curves stretch from their own distances
to these (`stretchAttenuation`); either omitted keeps the attenuation's own. `AudioSource.minDistance`/`maxDistance`
reach the playlist this way. Flat playlists ignore them.

#### Inherited from

[`EventOptions`](API-Interface-EventOptions).[`minDistance`](API-Interface-EventOptions#mindistance)

***

### node?

```ts
node?: GameObject;
```

Defined in: [src/plugins/audio/runtime/localisation/lines.ts:48](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/localisation/lines.ts#L48)

Plays from and follows this node's world position (a flat template ignores it).

***

### occlusion?

```ts
occlusion?: boolean;
```

Defined in: [src/plugins/audio/runtime/playlists/options.ts:36](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/playlists/options.ts#L36)

ADR 0162 §1.2 (D4): the playing `AudioSource`'s options, for a spatial playlist. The playlist's own `spatial` keys
win; these apply where it sets none. A flat playlist ignores them. Callers clamp.

#### Inherited from

[`EventOptions`](API-Interface-EventOptions).[`occlusion`](API-Interface-EventOptions#occlusion)

***

### offset?

```ts
offset?: number;
```

Defined in: [src/plugins/audio/runtime/playlists/options.ts:29](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/playlists/options.ts#L29)

Start as if this many seconds had already played (ADR 0343, 0348: audition from a point, seek): a sequence starts
its playhead there; the samples a playlist starts with begin that far into their sound (a looping one wraps). Later
starts (a queue's next entry, a stinger) are unaffected. 0 or omitted: from the start; negative or non-finite:
ignored with one warning.

#### Inherited from

[`EventOptions`](API-Interface-EventOptions).[`offset`](API-Interface-EventOptions#offset)

***

### parameters?

```ts
parameters?: Record<string, string | number>;
```

Defined in: [src/plugins/audio/runtime/playlists/options.ts:31](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/playlists/options.ts#L31)

Initial values of the playlist's local parameters (labelled ones by label).

#### Inherited from

[`EventOptions`](API-Interface-EventOptions).[`parameters`](API-Interface-EventOptions#parameters)

***

### pitch?

```ts
pitch?: number;
```

Defined in: [src/plugins/audio/runtime/playlists/options.ts:14](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/playlists/options.ts#L14)

Pitch ratio multiplier, default 1.

#### Inherited from

[`EventOptions`](API-Interface-EventOptions).[`pitch`](API-Interface-EventOptions#pitch)

***

### position?

```ts
position?: Vec3Like;
```

Defined in: [src/plugins/audio/runtime/playlists/options.ts:16](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/playlists/options.ts#L16)

Play at this world point (a spatial playlist; flat ones ignore it).

#### Inherited from

[`EventOptions`](API-Interface-EventOptions).[`position`](API-Interface-EventOptions#position)

***

### priority?

```ts
priority?: number;
```

Defined in: [src/plugins/audio/runtime/playlists/options.ts:20](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/playlists/options.ts#L20)

Override the playlist's priority, 0..255.

#### Inherited from

[`EventOptions`](API-Interface-EventOptions).[`priority`](API-Interface-EventOptions#priority)

***

### reverbSend?

```ts
reverbSend?: number;
```

Defined in: [src/plugins/audio/runtime/playlists/options.ts:38](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/playlists/options.ts#L38)

#### Inherited from

[`EventOptions`](API-Interface-EventOptions).[`reverbSend`](API-Interface-EventOptions#reverbsend)

***

### reverbSendCurve?

```ts
reverbSendCurve?: Curve;
```

Defined in: [src/plugins/audio/runtime/playlists/options.ts:39](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/playlists/options.ts#L39)

#### Inherited from

[`EventOptions`](API-Interface-EventOptions).[`reverbSendCurve`](API-Interface-EventOptions#reverbsendcurve)

***

### volume?

```ts
volume?: number;
```

Defined in: [src/plugins/audio/runtime/playlists/options.ts:12](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/playlists/options.ts#L12)

Linear gain multiplier, default 1.

#### Inherited from

[`EventOptions`](API-Interface-EventOptions).[`volume`](API-Interface-EventOptions#volume)
