# Interface: InputAccessibility

Defined in: [src/engine/input/profiles.ts:16](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/profiles.ts#L16)

Accessibility settings, per player (Rewired's input behaviours). Action names may be `"set.Id:action"` or bare.

## Properties

### deadzone?

```ts
deadzone?: number;
```

Defined in: [src/engine/input/profiles.ts:24](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/profiles.ts#L24)

Replaces the stick dead zone (default 0.15) on every mapping that reads a stick or stick axis.

***

### holdToToggle?

```ts
holdToToggle?: string[];
```

Defined in: [src/engine/input/profiles.ts:18](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/profiles.ts#L18)

Button actions that toggle on each press instead of being held.

***

### invertY?

```ts
invertY?: string[];
```

Defined in: [src/engine/input/profiles.ts:20](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/profiles.ts#L20)

Vector or axis actions whose Y (or value) is flipped: look inversion.

***

### repeat?

```ts
repeat?: object;
```

Defined in: [src/engine/input/profiles.ts:34](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/profiles.ts#L34)

Repeat rate: a button action kept triggered (held, past any hold trigger) performs again
`delay` seconds after it first performed, then every `interval` seconds while it stays
triggered: each repeat sets `performed` for that frame (and tick) and appends a `performed`
`ActionEvent`, as a key repeat does, so menus step through items while a direction is held.
`actions` limits it to those button actions (bare or `"set.Id:action"` names); without it,
every button action repeats. `delay` must be at least 0 and `interval` above 0. At most one
repeat per frame.

#### actions?

```ts
actions?: string[];
```

#### delay

```ts
delay: number;
```

#### interval

```ts
interval: number;
```

***

### sensitivity?

```ts
sensitivity?: Record<string, number>;
```

Defined in: [src/engine/input/profiles.ts:22](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/profiles.ts#L22)

Multipliers by action (look sensitivity).
