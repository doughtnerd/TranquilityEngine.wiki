# Class: CharacterController2D

Defined in: [src/plugins/physics/runtime/CharacterController2D.ts:32](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/CharacterController2D.ts#L32)

The 2D CharacterController (ADR 0091): an upright capsule (`radius`, `height` with the caps
included) that moves by `move(motion)`, sliding along what it hits, climbing slopes up to
`slopeLimit` and steps up to `stepOffset`, sticking to the ground over small drops
(`snapToGround`) and, with `pushBodies`, pushing dynamic bodies. "Up" is +y. Gravity is yours to
apply, or use `simpleMove`.

## Extends

- [`Collider2D`](API-Class-Collider2D)

## Constructors

### Constructor

```ts
new CharacterController2D(): CharacterController2D;
```

#### Returns

`CharacterController2D`

#### Inherited from

[`Collider2D`](API-Class-Collider2D).[`constructor`](API-Class-Collider2D#constructor)

## Properties

### center

```ts
center: Vector2;
```

Defined in: [src/plugins/physics/runtime/Collider2D.ts:21](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Collider2D.ts#L21)

Offset from the node's origin, in local units.

#### Inherited from

[`Collider2D`](API-Class-Collider2D).[`center`](API-Class-Collider2D#center)

***

### height

```ts
height: number = 2;
```

Defined in: [src/plugins/physics/runtime/CharacterController2D.ts:34](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/CharacterController2D.ts#L34)

***

### isTrigger

```ts
isTrigger: boolean = false;
```

Defined in: [src/plugins/physics/runtime/Collider2D.ts:23](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Collider2D.ts#L23)

Triggers report overlaps (onTriggerEnter/Exit) but don't collide.

#### Inherited from

[`Collider2D`](API-Class-Collider2D).[`isTrigger`](API-Class-Collider2D#istrigger)

***

### layer

```ts
layer: string = "Default";
```

Defined in: [src/plugins/physics/runtime/Collider2D.ts:25](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Collider2D.ts#L25)

Collision layer name from project settings.

#### Inherited from

[`Collider2D`](API-Class-Collider2D).[`layer`](API-Class-Collider2D#layer)

***

### mass

```ts
mass: number = 1;
```

Defined in: [src/plugins/physics/runtime/CharacterController2D.ts:45](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/CharacterController2D.ts#L45)

How heavy it is when pushing bodies.

***

### material

```ts
material: PhysicsMaterial;
```

Defined in: [src/plugins/physics/runtime/Collider2D.ts:26](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Collider2D.ts#L26)

#### Inherited from

[`Collider2D`](API-Class-Collider2D).[`material`](API-Class-Collider2D#material)

***

### moveWithPlatforms

```ts
moveWithPlatforms: boolean = true;
```

Defined in: [src/plugins/physics/runtime/CharacterController2D.ts:47](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/CharacterController2D.ts#L47)

Ride kinematic and dynamic bodies it stands on (moving platforms), moving with them each fixed step.

***

### oneWay

```ts
oneWay: boolean = false;
```

Defined in: [src/plugins/physics/runtime/CharacterController2D.ts:49](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/CharacterController2D.ts#L49)

A character controller is never a one-way platform itself; it honours other colliders' `oneWay` (ADR 0439).

#### Overrides

[`Collider2D`](API-Class-Collider2D).[`oneWay`](API-Class-Collider2D#oneway)

***

### pushBodies

```ts
pushBodies: boolean = true;
```

Defined in: [src/plugins/physics/runtime/CharacterController2D.ts:43](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/CharacterController2D.ts#L43)

***

### radius

```ts
radius: number = 0.5;
```

Defined in: [src/plugins/physics/runtime/CharacterController2D.ts:33](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/CharacterController2D.ts#L33)

***

### skinWidth

```ts
skinWidth: number = 0.02;
```

Defined in: [src/plugins/physics/runtime/CharacterController2D.ts:40](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/CharacterController2D.ts#L40)

Gap kept between the capsule and what it touches, in units.

***

### slopeLimit

```ts
slopeLimit: number = 45;
```

Defined in: [src/plugins/physics/runtime/CharacterController2D.ts:36](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/CharacterController2D.ts#L36)

The steepest slope it walks up, in degrees.

***

### snapToGround

```ts
snapToGround: number = 0.2;
```

Defined in: [src/plugins/physics/runtime/CharacterController2D.ts:42](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/CharacterController2D.ts#L42)

How far down it sticks to the ground, in units (0: never).

***

### stepOffset

```ts
stepOffset: number = 0.3;
```

Defined in: [src/plugins/physics/runtime/CharacterController2D.ts:38](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/CharacterController2D.ts#L38)

The highest step it climbs, in units (0: none).

## Accessors

### attachedRigidbody

#### Get Signature

```ts
get attachedRigidbody(): RigidBody2D | null;
```

Defined in: [src/plugins/physics/runtime/CharacterController2D.ts:70](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/CharacterController2D.ts#L70)

The body this collider is attached to: the nearest active RigidBody2D on this node or an ancestor.

##### Returns

[`RigidBody2D`](API-Class-RigidBody2D) \| `null`

#### Overrides

[`Collider2D`](API-Class-Collider2D).[`attachedRigidbody`](API-Class-Collider2D#attachedrigidbody)

***

### collisionFlags

#### Get Signature

```ts
get collisionFlags(): CollisionFlags;
```

Defined in: [src/plugins/physics/runtime/CharacterController2D.ts:61](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/CharacterController2D.ts#L61)

Which sides touched something during the last `move`.

##### Returns

[`CollisionFlags`](API-Interface-CollisionFlags)

***

### enabled

#### Get Signature

```ts
get enabled(): boolean;
```

Defined in: [src/engine/core/Component.ts:57](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L57)

##### Returns

`boolean`

#### Set Signature

```ts
set enabled(value): void;
```

Defined in: [src/engine/core/Component.ts:61](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L61)

##### Parameters

###### value

`boolean`

##### Returns

`void`

#### Inherited from

[`Collider2D`](API-Class-Collider2D).[`enabled`](API-Class-Collider2D#enabled)

***

### gameObject

#### Get Signature

```ts
get gameObject(): GameObject;
```

Defined in: [src/engine/core/Component.ts:37](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L37)

Unity-style alias for `node`.

##### Returns

[`GameObject`](API-Class-GameObject)

#### Inherited from

[`Collider2D`](API-Class-Collider2D).[`gameObject`](API-Class-Collider2D#gameobject)

***

### isActiveAndEnabled

#### Get Signature

```ts
get isActiveAndEnabled(): boolean;
```

Defined in: [src/engine/core/Component.ts:68](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L68)

True when enabled, the node is active in the hierarchy, and the node is in a loaded world.

##### Returns

`boolean`

#### Inherited from

[`Collider2D`](API-Class-Collider2D).[`isActiveAndEnabled`](API-Class-Collider2D#isactiveandenabled)

***

### isGrounded

#### Get Signature

```ts
get isGrounded(): boolean;
```

Defined in: [src/plugins/physics/runtime/CharacterController2D.ts:56](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/CharacterController2D.ts#L56)

True if the last `move` ended on the ground.

##### Returns

`boolean`

***

### node

#### Get Signature

```ts
get node(): GameObject;
```

Defined in: [src/engine/core/Component.ts:32](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L32)

The node this component is on.

##### Returns

[`GameObject`](API-Class-GameObject)

#### Inherited from

[`Collider2D`](API-Class-Collider2D).[`node`](API-Class-Collider2D#node)

***

### owner

#### Get Signature

```ts
get owner(): GameObject;
```

Defined in: [src/engine/core/Component.ts:45](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L45)

The node this component acts for: the node itself when attached directly, or the parent
node when this component lives on a component node (ADR 0009).

##### Returns

[`GameObject`](API-Class-GameObject)

#### Inherited from

[`Collider2D`](API-Class-Collider2D).[`owner`](API-Class-Collider2D#owner)

***

### time

#### Get Signature

```ts
get time(): Readonly<TimeState>;
```

Defined in: [src/engine/core/Component.ts:93](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L93)

This component's World's clock (ADR 0032): the same values as `Time`, but safe to read
outside the World's frame too (after an `await`, say).

##### Returns

`Readonly`\<[`TimeState`](API-Interface-TimeState)\>

#### Inherited from

[`Collider2D`](API-Class-Collider2D).[`time`](API-Class-Collider2D#time)

***

### transform

#### Get Signature

```ts
get transform(): Transform;
```

Defined in: [src/engine/core/Component.ts:51](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L51)

The Transform of the node this component is on, if it has one.

##### Returns

[`Transform`](API-Class-Transform)

#### Inherited from

[`Collider2D`](API-Class-Collider2D).[`transform`](API-Class-Collider2D#transform)

***

### velocity

#### Get Signature

```ts
get velocity(): Vector2;
```

Defined in: [src/plugins/physics/runtime/CharacterController2D.ts:66](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/CharacterController2D.ts#L66)

The velocity of the last `move` (distance moved over the frame's `deltaTime`). Returns a copy.

##### Returns

[`Vector2`](API-Class-Vector2)

***

### world

#### Get Signature

```ts
get world(): WorldHandle;
```

Defined in: [src/engine/core/Component.ts:82](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L82)

A handle on this component's World (ADR 0132): the same one `Engine.findWorld` returns. Load
a scene into it, pause, connect or destroy it: `this.world.loadScene("scenes/level2.scene.json")`.
Throws for a World no Engine owns.

##### Returns

[`WorldHandle`](API-Interface-WorldHandle)

#### Inherited from

[`Collider2D`](API-Class-Collider2D).[`world`](API-Class-Collider2D#world)

## Methods

### dropThrough()

```ts
dropThrough(): void;
```

Defined in: [src/plugins/physics/runtime/CharacterController2D.ts:98](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/CharacterController2D.ts#L98)

Pass down through every one-way collider it stands on or overlaps now (ADR 0439): Down + Jump on a plank. One-way
colliders reached later still hold it, so the next platform below catches it; solid colliders always do. Does
nothing on a backend without one-way platforms.

#### Returns

`void`

***

### instantiate()

```ts
instantiate(prefabPath, options?): GameObject;
```

Defined in: [src/engine/core/Component.ts:103](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L103)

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

[`Collider2D`](API-Class-Collider2D).[`instantiate`](API-Class-Collider2D#instantiate)

***

### move()

```ts
move(motion): CollisionFlags;
```

Defined in: [src/plugins/physics/runtime/CharacterController2D.ts:75](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/CharacterController2D.ts#L75)

Move by `motion`, sliding along what it hits. The node moves at once. See CharacterController.move.

#### Parameters

##### motion

[`Vec2Like`](API-Interface-Vec2Like)

#### Returns

[`CollisionFlags`](API-Interface-CollisionFlags)

***

### simpleMove()

```ts
simpleMove(speed): boolean;
```

Defined in: [src/plugins/physics/runtime/CharacterController2D.ts:103](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/CharacterController2D.ts#L103)

Walk at `speed.x` units per second for this frame, falling with gravity when not grounded. Returns `isGrounded`.

#### Parameters

##### speed

[`Vec2Like`](API-Interface-Vec2Like)

#### Returns

`boolean`
