# Interface: InputAccessibility

Defined in: [src/engine/input/profiles.ts:17](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/profiles.ts#L17)

Accessibility settings, per player (Rewired's input behaviours). Action names may be `"set.Id:action"` or bare.

## Properties

### deadzone?

```ts
deadzone?: number;
```

Defined in: [src/engine/input/profiles.ts:25](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/profiles.ts#L25)

Replaces the stick dead zone (default 0.15) on every mapping that reads a stick or stick axis.

***

### holdToToggle?

```ts
holdToToggle?: string[];
```

Defined in: [src/engine/input/profiles.ts:19](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/profiles.ts#L19)

Button actions that toggle on each press instead of being held.

***

### invertY?

```ts
invertY?: string[];
```

Defined in: [src/engine/input/profiles.ts:21](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/profiles.ts#L21)

Vector or axis actions whose Y (or value) is flipped: look inversion.

***

### repeat?

```ts
repeat?: object;
```

Defined in: [src/engine/input/profiles.ts:36](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/profiles.ts#L36)

Repeat rate: a button action kept triggered (held, past any hold trigger) performs again
`delay` seconds after it first performed, then every `interval` seconds while it stays
triggered: each repeat sets `performed` for that frame (and tick) and appends a `performed`
`ActionEvent`, as a key repeat does, so menus step through items while a direction is held.
`actions` limits it to those button actions (bare or `"set.Id:action"` names); without it,
every button action repeats. `delay` must be at least 0 and `interval` above 0. At most one
repeat per frame. `enabled: false` turns repeat off while keeping its timing and actions (a
settings screen's switch, saved with the profile, ADR 0656); absent or true, it's on.

#### actions?

```ts
actions?: string[];
```

#### delay

```ts
delay: number;
```

#### enabled?

```ts
enabled?: boolean;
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

Defined in: [src/engine/input/profiles.ts:23](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/profiles.ts#L23)

Multipliers by action (look sensitivity).
