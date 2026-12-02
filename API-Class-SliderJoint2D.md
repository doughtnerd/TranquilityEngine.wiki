# Class: SliderJoint2D

Defined in: [src/plugins/physics/runtime/Joint2D.ts:148](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Joint2D.ts#L148)

Lets the body slide along `axis` without turning; limits and targets in units.

## Extends

- [`AxisJoint2D`](API-Class-AxisJoint2D)

## Constructors

### Constructor

```ts
new SliderJoint2D(): SliderJoint2D;
```

#### Returns

`SliderJoint2D`

#### Inherited from

[`AxisJoint2D`](API-Class-AxisJoint2D).[`constructor`](API-Class-AxisJoint2D#constructor)

## Properties

### anchor

```ts
anchor: Vector2;
```

Defined in: [src/plugins/physics/runtime/Joint2D.ts:42](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Joint2D.ts#L42)

#### Inherited from

[`AxisJoint2D`](API-Class-AxisJoint2D).[`anchor`](API-Class-AxisJoint2D#anchor)

***

### autoConfigureConnectedAnchor

```ts
autoConfigureConnectedAnchor: boolean = true;
```

Defined in: [src/plugins/physics/runtime/Joint2D.ts:43](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Joint2D.ts#L43)

#### Inherited from

[`AxisJoint2D`](API-Class-AxisJoint2D).[`autoConfigureConnectedAnchor`](API-Class-AxisJoint2D#autoconfigureconnectedanchor)

***

### axis

```ts
axis: Vector2;
```

Defined in: [src/plugins/physics/runtime/Joint2D.ts:150](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Joint2D.ts#L150)

The direction it slides along, in this node's local space.

***

### breakForce

```ts
breakForce: number = 0;
```

Defined in: [src/plugins/physics/runtime/Joint2D.ts:48](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Joint2D.ts#L48)

The force (newtons) that breaks the joint; 0 never breaks it. See Joint.breakForce.

#### Inherited from

[`AxisJoint2D`](API-Class-AxisJoint2D).[`breakForce`](API-Class-AxisJoint2D#breakforce)

***

### breakTorque

```ts
breakTorque: number = 0;
```

Defined in: [src/plugins/physics/runtime/Joint2D.ts:50](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Joint2D.ts#L50)

The torque (newton-metres) that breaks the joint; 0 never breaks it.

#### Inherited from

[`AxisJoint2D`](API-Class-AxisJoint2D).[`breakTorque`](API-Class-AxisJoint2D#breaktorque)

***

### connectedAnchor

```ts
connectedAnchor: Vector2;
```

Defined in: [src/plugins/physics/runtime/Joint2D.ts:44](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Joint2D.ts#L44)

#### Inherited from

[`AxisJoint2D`](API-Class-AxisJoint2D).[`connectedAnchor`](API-Class-AxisJoint2D#connectedanchor)

***

### connectedBody

```ts
connectedBody: GameObject | null = null;
```

Defined in: [src/plugins/physics/runtime/Joint2D.ts:41](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Joint2D.ts#L41)

The other body's node; empty joins the body to the world.

#### Inherited from

[`AxisJoint2D`](API-Class-AxisJoint2D).[`connectedBody`](API-Class-AxisJoint2D#connectedbody)

***

### enableCollision

```ts
enableCollision: boolean = false;
```

Defined in: [src/plugins/physics/runtime/Joint2D.ts:46](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Joint2D.ts#L46)

Let the two bodies' colliders collide with each other.

#### Inherited from

[`AxisJoint2D`](API-Class-AxisJoint2D).[`enableCollision`](API-Class-AxisJoint2D#enablecollision)

***

### limits

```ts
limits: JointLimits;
```

Defined in: [src/plugins/physics/runtime/Joint2D.ts:116](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Joint2D.ts#L116)

#### Inherited from

[`AxisJoint2D`](API-Class-AxisJoint2D).[`limits`](API-Class-AxisJoint2D#limits)

***

### motor

```ts
motor: JointMotor;
```

Defined in: [src/plugins/physics/runtime/Joint2D.ts:118](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Joint2D.ts#L118)

#### Inherited from

[`AxisJoint2D`](API-Class-AxisJoint2D).[`motor`](API-Class-AxisJoint2D#motor)

***

### spring

```ts
spring: JointSpring;
```

Defined in: [src/plugins/physics/runtime/Joint2D.ts:121](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Joint2D.ts#L121)

#### Inherited from

[`AxisJoint2D`](API-Class-AxisJoint2D).[`spring`](API-Class-AxisJoint2D#spring)

***

### useLimits

```ts
useLimits: boolean = false;
```

Defined in: [src/plugins/physics/runtime/Joint2D.ts:115](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Joint2D.ts#L115)

#### Inherited from

[`AxisJoint2D`](API-Class-AxisJoint2D).[`useLimits`](API-Class-AxisJoint2D#uselimits)

***

### useMotor

```ts
useMotor: boolean = false;
```

Defined in: [src/plugins/physics/runtime/Joint2D.ts:117](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Joint2D.ts#L117)

#### Inherited from

[`AxisJoint2D`](API-Class-AxisJoint2D).[`useMotor`](API-Class-AxisJoint2D#usemotor)

***

### useSpring

```ts
useSpring: boolean = false;
```

Defined in: [src/plugins/physics/runtime/Joint2D.ts:120](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Joint2D.ts#L120)

Ignored while `useMotor` is on.

#### Inherited from

[`AxisJoint2D`](API-Class-AxisJoint2D).[`useSpring`](API-Class-AxisJoint2D#usespring)

## Accessors

### body

#### Get Signature

```ts
get body(): RigidBody2D | null;
```

Defined in: [src/plugins/physics/runtime/Joint2D.ts:56](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Joint2D.ts#L56)

The body this joint moves: the nearest active RigidBody on this node or above it.

##### Returns

[`RigidBody2D`](API-Class-RigidBody2D) \| `null`

#### Inherited from

[`AxisJoint2D`](API-Class-AxisJoint2D).[`body`](API-Class-AxisJoint2D#body)

***

### connectedRigidbody

#### Get Signature

```ts
get connectedRigidbody(): RigidBody2D | null;
```

Defined in: [src/plugins/physics/runtime/Joint2D.ts:61](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Joint2D.ts#L61)

The connected node's body (its own RigidBody or the nearest above it), or null for the world.

##### Returns

[`RigidBody2D`](API-Class-RigidBody2D) \| `null`

#### Inherited from

[`AxisJoint2D`](API-Class-AxisJoint2D).[`connectedRigidbody`](API-Class-AxisJoint2D#connectedrigidbody)

***

### enabled

#### Get Signature

```ts
get enabled(): boolean;
```

Defined in: [src/engine/core/Component.ts:63](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L63)

##### Returns

`boolean`

#### Set Signature

```ts
set enabled(value): void;
```

Defined in: [src/engine/core/Component.ts:67](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L67)

##### Parameters

###### value

`boolean`

##### Returns

`void`

#### Inherited from

[`AxisJoint2D`](API-Class-AxisJoint2D).[`enabled`](API-Class-AxisJoint2D#enabled)

***

### gameObject

#### Get Signature

```ts
get gameObject(): GameObject;
```

Defined in: [src/engine/core/Component.ts:43](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L43)

Unity-style alias for `node`.

##### Returns

[`GameObject`](API-Class-GameObject)

#### Inherited from

[`AxisJoint2D`](API-Class-AxisJoint2D).[`gameObject`](API-Class-AxisJoint2D#gameobject)

***

### isActiveAndEnabled

#### Get Signature

```ts
get isActiveAndEnabled(): boolean;
```

Defined in: [src/engine/core/Component.ts:74](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L74)

True when enabled, the node is active in the hierarchy, and the node is in a loaded world.

##### Returns

`boolean`

#### Inherited from

[`AxisJoint2D`](API-Class-AxisJoint2D).[`isActiveAndEnabled`](API-Class-AxisJoint2D#isactiveandenabled)

***

### jointKind

#### Get Signature

```ts
get jointKind(): JointKind;
```

Defined in: [src/plugins/physics/runtime/Joint2D.ts:66](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Joint2D.ts#L66)

What kind of joint this is.

##### Returns

[`JointKind`](API-Type-JointKind)

#### Inherited from

[`AxisJoint2D`](API-Class-AxisJoint2D).[`jointKind`](API-Class-AxisJoint2D#jointkind)

***

### node

#### Get Signature

```ts
get node(): GameObject;
```

Defined in: [src/engine/core/Component.ts:38](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L38)

The node this component is on.

##### Returns

[`GameObject`](API-Class-GameObject)

#### Inherited from

[`AxisJoint2D`](API-Class-AxisJoint2D).[`node`](API-Class-AxisJoint2D#node)

***

### owner

#### Get Signature

```ts
get owner(): GameObject;
```

Defined in: [src/engine/core/Component.ts:51](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L51)

The node this component acts for: the node itself when attached directly, or the parent
node when this component lives on a component node (ADR 0009).

##### Returns

[`GameObject`](API-Class-GameObject)

#### Inherited from

[`AxisJoint2D`](API-Class-AxisJoint2D).[`owner`](API-Class-AxisJoint2D#owner)

***

### time

#### Get Signature

```ts
get time(): Readonly<TimeState>;
```

Defined in: [src/engine/core/Component.ts:99](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L99)

This component's World's clock (ADR 0032): the same values as `Time`, but safe to read
outside the World's frame too (after an `await`, say).

##### Returns

`Readonly`\<[`TimeState`](API-Interface-TimeState)\>

#### Inherited from

[`AxisJoint2D`](API-Class-AxisJoint2D).[`time`](API-Class-AxisJoint2D#time)

***

### transform

#### Get Signature

```ts
get transform(): Transform;
```

Defined in: [src/engine/core/Component.ts:57](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L57)

The Transform of the node this component is on, if it has one.

##### Returns

[`Transform`](API-Class-Transform)

#### Inherited from

[`AxisJoint2D`](API-Class-AxisJoint2D).[`transform`](API-Class-AxisJoint2D#transform)

***

### world

#### Get Signature

```ts
get world(): WorldHandle;
```

Defined in: [src/engine/core/Component.ts:88](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L88)

A handle on this component's World (ADR 0132): the same one `Engine.findWorld` returns. Load
a scene into it, pause, connect or destroy it: `this.world.loadScene("scenes/level2.scene.json")`.
Throws for a World no Engine owns.

##### Returns

[`WorldHandle`](API-Interface-WorldHandle)

#### Inherited from

[`AxisJoint2D`](API-Class-AxisJoint2D).[`world`](API-Class-AxisJoint2D#world)

## Methods

### instantiate()

```ts
instantiate(prefabPath, options?): GameObject;
```

Defined in: [src/engine/core/Component.ts:109](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L109)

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

[`AxisJoint2D`](API-Class-AxisJoint2D).[`instantiate`](API-Class-AxisJoint2D#instantiate)
