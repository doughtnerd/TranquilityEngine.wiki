# Interface: SayOptions

Defined in: [src/plugins/audio/runtime/dialogue/dialogueSystem.ts:40](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/dialogue/dialogueSystem.ts#L40)

Options for `Audio.say` (ADR 0355 §5).

## Extends

- [`LineOptions`](API-Interface-LineOptions)

## Properties

### args?

```ts
args?: Record<string, string>;
```

Defined in: [src/plugins/audio/runtime/dialogue/dialogueSystem.ts:42](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/dialogue/dialogueSystem.ts#L42)

A value per argument name (labels); arguments not given read their global parameter, else their default.

***

### at?

```ts
at?: number;
```

Defined in: [src/plugins/audio/runtime/playlists/options.ts:22](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/playlists/options.ts#L22)

Start at this audio-clock time (seconds, `Audio.time`'s base).

#### Inherited from

[`LineOptions`](API-Interface-LineOptions).[`at`](API-Interface-LineOptions#at)

***

### bus?

```ts
bus?: string;
```

Defined in: [src/plugins/audio/runtime/playlists/options.ts:18](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/playlists/options.ts#L18)

Override the playlist's bus.

#### Inherited from

[`LineOptions`](API-Interface-LineOptions).[`bus`](API-Interface-LineOptions#bus)

***

### channel?

```ts
channel?: string;
```

Defined in: [src/plugins/audio/runtime/dialogue/dialogueSystem.ts:44](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/dialogue/dialogueSystem.ts#L44)

The speaker channel; default the picked line's speaker, else the event name.

***

### dopplerLevel?

```ts
dopplerLevel?: number;
```

Defined in: [src/plugins/audio/runtime/playlists/options.ts:37](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/playlists/options.ts#L37)

#### Inherited from

[`LineOptions`](API-Interface-LineOptions).[`dopplerLevel`](API-Interface-LineOptions#dopplerlevel)

***

### line?

```ts
line?: string;
```

Defined in: [src/plugins/audio/runtime/playlists/options.ts:51](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/playlists/options.ts#L51)

ADR 0354 §5: the line key a programmer line entry (`{ "line": null }`) plays (FMOD's programmer instrument); a
playlist without one ignores it. A line table's template playlist gets each line's key this way.

#### Inherited from

[`LineOptions`](API-Interface-LineOptions).[`line`](API-Interface-LineOptions#line)

***

### maxDistance?

```ts
maxDistance?: number;
```

Defined in: [src/plugins/audio/runtime/playlists/options.ts:46](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/playlists/options.ts#L46)

#### Inherited from

[`LineOptions`](API-Interface-LineOptions).[`maxDistance`](API-Interface-LineOptions#maxdistance)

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

[`LineOptions`](API-Interface-LineOptions).[`minDistance`](API-Interface-LineOptions#mindistance)

***

### node?

```ts
node?: GameObject;
```

Defined in: [src/plugins/audio/runtime/localisation/lines.ts:47](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/localisation/lines.ts#L47)

Plays from and follows this node's world position (a flat template ignores it).

#### Inherited from

[`LineOptions`](API-Interface-LineOptions).[`node`](API-Interface-LineOptions#node)

***

### occlusion?

```ts
occlusion?: boolean;
```

Defined in: [src/plugins/audio/runtime/playlists/options.ts:36](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/playlists/options.ts#L36)

ADR 0162 §1.2 (D4): the playing `AudioSource`'s options, for a spatial playlist. The playlist's own `spatial` keys
win; these apply where it sets none. A flat playlist ignores them. Callers clamp.

#### Inherited from

[`LineOptions`](API-Interface-LineOptions).[`occlusion`](API-Interface-LineOptions#occlusion)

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

[`LineOptions`](API-Interface-LineOptions).[`offset`](API-Interface-LineOptions#offset)

***

### parameters?

```ts
parameters?: Record<string, string | number>;
```

Defined in: [src/plugins/audio/runtime/playlists/options.ts:31](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/playlists/options.ts#L31)

Initial values of the playlist's local parameters (labelled ones by label).

#### Inherited from

[`LineOptions`](API-Interface-LineOptions).[`parameters`](API-Interface-LineOptions#parameters)

***

### pitch?

```ts
pitch?: number;
```

Defined in: [src/plugins/audio/runtime/playlists/options.ts:14](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/playlists/options.ts#L14)

Pitch ratio multiplier, default 1.

#### Inherited from

[`LineOptions`](API-Interface-LineOptions).[`pitch`](API-Interface-LineOptions#pitch)

***

### position?

```ts
position?: Vec3Like;
```

Defined in: [src/plugins/audio/runtime/playlists/options.ts:16](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/playlists/options.ts#L16)

Play at this world point (a spatial playlist; flat ones ignore it).

#### Inherited from

[`LineOptions`](API-Interface-LineOptions).[`position`](API-Interface-LineOptions#position)

***

### priority?

```ts
priority?: number;
```

Defined in: [src/plugins/audio/runtime/dialogue/dialogueSystem.ts:46](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/dialogue/dialogueSystem.ts#L46)

0..100; default the event's, else the line's table priority.

#### Overrides

[`LineOptions`](API-Interface-LineOptions).[`priority`](API-Interface-LineOptions#priority)

***

### reverbSend?

```ts
reverbSend?: number;
```

Defined in: [src/plugins/audio/runtime/playlists/options.ts:38](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/playlists/options.ts#L38)

#### Inherited from

[`LineOptions`](API-Interface-LineOptions).[`reverbSend`](API-Interface-LineOptions#reverbsend)

***

### reverbSendCurve?

```ts
reverbSendCurve?: Curve;
```

Defined in: [src/plugins/audio/runtime/playlists/options.ts:39](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/playlists/options.ts#L39)

#### Inherited from

[`LineOptions`](API-Interface-LineOptions).[`reverbSendCurve`](API-Interface-LineOptions#reverbsendcurve)

***

### volume?

```ts
volume?: number;
```

Defined in: [src/plugins/audio/runtime/playlists/options.ts:12](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/playlists/options.ts#L12)

Linear gain multiplier, default 1.

#### Inherited from

[`LineOptions`](API-Interface-LineOptions).[`volume`](API-Interface-LineOptions#volume)

***

### whenBusy?

```ts
whenBusy?: "queue" | "interrupt" | "drop";
```

Defined in: [src/plugins/audio/runtime/dialogue/dialogueSystem.ts:48](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/audio/runtime/dialogue/dialogueSystem.ts#L48)

Overrides the event's `whenBusy`.
