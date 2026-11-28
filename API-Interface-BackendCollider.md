# Interface: BackendCollider\<D\>

Defined in: [src/plugins/physics/runtime/backend.ts:193](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L193)

## Type Parameters

### D

`D` *extends* [`DimensionTypes`](API-Interface-DimensionTypes)

## Properties

### id

```ts
readonly id: number;
```

Defined in: [src/plugins/physics/runtime/backend.ts:195](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L195)

Unique in its backend world: events and queries name colliders by it.

## Methods

### setEnabled()

```ts
setEnabled(on): void;
```

Defined in: [src/plugins/physics/runtime/backend.ts:196](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L196)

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

Defined in: [src/plugins/physics/runtime/backend.ts:198](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L198)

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

Defined in: [src/plugins/physics/runtime/backend.ts:200](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L200)

In world space (a collider without a body).

#### Parameters

##### pose

[`Pose`](API-Interface-Pose)\<`D`\>

#### Returns

`void`
