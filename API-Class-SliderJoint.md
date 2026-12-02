# Class: SliderJoint

Defined in: [src/plugins/physics/runtime/Joint.ts:171](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Joint.ts#L171)

Lets the body slide along `axis` without turning, like a drawer; limits and targets in units.

## Extends

- [`AxisJoint`](API-Class-AxisJoint)

## Constructors

### Constructor

```ts
new SliderJoint(): SliderJoint;
```

#### Returns

`SliderJoint`

#### Inherited from

[`AxisJoint`](API-Class-AxisJoint).[`constructor`](API-Class-AxisJoint#constructor)

## Properties

### anchor

```ts
anchor: Vector3;
```

Defined in: [src/plugins/physics/runtime/Joint.ts:59](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Joint.ts#L59)

#### Inherited from

[`AxisJoint`](API-Class-AxisJoint).[`anchor`](API-Class-AxisJoint#anchor)

***

### autoConfigureConnectedAnchor

```ts
autoConfigureConnectedAnchor: boolean = true;
```

Defined in: [src/plugins/physics/runtime/Joint.ts:60](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Joint.ts#L60)

#### Inherited from

[`AxisJoint`](API-Class-AxisJoint).[`autoConfigureConnectedAnchor`](API-Class-AxisJoint#autoconfigureconnectedanchor)

***

### axis

```ts
axis: Vector3;
```

Defined in: [src/plugins/physics/runtime/Joint.ts:136](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Joint.ts#L136)

The axis it turns around (hinge) or slides along (slider), in this node's local space.

#### Inherited from

[`AxisJoint`](API-Class-AxisJoint).[`axis`](API-Class-AxisJoint#axis)

***

### breakForce

```ts
breakForce: number = 0;
```

Defined in: [src/plugins/physics/runtime/Joint.ts:68](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Joint.ts#L68)

The force (newtons) that breaks the joint; 0, the default, never breaks it. When it breaks,
`onJointBreak(joint, force, torque)` runs on the node's behaviors and the joint is destroyed.

#### Inherited from

[`AxisJoint`](API-Class-AxisJoint).[`breakForce`](API-Class-AxisJoint#breakforce)

***

### breakTorque

```ts
breakTorque: number = 0;
```

Defined in: [src/plugins/physics/runtime/Joint.ts:70](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Joint.ts#L70)

The torque (newton-metres) that breaks the joint; 0 never breaks it.

#### Inherited from

[`AxisJoint`](API-Class-AxisJoint).[`breakTorque`](API-Class-AxisJoint#breaktorque)

***

### connectedAnchor

```ts
connectedAnchor: Vector3;
```

Defined in: [src/plugins/physics/runtime/Joint.ts:61](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Joint.ts#L61)

#### Inherited from

[`AxisJoint`](API-Class-AxisJoint).[`connectedAnchor`](API-Class-AxisJoint#connectedanchor)

***

### connectedBody

```ts
connectedBody: GameObject | null = null;
```

Defined in: [src/plugins/physics/runtime/Joint.ts:58](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Joint.ts#L58)

The other body's node; empty joins the body to the world.

#### Inherited from

[`AxisJoint`](API-Class-AxisJoint).[`connectedBody`](API-Class-AxisJoint#connectedbody)

***

### enableCollision

```ts
enableCollision: boolean = false;
```

Defined in: [src/plugins/physics/runtime/Joint.ts:63](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Joint.ts#L63)

Let the two bodies' colliders collide with each other.

#### Inherited from

[`AxisJoint`](API-Class-AxisJoint).[`enableCollision`](API-Class-AxisJoint#enablecollision)

***

### limits

```ts
limits: JointLimits;
```

Defined in: [src/plugins/physics/runtime/Joint.ts:138](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Joint.ts#L138)

#### Inherited from

[`AxisJoint`](API-Class-AxisJoint).[`limits`](API-Class-AxisJoint#limits)

***

### motor

```ts
motor: JointMotor;
```

Defined in: [src/plugins/physics/runtime/Joint.ts:140](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Joint.ts#L140)

#### Inherited from

[`AxisJoint`](API-Class-AxisJoint).[`motor`](API-Class-AxisJoint#motor)

***

### spring

```ts
spring: JointSpring;
```

Defined in: [src/plugins/physics/runtime/Joint.ts:144](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Joint.ts#L144)

`targetPosition` changes a live joint without rebuilding it, so a clip may drive it (D86).

#### Inherited from

[`AxisJoint`](API-Class-AxisJoint).[`spring`](API-Class-AxisJoint#spring)

***

### useLimits

```ts
useLimits: boolean = false;
```

Defined in: [src/plugins/physics/runtime/Joint.ts:137](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Joint.ts#L137)

#### Inherited from

[`AxisJoint`](API-Class-AxisJoint).[`useLimits`](API-Class-AxisJoint#uselimits)

***

### useMotor

```ts
useMotor: boolean = false;
```

Defined in: [src/plugins/physics/runtime/Joint.ts:139](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Joint.ts#L139)

#### Inherited from

[`AxisJoint`](API-Class-AxisJoint).[`useMotor`](API-Class-AxisJoint#usemotor)

***

### useSpring

```ts
useSpring: boolean = false;
```

Defined in: [src/plugins/physics/runtime/Joint.ts:142](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Joint.ts#L142)

Ignored while `useMotor` is on.

#### Inherited from

[`AxisJoint`](API-Class-AxisJoint).[`useSpring`](API-Class-AxisJoint#usespring)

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

#### Inherited from

[`AxisJoint`](API-Class-AxisJoint).[`body`](API-Class-AxisJoint#body)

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

#### Inherited from

[`AxisJoint`](API-Class-AxisJoint).[`connectedRigidbody`](API-Class-AxisJoint#connectedrigidbody)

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

[`AxisJoint`](API-Class-AxisJoint).[`enabled`](API-Class-AxisJoint#enabled)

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

[`AxisJoint`](API-Class-AxisJoint).[`gameObject`](API-Class-AxisJoint#gameobject)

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

[`AxisJoint`](API-Class-AxisJoint).[`isActiveAndEnabled`](API-Class-AxisJoint#isactiveandenabled)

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

#### Inherited from

[`AxisJoint`](API-Class-AxisJoint).[`jointKind`](API-Class-AxisJoint#jointkind)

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

[`AxisJoint`](API-Class-AxisJoint).[`node`](API-Class-AxisJoint#node)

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

[`AxisJoint`](API-Class-AxisJoint).[`owner`](API-Class-AxisJoint#owner)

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

[`AxisJoint`](API-Class-AxisJoint).[`time`](API-Class-AxisJoint#time)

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

[`AxisJoint`](API-Class-AxisJoint).[`transform`](API-Class-AxisJoint#transform)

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

[`AxisJoint`](API-Class-AxisJoint).[`world`](API-Class-AxisJoint#world)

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

[`AxisJoint`](API-Class-AxisJoint).[`instantiate`](API-Class-AxisJoint#instantiate)
