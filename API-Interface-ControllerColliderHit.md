# Interface: ControllerColliderHit

Defined in: [src/plugins/physics/runtime/CharacterController.ts:14](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/CharacterController.ts#L14)

Passed to `onControllerColliderHit` for each collider a CharacterController's `move` ran into.

## Properties

### collider

```ts
readonly collider: Collider;
```

Defined in: [src/plugins/physics/runtime/CharacterController.ts:16](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/CharacterController.ts#L16)

***

### controller

```ts
readonly controller: CharacterController;
```

Defined in: [src/plugins/physics/runtime/CharacterController.ts:15](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/CharacterController.ts#L15)

***

### gameObject

```ts
readonly gameObject: GameObject;
```

Defined in: [src/plugins/physics/runtime/CharacterController.ts:17](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/CharacterController.ts#L17)

***

### moveDirection

```ts
readonly moveDirection: Vector3;
```

Defined in: [src/plugins/physics/runtime/CharacterController.ts:24](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/CharacterController.ts#L24)

The direction of the `move` that hit it (unit length).

***

### moveLength

```ts
readonly moveLength: number;
```

Defined in: [src/plugins/physics/runtime/CharacterController.ts:26](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/CharacterController.ts#L26)

How far the move went before the hit.

***

### normal

```ts
readonly normal: Vector3;
```

Defined in: [src/plugins/physics/runtime/CharacterController.ts:22](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/CharacterController.ts#L22)

Surface normal of the collider at the point, world space.

***

### point

```ts
readonly point: Vector3;
```

Defined in: [src/plugins/physics/runtime/CharacterController.ts:20](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/CharacterController.ts#L20)

Contact point on the collider, world space.

***

### rigidbody

```ts
readonly rigidbody: RigidBody | null;
```

Defined in: [src/plugins/physics/runtime/CharacterController.ts:18](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/CharacterController.ts#L18)
