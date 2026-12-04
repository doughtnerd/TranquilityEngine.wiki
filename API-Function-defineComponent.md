# Function: defineComponent()

```ts
function defineComponent<Id, S, K>(
   id, 
   schema, 
   options?
): DataComponentDef<S, K>;
```

Defined in: [src/engine/core/data.ts:105](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/data.ts#L105)

Declare a data component.

```ts
export const Velocity = defineComponent("game.Velocity", { x: f32, y: f32, z: f32 });
```

## Type Parameters

### Id

`Id` *extends* `string`

### S

`S` *extends* [`Schema`](API-Type-Schema)

### K

`K` *extends* `string` = [`KeyOfId`](API-Type-KeyOfId)\<`Id`\>

## Parameters

### id

`Id`

### schema

`S`

### options?

#### key?

`K`

## Returns

[`DataComponentDef`](API-Interface-DataComponentDef)\<`S`, `K`\>
