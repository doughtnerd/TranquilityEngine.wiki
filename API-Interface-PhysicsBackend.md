# Interface: PhysicsBackend\<D, W\>

Defined in: [src/plugins/physics/runtime/backend.ts:322](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L322)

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

Defined in: [src/plugins/physics/runtime/backend.ts:323](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L323)

## Methods

### createWorld()

```ts
createWorld(options): W;
```

Defined in: [src/plugins/physics/runtime/backend.ts:324](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L324)

#### Parameters

##### options

[`PhysicsWorldOptions`](API-Interface-PhysicsWorldOptions)\<`D`\>

#### Returns

`W`
