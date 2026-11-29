# Class: BallJoint

Defined in: [src/plugins/physics/runtime/Joint.ts:189](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Joint.ts#L189)

Keeps the anchors together but lets the body turn around them, like a shoulder. With `useLimits`, it
twists around `axis` only between `twistLimits` (degrees) and swings off it at most `swing.y` degrees around
the joint frame's y axis and `swing.z` around its z axis (the frame's x axis is `axis`; y and z are the world
axes carried by the shortest turn onto it): an elliptical cone, round when the two are equal. With
`useDrive`, a spring turns the body towards `drive.targetRotation` (see `BallDrive`).

## Extends

- [`Joint`](API-Class-Joint)

## Constructors

### Constructor

```ts
new BallJoint(): BallJoint;
```

#### Returns

`BallJoint`

#### Inherited from

[`Joint`](API-Class-Joint).[`constructor`](API-Class-Joint#constructor)

## Properties

### anchor

```ts
anchor: Vector3;
```

Defined in: [src/plugins/physics/runtime/Joint.ts:59](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Joint.ts#L59)

#### Inherited from

[`Joint`](API-Class-Joint).[`anchor`](API-Class-Joint#anchor)

***

### autoConfigureConnectedAnchor

```ts
autoConfigureConnectedAnchor: boolean = true;
```

Defined in: [src/plugins/physics/runtime/Joint.ts:60](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Joint.ts#L60)

#### Inherited from

[`Joint`](API-Class-Joint).[`autoConfigureConnectedAnchor`](API-Class-Joint#autoconfigureconnectedanchor)

***

### axis

```ts
axis: Vector3;
```

Defined in: [src/plugins/physics/runtime/Joint.ts:191](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Joint.ts#L191)

The twist axis, in this node's local space.

***

### breakForce

```ts
breakForce: number = 0;
```

Defined in: [src/plugins/physics/runtime/Joint.ts:68](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Joint.ts#L68)

The force (newtons) that breaks the joint; 0, the default, never breaks it. When it breaks,
`onJointBreak(joint, force, torque)` runs on the node's behaviors and the joint is destroyed.

#### Inherited from

[`Joint`](API-Class-Joint).[`breakForce`](API-Class-Joint#breakforce)

***

### breakTorque

```ts
breakTorque: number = 0;
```

Defined in: [src/plugins/physics/runtime/Joint.ts:70](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Joint.ts#L70)

The torque (newton-metres) that breaks the joint; 0 never breaks it.

#### Inherited from

[`Joint`](API-Class-Joint).[`breakTorque`](API-Class-Joint#breaktorque)

***

### connectedAnchor

```ts
connectedAnchor: Vector3;
```

Defined in: [src/plugins/physics/runtime/Joint.ts:61](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Joint.ts#L61)

#### Inherited from

[`Joint`](API-Class-Joint).[`connectedAnchor`](API-Class-Joint#connectedanchor)

***

### connectedBody

```ts
connectedBody: GameObject | null = null;
```

Defined in: [src/plugins/physics/runtime/Joint.ts:58](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Joint.ts#L58)

The other body's node; empty joins the body to the world.

#### Inherited from

[`Joint`](API-Class-Joint).[`connectedBody`](API-Class-Joint#connectedbody)

***

### drive

```ts
drive: BallDrive;
```

Defined in: [src/plugins/physics/runtime/Joint.ts:200](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Joint.ts#L200)

Its target, stiffness, damping and force limit change a live joint without rebuilding it, so a clip may drive them (D86).

***

### enableCollision

```ts
enableCollision: boolean = false;
```

Defined in: [src/plugins/physics/runtime/Joint.ts:63](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Joint.ts#L63)

Let the two bodies' colliders collide with each other.

#### Inherited from

[`Joint`](API-Class-Joint).[`enableCollision`](API-Class-Joint#enablecollision)

***

### swing

```ts
swing: BallSwing;
```

Defined in: [src/plugins/physics/runtime/Joint.ts:195](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Joint.ts#L195)

Swing half-angles (degrees) around the frame's y and z axes. A scene's old scalar `swingLimit: s` loads as `{ y: s, z: s }`.

***

### twistLimits

```ts
twistLimits: JointLimits;
```

Defined in: [src/plugins/physics/runtime/Joint.ts:193](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Joint.ts#L193)

***

### useDrive

```ts
useDrive: boolean = false;
```

Defined in: [src/plugins/physics/runtime/Joint.ts:197](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Joint.ts#L197)

Turn the body towards `drive.targetRotation`.

***

### useLimits

```ts
useLimits: boolean = false;
```

Defined in: [src/plugins/physics/runtime/Joint.ts:192](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Joint.ts#L192)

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

[`Joint`](API-Class-Joint).[`body`](API-Class-Joint#body)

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

[`Joint`](API-Class-Joint).[`connectedRigidbody`](API-Class-Joint#connectedrigidbody)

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

[`Joint`](API-Class-Joint).[`enabled`](API-Class-Joint#enabled)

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

[`Joint`](API-Class-Joint).[`gameObject`](API-Class-Joint#gameobject)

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

[`Joint`](API-Class-Joint).[`isActiveAndEnabled`](API-Class-Joint#isactiveandenabled)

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

[`Joint`](API-Class-Joint).[`jointKind`](API-Class-Joint#jointkind)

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

[`Joint`](API-Class-Joint).[`node`](API-Class-Joint#node)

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

[`Joint`](API-Class-Joint).[`owner`](API-Class-Joint#owner)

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

[`Joint`](API-Class-Joint).[`time`](API-Class-Joint#time)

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

[`Joint`](API-Class-Joint).[`transform`](API-Class-Joint#transform)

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

[`Joint`](API-Class-Joint).[`world`](API-Class-Joint#world)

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

[`Joint`](API-Class-Joint).[`instantiate`](API-Class-Joint#instantiate)
