# Function: any()

```ts
function any<D>(...defs): AnyTerm<D>;
```

Defined in: [src/engine/core/queryTerms.ts:24](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/queryTerms.ts#L24)

A query term matching nodes with at least one of `defs`. In a row each one's view is under its key, or null when the
node lacks it: `if (r.ship) …` narrows it. `query.column(Ship)` works for these too; `columns.has(i)` says whether
row `i` has it.

## Type Parameters

### D

`D` *extends* readonly [`DataComponentDef`](API-Interface-DataComponentDef)\<[`Schema`](API-Type-Schema), `string`\>[]

## Parameters

### defs

...`D`

## Returns

[`AnyTerm`](API-Interface-AnyTerm)\<`D`\>
