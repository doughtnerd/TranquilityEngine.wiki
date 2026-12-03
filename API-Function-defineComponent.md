# Function: defineComponent()

```ts
function defineComponent<S>(
   id, 
   schema, 
   options?
): DataComponentDef<S>;
```

Defined in: [src/engine/core/data.ts:96](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/data.ts#L96)

Declare a data component.

```ts
export const Velocity = defineComponent("game.Velocity", { x: f32, y: f32, z: f32 });
```

## Type Parameters

### S

`S` *extends* [`Schema`](API-Type-Schema)

## Parameters

### id

`string`

### schema

`S`

### options?

#### key?

`string`

## Returns

[`DataComponentDef`](API-Interface-DataComponentDef)\<`S`\>
