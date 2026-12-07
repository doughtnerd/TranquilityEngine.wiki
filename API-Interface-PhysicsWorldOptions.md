# Interface: PhysicsWorldOptions\<D\>

Defined in: [src/plugins/physics/runtime/backend.ts:321](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L321)

## Type Parameters

### D

`D` *extends* [`DimensionTypes`](API-Interface-DimensionTypes)

## Properties

### gravity

```ts
readonly gravity: D["vec"];
```

Defined in: [src/plugins/physics/runtime/backend.ts:322](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L322)

## Methods

### warn()

```ts
warn(key, message): void;
```

Defined in: [src/plugins/physics/runtime/backend.ts:324](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L324)

Report a problem once per key (`[myco] …`).

#### Parameters

##### key

`string`

##### message

`string`

#### Returns

`void`
