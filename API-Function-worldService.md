# Function: worldService()

## Call Signature

```ts
function worldService<T>(key): T | null;
```

Defined in: [src/engine/core/worldServices.ts:380](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/worldServices.ts#L380)

The service `key` names in a World, or null while that World isn't running it. Without a World,
the current one (the World whose frame is running, else the Engine's default World).

### Type Parameters

#### T

`T`

### Parameters

#### key

[`WorldServiceKey`](API-Interface-WorldServiceKey)\<`T`\>

### Returns

`T` \| `null`

## Call Signature

```ts
function worldService<T>(world, key): T | null;
```

Defined in: [src/engine/core/worldServices.ts:381](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/worldServices.ts#L381)

The service `key` names in a World, or null while that World isn't running it. Without a World,
the current one (the World whose frame is running, else the Engine's default World).

### Type Parameters

#### T

`T`

### Parameters

#### world

[`WorldHandle`](API-Interface-WorldHandle) \| `null` \| `undefined`

#### key

[`WorldServiceKey`](API-Interface-WorldServiceKey)\<`T`\>

### Returns

`T` \| `null`
