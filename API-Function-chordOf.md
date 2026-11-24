# Function: chordOf()

```ts
function chordOf(
   modifier, 
   control, 
   rest?
): Omit<MappingSpec, "action">;
```

Defined in: [src/engine/input/actions.ts:108](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/actions.ts#L108)

Composite: a control that counts only while `modifier` (or every one of several) is held: Shift+B.

## Parameters

### modifier

`string` \| readonly `string`[]

### control

`string`

### rest?

`Omit`\<[`MappingSpec`](API-Interface-MappingSpec), `"action"` \| `"composite"`\> = `{}`

## Returns

`Omit`\<[`MappingSpec`](API-Interface-MappingSpec), `"action"`\>
