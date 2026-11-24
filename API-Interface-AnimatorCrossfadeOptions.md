# Interface: AnimatorCrossfadeOptions

Defined in: [src/plugins/animation/runtime/types.ts:104](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/types.ts#L104)

Options of `Animator.crossfade` (ADR 0372; musical timing as `play`'s, T72).

## Extends

- [`AnimatorMusicTiming`](API-Interface-AnimatorMusicTiming)

## Properties

### align?

```ts
readonly align?: "start" | "hit";
```

Defined in: [src/plugins/animation/runtime/types.ts:75](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/types.ts#L75)

What lands on the boundary: the clip's start (default) or its `hit` marker, as audio stingers do.

#### Inherited from

[`AnimatorMusicTiming`](API-Interface-AnimatorMusicTiming).[`align`](API-Interface-AnimatorMusicTiming#align)

***

### at?

```ts
readonly at?: "exit" | "beat" | "bar";
```

Defined in: [src/plugins/animation/runtime/types.ts:71](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/types.ts#L71)

The music boundary to wait for.

#### Inherited from

[`AnimatorMusicTiming`](API-Interface-AnimatorMusicTiming).[`at`](API-Interface-AnimatorMusicTiming#at)

***

### layer?

```ts
readonly layer?: AnimatorLayer;
```

Defined in: [src/plugins/animation/runtime/types.ts:106](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/types.ts#L106)

The layer of the implicit graph (default 0).

***

### loop?

```ts
readonly loop?: boolean;
```

Defined in: [src/plugins/animation/runtime/types.ts:112](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/types.ts#L112)

Loop the clip (default: the clip's own setting).

***

### mask?

```ts
readonly mask?: string;
```

Defined in: [src/plugins/animation/runtime/types.ts:108](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/types.ts#L108)

An avatar mask asset (`*.mask.json`) restricting the clip to some bones.

***

### music?

```ts
readonly music?: AudioPlaylistHandle;
```

Defined in: [src/plugins/animation/runtime/types.ts:73](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/types.ts#L73)

The music the boundary belongs to (required with `at`).

#### Inherited from

[`AnimatorMusicTiming`](API-Interface-AnimatorMusicTiming).[`music`](API-Interface-AnimatorMusicTiming#music)

***

### speed?

```ts
readonly speed?: number;
```

Defined in: [src/plugins/animation/runtime/types.ts:110](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/types.ts#L110)

Playback speed (default 1).
