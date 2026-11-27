# Interface: MappingSpec

Defined in: [src/engine/input/contextTypes.ts:60](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/contextTypes.ts#L60)

One mapping: controls to an action.

## Properties

### action

```ts
readonly action: string;
```

Defined in: [src/engine/input/contextTypes.ts:62](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/contextTypes.ts#L62)

The action's name; `"set.Id:action"` when two sets have an action of that name.

***

### composite?

```ts
readonly composite?: "axis" | "modifier" | "dpad";
```

Defined in: [src/engine/input/contextTypes.ts:65](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/contextTypes.ts#L65)

***

### consume?

```ts
readonly consume?: boolean;
```

Defined in: [src/engine/input/contextTypes.ts:79](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/contextTypes.ts#L79)

Override the action's consume setting for this mapping.

***

### control?

```ts
readonly control?: string;
```

Defined in: [src/engine/input/contextTypes.ts:64](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/contextTypes.ts#L64)

A control path (`<Gamepad>/leftStick`). For `composite: "modifier"`, the main control.

***

### down?

```ts
readonly down?: string;
```

Defined in: [src/engine/input/contextTypes.ts:68](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/contextTypes.ts#L68)

***

### left?

```ts
readonly left?: string;
```

Defined in: [src/engine/input/contextTypes.ts:69](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/contextTypes.ts#L69)

***

### modifier?

```ts
readonly modifier?: string | readonly string[];
```

Defined in: [src/engine/input/contextTypes.ts:75](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/contextTypes.ts#L75)

`modifier`: the control(s) that must be held, as Shift in Shift+B.

***

### modifiers?

```ts
readonly modifiers?: readonly ModifierSpec[];
```

Defined in: [src/engine/input/contextTypes.ts:76](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/contextTypes.ts#L76)

***

### negative?

```ts
readonly negative?: string;
```

Defined in: [src/engine/input/contextTypes.ts:72](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/contextTypes.ts#L72)

`axis` parts.

***

### note?

```ts
readonly note?: string;
```

Defined in: [src/engine/input/contextTypes.ts:84](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/contextTypes.ts#L84)

A note for whoever edits the context (ADR 0433): why the mapping is there. Editor-only: the Input dialog shows and
writes it, and the evaluator ignores it.

***

### positive?

```ts
readonly positive?: string;
```

Defined in: [src/engine/input/contextTypes.ts:73](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/contextTypes.ts#L73)

***

### right?

```ts
readonly right?: string;
```

Defined in: [src/engine/input/contextTypes.ts:70](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/contextTypes.ts#L70)

***

### triggers?

```ts
readonly triggers?: readonly TriggerSpec[];
```

Defined in: [src/engine/input/contextTypes.ts:77](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/contextTypes.ts#L77)

***

### up?

```ts
readonly up?: string;
```

Defined in: [src/engine/input/contextTypes.ts:67](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/contextTypes.ts#L67)

`dpad` parts.
