# Interface: RebindOptions

Defined in: [src/engine/input/rebind.ts:62](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/rebind.ts#L62)

## Properties

### add?

```ts
readonly add?: boolean;
```

Defined in: [src/engine/input/rebind.ts:79](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/rebind.ts#L79)

Add a mapping instead of replacing one: the next press becomes a new single-control mapping of
the action for the `device` group (with `chord`, the controls pressed together become a chord).

***

### cancel?

```ts
readonly cancel?: string;
```

Defined in: [src/engine/input/rebind.ts:64](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/rebind.ts#L64)

A control that cancels instead of binding (default `<Keyboard>/escape`).

***

### chord?

```ts
readonly chord?: boolean;
```

Defined in: [src/engine/input/rebind.ts:89](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/rebind.ts#L89)

Bind the controls pressed together: the main control and every control held with it become the
mapping's `control` and `modifier0`…. Default: true for a modifier composite's main control
(`part` unset or `control`), else false. Only for a single control or a modifier composite's
`control` part. A chord of a different size from the mapping's replaces the mapping (a lone key
for Shift+B, or Ctrl+Shift+B).

***

### context?

```ts
readonly context?: string;
```

Defined in: [src/engine/input/rebind.ts:74](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/rebind.ts#L74)

Only this context's mapping (default: the first, by priority, that has the action for those
devices). With `add`, the context the new mapping goes into (default: the first, by priority,
that has a mapping of the action, else the default context).

***

### device?

```ts
readonly device?: DeviceGroup;
```

Defined in: [src/engine/input/rebind.ts:66](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/rebind.ts#L66)

Which devices' mapping to rebind: `keyboard` (with the pointer), `gamepad`, `touch` or `pen`. Default: the group of the family the player last used.

***

### part?

```ts
readonly part?: string;
```

Defined in: [src/engine/input/rebind.ts:68](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/rebind.ts#L68)

For a composite: the part to rebind (`up`, `down`, `left`, `right`, `negative`, `positive`, `control`, `modifier0`…).

***

### timeout?

```ts
readonly timeout?: number;
```

Defined in: [src/engine/input/rebind.ts:81](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/rebind.ts#L81)

Give up after this many seconds (reported as canceled). Default: wait.
