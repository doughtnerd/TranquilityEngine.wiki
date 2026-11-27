# Type Alias: ModifierSpec

```ts
type ModifierSpec = ModifierKind & object;
```

Defined in: [src/engine/input/contextTypes.ts:11](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/contextTypes.ts#L11)

Modifiers change a value, in order. On a mapping, or on the action (after every mapping's). `off: true` keeps one
in the stack but skips it, as if it weren't there (ADR 0433: the Input dialog's Turn off).

## Type Declaration

### off?

```ts
readonly off?: boolean;
```
