# Abstract Class: Collider2D

Defined in: [src/plugins/physics/runtime/Collider2D.ts:19](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Collider2D.ts#L19)

Base class for 2D colliders (ADR 0005). Without a RigidBody2D on the node or an ancestor, a collider is static.

## Extends

- [`Component`](API-Class-Component)

## Extended by

- [`BoxCollider2D`](API-Class-BoxCollider2D)
- [`CircleCollider2D`](API-Class-CircleCollider2D)
- [`EdgeCollider2D`](API-Class-EdgeCollider2D)
- [`PolygonCollider2D`](API-Class-PolygonCollider2D)
- [`CharacterController2D`](API-Class-CharacterController2D)
- [`ShapeCollider2D`](API-Class-ShapeCollider2D)

## Constructors

### Constructor

```ts
new Collider2D(): Collider2D;
```

#### Returns

`Collider2D`

#### Inherited from

[`Component`](API-Class-Component).[`constructor`](API-Class-Component#constructor)

## Properties

### center

```ts
center: Vector2;
```

Defined in: [src/plugins/physics/runtime/Collider2D.ts:21](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Collider2D.ts#L21)

Offset from the node's origin, in local units.

***

### isTrigger

```ts
isTrigger: boolean = false;
```

Defined in: [src/plugins/physics/runtime/Collider2D.ts:23](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Collider2D.ts#L23)

Triggers report overlaps (onTriggerEnter/Exit) but don't collide.

***

### layer

```ts
layer: string = "Default";
```

Defined in: [src/plugins/physics/runtime/Collider2D.ts:25](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Collider2D.ts#L25)

Collision layer name from project settings.

***

### material

```ts
material: PhysicsMaterial;
```

Defined in: [src/plugins/physics/runtime/Collider2D.ts:26](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Collider2D.ts#L26)

***

### oneWay

```ts
oneWay: boolean = false;
```

Defined in: [src/plugins/physics/runtime/Collider2D.ts:32](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Collider2D.ts#L32)

Collide only with bodies coming down onto it from above, along the node's +Y (turned and mirrored with the node):
bodies and character controllers pass up through it and land on top (ADR 0439). Triggers ignore it. On a
ShapeCollider2D every shape it builds is one-way. A backend without one-way platforms keeps it solid.

## Accessors

### attachedRigidbody

#### Get Signature

```ts
get attachedRigidbody(): RigidBody2D | null;
```

Defined in: [src/plugins/physics/runtime/Collider2D.ts:37](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Collider2D.ts#L37)

The body this collider is attached to: the nearest active RigidBody2D on this node or an ancestor.

##### Returns

[`RigidBody2D`](API-Class-RigidBody2D) \| `null`

***

### enabled

#### Get Signature

```ts
get enabled(): boolean;
```

Defined in: [src/engine/core/Component.ts:62](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L62)

##### Returns

`boolean`

#### Set Signature

```ts
set enabled(value): void;
```

Defined in: [src/engine/core/Component.ts:66](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L66)

##### Parameters

###### value

`boolean`

##### Returns

`void`

#### Inherited from

[`Component`](API-Class-Component).[`enabled`](API-Class-Component#enabled)

***

### gameObject

#### Get Signature

```ts
get gameObject(): GameObject;
```

Defined in: [src/engine/core/Component.ts:42](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L42)

Unity-style alias for `node`.

##### Returns

[`GameObject`](API-Class-GameObject)

#### Inherited from

[`Component`](API-Class-Component).[`gameObject`](API-Class-Component#gameobject)

***

### isActiveAndEnabled

#### Get Signature

```ts
get isActiveAndEnabled(): boolean;
```

Defined in: [src/engine/core/Component.ts:73](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L73)

True when enabled, the node is active in the hierarchy, and the node is in a loaded world.

##### Returns

`boolean`

#### Inherited from

[`Component`](API-Class-Component).[`isActiveAndEnabled`](API-Class-Component#isactiveandenabled)

***

### node

#### Get Signature

```ts
get node(): GameObject;
```

Defined in: [src/engine/core/Component.ts:37](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L37)

The node this component is on.

##### Returns

[`GameObject`](API-Class-GameObject)

#### Inherited from

[`Component`](API-Class-Component).[`node`](API-Class-Component#node)

***

### owner

#### Get Signature

```ts
get owner(): GameObject;
```

Defined in: [src/engine/core/Component.ts:50](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L50)

The node this component acts for: the node itself when attached directly, or the parent
node when this component lives on a component node (ADR 0009).

##### Returns

[`GameObject`](API-Class-GameObject)

#### Inherited from

[`Component`](API-Class-Component).[`owner`](API-Class-Component#owner)

***

### time

#### Get Signature

```ts
get time(): Readonly<TimeState>;
```

Defined in: [src/engine/core/Component.ts:98](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L98)

This component's World's clock (ADR 0032): the same values as `Time`, but safe to read
outside the World's frame too (after an `await`, say).

##### Returns

`Readonly`\<[`TimeState`](API-Interface-TimeState)\>

#### Inherited from

[`Component`](API-Class-Component).[`time`](API-Class-Component#time)

***

### transform

#### Get Signature

```ts
get transform(): Transform;
```

Defined in: [src/engine/core/Component.ts:56](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L56)

The Transform of the node this component is on, if it has one.

##### Returns

[`Transform`](API-Class-Transform)

#### Inherited from

[`Component`](API-Class-Component).[`transform`](API-Class-Component#transform)

***

### world

#### Get Signature

```ts
get world(): WorldHandle;
```

Defined in: [src/engine/core/Component.ts:87](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L87)

A handle on this component's World (ADR 0132): the same one `Engine.findWorld` returns. Load
a scene into it, pause, connect or destroy it: `this.world.loadScene("scenes/level2.scene.json")`.
Throws for a World no Engine owns.

##### Returns

[`WorldHandle`](API-Interface-WorldHandle)

#### Inherited from

[`Component`](API-Class-Component).[`world`](API-Class-Component#world)

## Methods

### instantiate()

```ts
instantiate(prefabPath, options?): GameObject;
```

Defined in: [src/engine/core/Component.ts:108](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L108)

Instantiate a prefab in this component's World (ADR 0034), like `GameObject.instantiate`.
Use it in code that may run after an `await`: by then the frame is over and the current World
is the Engine's default one, which may not be this component's. A `parent` from another
World throws.

#### Parameters

##### prefabPath

`string`

##### options?

[`InstantiateOptions`](API-Interface-InstantiateOptions) = `{}`

#### Returns

[`GameObject`](API-Class-GameObject)

#### Inherited from

[`Component`](API-Class-Component).[`instantiate`](API-Class-Component#instantiate)
