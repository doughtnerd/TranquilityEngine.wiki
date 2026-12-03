# Function: updateAfter()

```ts
function updateAfter(...refs): (value, _context) => void;
```

Defined in: [src/engine/core/systemDecorators.ts:91](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/systemDecorators.ts#L91)

Class decorator: run after these siblings (systems or groups in the same group; others are ignored with a warning).

## Parameters

### refs

...[`SystemRef`](API-Type-SystemRef)[]

## Returns

(`value`, `_context`) => `void`
