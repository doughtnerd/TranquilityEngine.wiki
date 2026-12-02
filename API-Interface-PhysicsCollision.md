# Interface: PhysicsCollision

Defined in: [src/engine/core/Component.ts:137](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L137)

What both physics plugins' collision hooks receive (`Collision2D` and `Collision` have these and more).
Core names only the shared shape: physics lives in plugins (ADR 0135).

## Properties

### collider

```ts
readonly collider: Component;
```

Defined in: [src/engine/core/Component.ts:139](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L139)

The other collider.

***

### gameObject

```ts
readonly gameObject: GameObject;
```

Defined in: [src/engine/core/Component.ts:143](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L143)

The other collider's owner node.

***

### otherCollider

```ts
readonly otherCollider: Component;
```

Defined in: [src/engine/core/Component.ts:141](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L141)

This side's collider.

***

### rigidbody

```ts
readonly rigidbody: Component | null;
```

Defined in: [src/engine/core/Component.ts:144](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L144)
