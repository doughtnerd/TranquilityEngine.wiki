# Interface: PhysicsWorldOptions\<D\>

Defined in: [src/plugins/physics/runtime/backend.ts:315](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L315)

## Type Parameters

### D

`D` *extends* [`DimensionTypes`](API-Interface-DimensionTypes)

## Properties

### gravity

```ts
readonly gravity: D["vec"];
```

Defined in: [src/plugins/physics/runtime/backend.ts:316](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L316)

## Methods

### warn()

```ts
warn(key, message): void;
```

Defined in: [src/plugins/physics/runtime/backend.ts:318](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L318)

Report a problem once per key (`[myco] …`).

#### Parameters

##### key

`string`

##### message

`string`

#### Returns

`void`
