# Interface: PhysicsCapabilities

Defined in: [src/plugins/physics/runtime/backend.ts:271](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L271)

What a backend world can do beyond the basics. The core warns once and does without where one is missing.

## Properties

### characterController

```ts
readonly characterController: boolean;
```

Defined in: [src/plugins/physics/runtime/backend.ts:272](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L272)

***

### continuousCollision

```ts
readonly continuousCollision: boolean;
```

Defined in: [src/plugins/physics/runtime/backend.ts:274](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L274)

***

### jointMotors

```ts
readonly jointMotors: boolean;
```

Defined in: [src/plugins/physics/runtime/backend.ts:273](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L273)

***

### meshColliders

```ts
readonly meshColliders: boolean;
```

Defined in: [src/plugins/physics/runtime/backend.ts:278](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L278)

3D triangle-mesh colliders.

***

### oneWayPlatforms

```ts
readonly oneWayPlatforms: boolean;
```

Defined in: [src/plugins/physics/runtime/backend.ts:276](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L276)

2D one-way colliders (one-way tiles, any 2D collider's `oneWay`) and `dropThrough` (ADR 0105, 0439).

***

### voxelColliders?

```ts
readonly voxelColliders?: boolean;
```

Defined in: [src/plugins/physics/runtime/backend.ts:283](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L283)

2D voxel colliders (ADR 0444): the `voxels` shape, `setVoxels` and `linkVoxels`, so square tile maps are edited
cell by cell instead of rebuilt. Absent is false.
