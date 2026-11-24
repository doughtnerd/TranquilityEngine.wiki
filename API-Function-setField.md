# Function: setField()

```ts
function setField(
   component, 
   field, 
   value, 
   target?, 
   index?
): OverrideEntry;
```

Defined in: [src/engine/scene/sceneBuilder.ts:37](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/sceneBuilder.ts#L37)

A field override for a prefab instance; `target` is the node-id path inside the instance.

## Parameters

### component

`string`

### field

`string`

### value

`unknown`

### target?

`string`[]

### index?

`number`

## Returns

[`OverrideEntry`](API-Interface-OverrideEntry)
