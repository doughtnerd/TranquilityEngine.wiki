# Interface: ControllerColliderHit

Defined in: [src/plugins/physics/runtime/CharacterController.ts:13](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/CharacterController.ts#L13)

Passed to `onControllerColliderHit` for each collider a CharacterController's `move` ran into.

## Properties

### collider

```ts
readonly collider: Collider;
```

Defined in: [src/plugins/physics/runtime/CharacterController.ts:15](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/CharacterController.ts#L15)

***

### controller

```ts
readonly controller: CharacterController;
```

Defined in: [src/plugins/physics/runtime/CharacterController.ts:14](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/CharacterController.ts#L14)

***

### gameObject

```ts
readonly gameObject: GameObject;
```

Defined in: [src/plugins/physics/runtime/CharacterController.ts:16](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/CharacterController.ts#L16)

***

### moveDirection

```ts
readonly moveDirection: Vector3;
```

Defined in: [src/plugins/physics/runtime/CharacterController.ts:23](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/CharacterController.ts#L23)

The direction of the `move` that hit it (unit length).

***

### moveLength

```ts
readonly moveLength: number;
```

Defined in: [src/plugins/physics/runtime/CharacterController.ts:25](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/CharacterController.ts#L25)

How far the move went before the hit.

***

### normal

```ts
readonly normal: Vector3;
```

Defined in: [src/plugins/physics/runtime/CharacterController.ts:21](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/CharacterController.ts#L21)

Surface normal of the collider at the point, world space.

***

### point

```ts
readonly point: Vector3;
```

Defined in: [src/plugins/physics/runtime/CharacterController.ts:19](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/CharacterController.ts#L19)

Contact point on the collider, world space.

***

### rigidbody

```ts
readonly rigidbody: RigidBody | null;
```

Defined in: [src/plugins/physics/runtime/CharacterController.ts:17](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/CharacterController.ts#L17)
