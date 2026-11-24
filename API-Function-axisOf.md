# Function: axisOf()

```ts
function axisOf(
   negative, 
   positive, 
   rest?
): Omit<MappingSpec, "action">;
```

Defined in: [src/engine/input/actions.ts:103](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/actions.ts#L103)

Composite: two buttons to an `axis` (negative, positive).

## Parameters

### negative

`string`

### positive

`string`

### rest?

`Omit`\<[`MappingSpec`](API-Interface-MappingSpec), `"action"` \| `"composite"`\> = `{}`

## Returns

`Omit`\<[`MappingSpec`](API-Interface-MappingSpec), `"action"`\>
