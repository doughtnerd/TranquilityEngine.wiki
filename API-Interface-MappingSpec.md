# Interface: MappingSpec

Defined in: [src/engine/input/contextTypes.ts:54](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/contextTypes.ts#L54)

One mapping: controls to an action.

## Properties

### action

```ts
readonly action: string;
```

Defined in: [src/engine/input/contextTypes.ts:56](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/contextTypes.ts#L56)

The action's name; `"set.Id:action"` when two sets have an action of that name.

***

### composite?

```ts
readonly composite?: "axis" | "modifier" | "dpad";
```

Defined in: [src/engine/input/contextTypes.ts:59](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/contextTypes.ts#L59)

***

### consume?

```ts
readonly consume?: boolean;
```

Defined in: [src/engine/input/contextTypes.ts:73](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/contextTypes.ts#L73)

Override the action's consume setting for this mapping.

***

### control?

```ts
readonly control?: string;
```

Defined in: [src/engine/input/contextTypes.ts:58](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/contextTypes.ts#L58)

A control path (`<Gamepad>/leftStick`). For `composite: "modifier"`, the main control.

***

### down?

```ts
readonly down?: string;
```

Defined in: [src/engine/input/contextTypes.ts:62](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/contextTypes.ts#L62)

***

### left?

```ts
readonly left?: string;
```

Defined in: [src/engine/input/contextTypes.ts:63](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/contextTypes.ts#L63)

***

### modifier?

```ts
readonly modifier?: string | readonly string[];
```

Defined in: [src/engine/input/contextTypes.ts:69](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/contextTypes.ts#L69)

`modifier`: the control(s) that must be held, as Shift in Shift+B.

***

### modifiers?

```ts
readonly modifiers?: readonly ModifierSpec[];
```

Defined in: [src/engine/input/contextTypes.ts:70](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/contextTypes.ts#L70)

***

### negative?

```ts
readonly negative?: string;
```

Defined in: [src/engine/input/contextTypes.ts:66](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/contextTypes.ts#L66)

`axis` parts.

***

### positive?

```ts
readonly positive?: string;
```

Defined in: [src/engine/input/contextTypes.ts:67](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/contextTypes.ts#L67)

***

### right?

```ts
readonly right?: string;
```

Defined in: [src/engine/input/contextTypes.ts:64](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/contextTypes.ts#L64)

***

### triggers?

```ts
readonly triggers?: readonly TriggerSpec[];
```

Defined in: [src/engine/input/contextTypes.ts:71](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/contextTypes.ts#L71)

***

### up?

```ts
readonly up?: string;
```

Defined in: [src/engine/input/contextTypes.ts:61](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/contextTypes.ts#L61)

`dpad` parts.
