# Function: worldService()

## Call Signature

```ts
function worldService<T>(key): T | null;
```

Defined in: [src/engine/core/worldServices.ts:399](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/worldServices.ts#L399)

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

Defined in: [src/engine/core/worldServices.ts:400](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/worldServices.ts#L400)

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
