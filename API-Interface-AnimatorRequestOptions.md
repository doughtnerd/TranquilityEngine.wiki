# Interface: AnimatorRequestOptions

Defined in: [src/plugins/animation/runtime/types.ts:126](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/types.ts#L126)

Options of `Animator.request` (ADR 0372).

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

### music?

```ts
readonly music?: AudioPlaylistHandle;
```

Defined in: [src/plugins/animation/runtime/types.ts:73](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/types.ts#L73)

The music the boundary belongs to (required with `at`).

#### Inherited from

[`AnimatorMusicTiming`](API-Interface-AnimatorMusicTiming).[`music`](API-Interface-AnimatorMusicTiming#music)

***

### within?

```ts
readonly within?: number;
```

Defined in: [src/plugins/animation/runtime/types.ts:128](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/types.ts#L128)

Seconds the request stays open for a transition to consume it (default 0.25). Never stale: it expires.
