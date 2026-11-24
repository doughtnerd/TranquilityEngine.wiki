# Interface: PhysicsCapabilities

Defined in: [src/plugins/physics/runtime/backend.ts:261](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L261)

What a backend world can do beyond the basics. The core warns once and does without where one is missing.

## Properties

### characterController

```ts
readonly characterController: boolean;
```

Defined in: [src/plugins/physics/runtime/backend.ts:262](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L262)

***

### continuousCollision

```ts
readonly continuousCollision: boolean;
```

Defined in: [src/plugins/physics/runtime/backend.ts:264](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L264)

***

### jointMotors

```ts
readonly jointMotors: boolean;
```

Defined in: [src/plugins/physics/runtime/backend.ts:263](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L263)

***

### meshColliders

```ts
readonly meshColliders: boolean;
```

Defined in: [src/plugins/physics/runtime/backend.ts:268](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L268)

3D triangle-mesh colliders.

***

### oneWayPlatforms

```ts
readonly oneWayPlatforms: boolean;
```

Defined in: [src/plugins/physics/runtime/backend.ts:266](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/backend.ts#L266)

2D one-way platforms (tilemap one-way tiles).
