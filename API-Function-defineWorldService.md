# Function: defineWorldService()

```ts
function defineWorldService<T>(id): WorldServiceKey<T>;
```

Defined in: [src/engine/core/worldServices.ts:412](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/worldServices.ts#L412)

A typed key for the World service `id`, for code that uses another plugin's service when it's there:

```ts
const Physics3D = defineWorldService<Physics3DService>("myco.physics3d");
const physics = worldService(Physics3D); // null when the current World isn't running it
```

## Type Parameters

### T

`T`

## Parameters

### id

`string`

## Returns

[`WorldServiceKey`](API-Interface-WorldServiceKey)\<`T`\>
