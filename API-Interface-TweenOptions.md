# Interface: TweenOptions

Defined in: [src/plugins/animation/runtime/types.ts:254](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/types.ts#L254)

Options of `tween()` (ADR 0371).

## Properties

### delay?

```ts
readonly delay?: number;
```

Defined in: [src/plugins/animation/runtime/types.ts:264](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/types.ts#L264)

Seconds before the first cycle (default 0).

***

### duration

```ts
readonly duration: number;
```

Defined in: [src/plugins/animation/runtime/types.ts:256](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/types.ts#L256)

Seconds per cycle.

***

### ease?

```ts
readonly ease?: 
  | Curve
  | TweenEase;
```

Defined in: [src/plugins/animation/runtime/types.ts:262](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/types.ts#L262)

An easing by name, or any engine curve over 0–1 (default `"outQuad"`).

***

### from?

```ts
readonly from?: TweenValue;
```

Defined in: [src/plugins/animation/runtime/types.ts:258](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/types.ts#L258)

The start value (default: the field's value when the tween starts).

***

### loopMode?

```ts
readonly loopMode?: "restart" | "yoyo";
```

Defined in: [src/plugins/animation/runtime/types.ts:268](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/types.ts#L268)

How a loop restarts: from the start (default) or back and forth.

***

### loops?

```ts
readonly loops?: number;
```

Defined in: [src/plugins/animation/runtime/types.ts:266](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/types.ts#L266)

Cycles to play (default 1); -1 loops until stopped.

***

### relative?

```ts
readonly relative?: boolean;
```

Defined in: [src/plugins/animation/runtime/types.ts:260](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/types.ts#L260)

`to` is a change added to the start value (DOTween's `By`), not an end value. Default false.

***

### speed?

```ts
readonly speed?: number;
```

Defined in: [src/plugins/animation/runtime/types.ts:272](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/types.ts#L272)

Its own time scale (default 1).

***

### time?

```ts
readonly time?: "scaled" | "unscaled" | "fixed";
```

Defined in: [src/plugins/animation/runtime/types.ts:270](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/types.ts#L270)

The clock the tween follows (default `"scaled"`): the World's scaled time, unscaled time, or fixed steps.
