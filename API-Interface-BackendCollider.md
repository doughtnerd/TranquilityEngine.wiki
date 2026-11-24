# Interface: BackendCollider\<D\>

Defined in: [src/plugins/physics/runtime/backend.ts:183](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L183)

## Type Parameters

### D

`D` *extends* [`DimensionTypes`](API-Interface-DimensionTypes)

## Properties

### id

```ts
readonly id: number;
```

Defined in: [src/plugins/physics/runtime/backend.ts:185](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L185)

Unique in its backend world: events and queries name colliders by it.

## Methods

### setEnabled()

```ts
setEnabled(on): void;
```

Defined in: [src/plugins/physics/runtime/backend.ts:186](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L186)

#### Parameters

##### on

`boolean`

#### Returns

`void`

***

### setLocalPose()

```ts
setLocalPose(pose): void;
```

Defined in: [src/plugins/physics/runtime/backend.ts:188](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L188)

Relative to its parent body.

#### Parameters

##### pose

[`Pose`](API-Interface-Pose)\<`D`\>

#### Returns

`void`

***

### setPose()

```ts
setPose(pose): void;
```

Defined in: [src/plugins/physics/runtime/backend.ts:190](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L190)

In world space (a collider without a body).

#### Parameters

##### pose

[`Pose`](API-Interface-Pose)\<`D`\>

#### Returns

`void`
