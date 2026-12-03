# Function: updateBefore()

```ts
function updateBefore(...refs): (value, _context) => void;
```

Defined in: [src/engine/core/systemDecorators.ts:84](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/systemDecorators.ts#L84)

Class decorator: run before these siblings (systems or groups in the same group; others are ignored with a warning).

## Parameters

### refs

...[`SystemRef`](API-Type-SystemRef)[]

## Returns

(`value`, `_context`) => `void`
