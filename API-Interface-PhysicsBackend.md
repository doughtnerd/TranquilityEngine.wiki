# Interface: PhysicsBackend\<D, W\>

Defined in: [src/plugins/physics/runtime/backend.ts:328](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L328)

A loaded backend for one dimension.

## Type Parameters

### D

`D` *extends* [`DimensionTypes`](API-Interface-DimensionTypes)

### W

`W` *extends* [`PhysicsWorldBackend`](API-Interface-PhysicsWorldBackend)\<`D`\> = [`PhysicsWorldBackend`](API-Interface-PhysicsWorldBackend)\<`D`\>

## Properties

### capabilities

```ts
readonly capabilities: PhysicsCapabilities;
```

Defined in: [src/plugins/physics/runtime/backend.ts:329](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L329)

## Methods

### createWorld()

```ts
createWorld(options): W;
```

Defined in: [src/plugins/physics/runtime/backend.ts:330](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L330)

#### Parameters

##### options

[`PhysicsWorldOptions`](API-Interface-PhysicsWorldOptions)\<`D`\>

#### Returns

`W`
