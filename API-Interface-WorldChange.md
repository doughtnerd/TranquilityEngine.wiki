# Interface: WorldChange

Defined in: [src/engine/core/worldLifecycle.ts:22](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/worldLifecycle.ts#L22)

One change of a World's state or loading flags (`WorldHandle.onChange`).

## Properties

### holdPending

```ts
readonly holdPending: boolean;
```

Defined in: [src/engine/core/worldLifecycle.ts:28](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/worldLifecycle.ts#L28)

***

### loading

```ts
readonly loading: boolean;
```

Defined in: [src/engine/core/worldLifecycle.ts:26](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/worldLifecycle.ts#L26)

***

### previous

```ts
readonly previous: "playing" | "held" | "activating" | "paused" | "unloading" | "destroyed";
```

Defined in: [src/engine/core/worldLifecycle.ts:25](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/worldLifecycle.ts#L25)

The state before; the same as `state` when only a flag changed.

***

### ready

```ts
readonly ready: boolean;
```

Defined in: [src/engine/core/worldLifecycle.ts:27](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/worldLifecycle.ts#L27)

***

### state

```ts
readonly state: "playing" | "held" | "activating" | "paused" | "unloading" | "destroyed";
```

Defined in: [src/engine/core/worldLifecycle.ts:23](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/worldLifecycle.ts#L23)
