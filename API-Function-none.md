# Function: none()

```ts
function none<D>(...defs): NoneTerm<D>;
```

Defined in: [src/engine/core/queryTerms.ts:29](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/queryTerms.ts#L29)

A query term matching nodes with none of `defs`. Their views aren't in the row.

## Type Parameters

### D

`D` *extends* readonly [`DataComponentDef`](API-Interface-DataComponentDef)\<[`Schema`](API-Type-Schema), `string`\>[]

## Parameters

### defs

...`D`

## Returns

[`NoneTerm`](API-Interface-NoneTerm)\<`D`\>
