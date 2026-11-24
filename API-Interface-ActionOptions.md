# Interface: ActionOptions

Defined in: [src/engine/input/actions.ts:59](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/actions.ts#L59)

Action-level options: modifiers and triggers applied after every mapping's, and consumption.

## Properties

### consume?

```ts
readonly consume?: boolean;
```

Defined in: [src/engine/input/actions.ts:63](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/actions.ts#L63)

A performing mapping hides its controls from lower-priority contexts (default true).

***

### modifiers?

```ts
readonly modifiers?: readonly ModifierSpec[];
```

Defined in: [src/engine/input/actions.ts:60](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/actions.ts#L60)

***

### triggers?

```ts
readonly triggers?: readonly TriggerSpec[];
```

Defined in: [src/engine/input/actions.ts:61](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/actions.ts#L61)
