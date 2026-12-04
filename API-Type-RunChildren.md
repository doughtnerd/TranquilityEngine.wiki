# Type Alias: RunChildren

```ts
type RunChildren = (filter?, dt?) => void;
```

Defined in: [src/engine/core/systemTypes.ts:132](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/systemTypes.ts#L132)

Runs a group's children once. `filter` (default: the enclosing run's) is the row filter their queries apply; `dt` (default: the group's) their step.

## Parameters

### filter?

[`RowFilter`](API-Type-RowFilter) \| `null`

### dt?

`number`

## Returns

`void`
