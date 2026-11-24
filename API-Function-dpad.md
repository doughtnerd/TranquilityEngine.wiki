# Function: dpad()

```ts
function dpad(
   up, 
   down, 
   left, 
   right, 
   rest?
): Omit<MappingSpec, "action">;
```

Defined in: [src/engine/input/actions.ts:98](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/actions.ts#L98)

Composite: four buttons to a `vec2` (+Y up).

## Parameters

### up

`string`

### down

`string`

### left

`string`

### right

`string`

### rest?

`Omit`\<[`MappingSpec`](API-Interface-MappingSpec), `"action"` \| `"composite"`\> = `{}`

## Returns

`Omit`\<[`MappingSpec`](API-Interface-MappingSpec), `"action"`\>
