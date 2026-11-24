# Interface: Collision

Defined in: [src/plugins/physics/runtime/Collider.ts:98](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Collider.ts#L98)

Passed to onCollisionEnter/Exit in a 3D physics World.

## Properties

### collider

```ts
readonly collider: Collider;
```

Defined in: [src/plugins/physics/runtime/Collider.ts:100](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Collider.ts#L100)

The other collider.

***

### gameObject

```ts
readonly gameObject: GameObject;
```

Defined in: [src/plugins/physics/runtime/Collider.ts:104](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Collider.ts#L104)

The other collider's owner node.

***

### otherCollider

```ts
readonly otherCollider: Collider;
```

Defined in: [src/plugins/physics/runtime/Collider.ts:102](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Collider.ts#L102)

This side's collider.

***

### rigidbody

```ts
readonly rigidbody: RigidBody | null;
```

Defined in: [src/plugins/physics/runtime/Collider.ts:105](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Collider.ts#L105)
