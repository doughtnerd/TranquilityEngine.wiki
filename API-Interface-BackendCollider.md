# Interface: BackendCollider\<D\>

Defined in: [src/plugins/physics/runtime/backend.ts:194](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L194)

## Type Parameters

### D

`D` *extends* [`DimensionTypes`](API-Interface-DimensionTypes)

## Properties

### id

```ts
readonly id: number;
```

Defined in: [src/plugins/physics/runtime/backend.ts:196](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L196)

Unique in its backend world: events and queries name colliders by it.

## Methods

### setEnabled()

```ts
setEnabled(on): void;
```

Defined in: [src/plugins/physics/runtime/backend.ts:197](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L197)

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

Defined in: [src/plugins/physics/runtime/backend.ts:199](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L199)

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

Defined in: [src/plugins/physics/runtime/backend.ts:201](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L201)

In world space (a collider without a body).

#### Parameters

##### pose

[`Pose`](API-Interface-Pose)\<`D`\>

#### Returns

`void`
