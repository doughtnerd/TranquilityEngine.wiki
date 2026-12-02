# Class: RigidBody

Defined in: [src/plugins/physics/runtime/RigidBody.ts:23](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/RigidBody.ts#L23)

A 3D rigid body (ADR 0005, 0045), the 3D counterpart of RigidBody2D: the same fields, with
vectors in three dimensions and angular velocity in degrees per second around each axis.
Colliders on its node and its descendants (without a body of their own) move with it.

## Extends

- [`Component`](API-Class-Component)

## Constructors

### Constructor

```ts
new RigidBody(): RigidBody;
```

#### Returns

`RigidBody`

#### Inherited from

[`Component`](API-Class-Component).[`constructor`](API-Class-Component#constructor)

## Properties

### angularDrag

```ts
angularDrag: number = 0.05;
```

Defined in: [src/plugins/physics/runtime/RigidBody.ts:31](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/RigidBody.ts#L31)

Angular damping.

***

### bodyType

```ts
bodyType: BodyType = "dynamic";
```

Defined in: [src/plugins/physics/runtime/RigidBody.ts:24](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/RigidBody.ts#L24)

***

### collisionDetection

```ts
collisionDetection: "discrete" | "continuous" = "discrete";
```

Defined in: [src/plugins/physics/runtime/RigidBody.ts:33](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/RigidBody.ts#L33)

***

### constraints

```ts
constraints: RigidBodyConstraints;
```

Defined in: [src/plugins/physics/runtime/RigidBody.ts:32](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/RigidBody.ts#L32)

***

### drag

```ts
drag: number = 0;
```

Defined in: [src/plugins/physics/runtime/RigidBody.ts:29](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/RigidBody.ts#L29)

Linear damping.

***

### gravityScale

```ts
gravityScale: number = 1;
```

Defined in: [src/plugins/physics/runtime/RigidBody.ts:27](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/RigidBody.ts#L27)

***

### interpolate

```ts
interpolate: boolean = true;
```

Defined in: [src/plugins/physics/runtime/RigidBody.ts:38](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/RigidBody.ts#L38)

Show the body between its last two fixed steps when rendering, so it moves smoothly at any frame
rate (ADR 0093). It then trails the simulation by up to one step; headless Worlds never interpolate.

***

### mass

```ts
mass: number = 1;
```

Defined in: [src/plugins/physics/runtime/RigidBody.ts:25](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/RigidBody.ts#L25)

***

### useGravity

```ts
useGravity: boolean = true;
```

Defined in: [src/plugins/physics/runtime/RigidBody.ts:26](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/RigidBody.ts#L26)

## Accessors

### angularVelocity

#### Get Signature

```ts
get angularVelocity(): Vector3;
```

Defined in: [src/plugins/physics/runtime/RigidBody.ts:57](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/RigidBody.ts#L57)

Angular velocity in degrees/second around each world axis. Returns a copy.

##### Returns

[`Vector3`](API-Class-Vector3)

#### Set Signature

```ts
set angularVelocity(degPerSec): void;
```

Defined in: [src/plugins/physics/runtime/RigidBody.ts:61](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/RigidBody.ts#L61)

##### Parameters

###### degPerSec

[`Vec3Like`](API-Interface-Vec3Like)

##### Returns

`void`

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

[`Component`](API-Class-Component).[`enabled`](API-Class-Component#enabled)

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

[`Component`](API-Class-Component).[`gameObject`](API-Class-Component#gameobject)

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

[`Component`](API-Class-Component).[`isActiveAndEnabled`](API-Class-Component#isactiveandenabled)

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

[`Component`](API-Class-Component).[`node`](API-Class-Component#node)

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

[`Component`](API-Class-Component).[`owner`](API-Class-Component#owner)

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

[`Component`](API-Class-Component).[`time`](API-Class-Component#time)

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

[`Component`](API-Class-Component).[`transform`](API-Class-Component#transform)

***

### velocity

#### Get Signature

```ts
get velocity(): Vector3;
```

Defined in: [src/plugins/physics/runtime/RigidBody.ts:47](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/RigidBody.ts#L47)

Linear velocity in units/second (live view: assigning components changes the body).

##### Returns

[`Vector3`](API-Class-Vector3)

#### Set Signature

```ts
set velocity(v): void;
```

Defined in: [src/plugins/physics/runtime/RigidBody.ts:52](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/RigidBody.ts#L52)

##### Parameters

###### v

[`Vec3Like`](API-Interface-Vec3Like)

##### Returns

`void`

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

[`Component`](API-Class-Component).[`world`](API-Class-Component#world)

## Methods

### addForce()

```ts
addForce(force, mode?): void;
```

Defined in: [src/plugins/physics/runtime/RigidBody.ts:66](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/RigidBody.ts#L66)

Apply a force for the next fixed step (`"force"`) or an instant change in momentum (`"impulse"`).

#### Parameters

##### force

[`Vec3Like`](API-Interface-Vec3Like)

##### mode?

[`ForceMode`](API-Type-ForceMode) = `"force"`

#### Returns

`void`

***

### addTorque()

```ts
addTorque(torque, mode?): void;
```

Defined in: [src/plugins/physics/runtime/RigidBody.ts:71](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/RigidBody.ts#L71)

Apply a torque (around world axes) for the next fixed step, or an angular impulse.

#### Parameters

##### torque

[`Vec3Like`](API-Interface-Vec3Like)

##### mode?

[`ForceMode`](API-Type-ForceMode) = `"force"`

#### Returns

`void`

***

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

[`Component`](API-Class-Component).[`instantiate`](API-Class-Component#instantiate)
