# Interface: PhysicsWorldOptions\<D\>

Defined in: [src/plugins/physics/runtime/backend.ts:300](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L300)

## Type Parameters

### D

`D` *extends* [`DimensionTypes`](API-Interface-DimensionTypes)

## Properties

### gravity

```ts
readonly gravity: D["vec"];
```

Defined in: [src/plugins/physics/runtime/backend.ts:301](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L301)

## Methods

### warn()

```ts
warn(key, message): void;
```

Defined in: [src/plugins/physics/runtime/backend.ts:303](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L303)

Report a problem once per key (`[myco] …`).

#### Parameters

##### key

`string`

##### message

`string`

#### Returns

`void`
