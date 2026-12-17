# Function: registerComponent()

```ts
function registerComponent(
   id, 
   type, 
   options?
): void;
```

Defined in: [src/engine/core/registry.ts:284](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/registry.ts#L284)

Register a component class under a stable id. Usually applied with `@behavior` / `@component`.

## Parameters

### id

`string`

### type

`ComponentClass`

### options?

[`ComponentOptions`](API-Interface-ComponentOptions)

## Returns

`void`
