# Interface: Collision

Defined in: [src/plugins/physics/runtime/Collider.ts:115](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Collider.ts#L115)

Passed to onCollisionEnter/Exit in a 3D physics World.

## Properties

### collider

```ts
readonly collider: Collider;
```

Defined in: [src/plugins/physics/runtime/Collider.ts:117](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Collider.ts#L117)

The other collider.

***

### gameObject

```ts
readonly gameObject: GameObject;
```

Defined in: [src/plugins/physics/runtime/Collider.ts:121](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Collider.ts#L121)

The other collider's owner node.

***

### otherCollider

```ts
readonly otherCollider: Collider;
```

Defined in: [src/plugins/physics/runtime/Collider.ts:119](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Collider.ts#L119)

This side's collider.

***

### rigidbody

```ts
readonly rigidbody: RigidBody | null;
```

Defined in: [src/plugins/physics/runtime/Collider.ts:122](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Collider.ts#L122)
