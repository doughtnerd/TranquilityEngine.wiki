# Abstract Class: Joint

Defined in: [src/plugins/physics/runtime/Joint.ts:56](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Joint.ts#L56)

Base class for 3D joints (ADR 0005, 0092). A joint links the RigidBody on its node (or the nearest
one above it) to `connectedBody`, a node with a RigidBody, or to the world when that's empty.
`anchor` is the joint's point in this node's local space; with `autoConfigureConnectedAnchor` the
other body's anchor is wherever that point is when the joint is made, otherwise `connectedAnchor`
in the connected node's local space (world space when connected to the world). Joints rest in the
pose the bodies are in when the joint is made.

## Extends

- [`Component`](API-Class-Component)

## Extended by

- [`AxisJoint`](API-Class-AxisJoint)
- [`BallJoint`](API-Class-BallJoint)
- [`FixedJoint`](API-Class-FixedJoint)
- [`RopeJoint`](API-Class-RopeJoint)
- [`SpringJoint`](API-Class-SpringJoint)

## Constructors

### Constructor

```ts
new Joint(): Joint;
```

#### Returns

`Joint`

#### Inherited from

[`Component`](API-Class-Component).[`constructor`](API-Class-Component#constructor)

## Properties

### anchor

```ts
anchor: Vector3;
```

Defined in: [src/plugins/physics/runtime/Joint.ts:59](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Joint.ts#L59)

***

### autoConfigureConnectedAnchor

```ts
autoConfigureConnectedAnchor: boolean = true;
```

Defined in: [src/plugins/physics/runtime/Joint.ts:60](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Joint.ts#L60)

***

### breakForce

```ts
breakForce: number = 0;
```

Defined in: [src/plugins/physics/runtime/Joint.ts:68](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Joint.ts#L68)

The force (newtons) that breaks the joint; 0, the default, never breaks it. When it breaks,
`onJointBreak(joint, force, torque)` runs on the node's behaviors and the joint is destroyed.

***

### breakTorque

```ts
breakTorque: number = 0;
```

Defined in: [src/plugins/physics/runtime/Joint.ts:70](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Joint.ts#L70)

The torque (newton-metres) that breaks the joint; 0 never breaks it.

***

### connectedAnchor

```ts
connectedAnchor: Vector3;
```

Defined in: [src/plugins/physics/runtime/Joint.ts:61](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Joint.ts#L61)

***

### connectedBody

```ts
connectedBody: GameObject | null = null;
```

Defined in: [src/plugins/physics/runtime/Joint.ts:58](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Joint.ts#L58)

The other body's node; empty joins the body to the world.

***

### enableCollision

```ts
enableCollision: boolean = false;
```

Defined in: [src/plugins/physics/runtime/Joint.ts:63](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Joint.ts#L63)

Let the two bodies' colliders collide with each other.

## Accessors

### body

#### Get Signature

```ts
get body(): RigidBody | null;
```

Defined in: [src/plugins/physics/runtime/Joint.ts:76](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Joint.ts#L76)

The body this joint moves: the nearest active RigidBody on this node or above it.

##### Returns

[`RigidBody`](API-Class-RigidBody) \| `null`

***

### connectedRigidbody

#### Get Signature

```ts
get connectedRigidbody(): RigidBody | null;
```

Defined in: [src/plugins/physics/runtime/Joint.ts:81](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Joint.ts#L81)

The connected node's body (its own RigidBody or the nearest above it), or null for the world.

##### Returns

[`RigidBody`](API-Class-RigidBody) \| `null`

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

### jointKind

#### Get Signature

```ts
get jointKind(): JointKind;
```

Defined in: [src/plugins/physics/runtime/Joint.ts:86](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Joint.ts#L86)

What kind of joint this is.

##### Returns

[`JointKind`](API-Type-JointKind)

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
