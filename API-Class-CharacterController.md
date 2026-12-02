# Class: CharacterController

Defined in: [src/plugins/physics/runtime/CharacterController.ts:42](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/CharacterController.ts#L42)

A character that moves by `move(motion)` and slides along what it hits instead of being pushed
by forces (ADR 0005, 0091), on Rapier's kinematic character controller. Its shape is an upright
capsule (`radius`, `height` with the caps included, at `center`) that doesn't turn with the node.
It climbs slopes up to `slopeLimit` and steps up to `stepOffset` high, keeps to the ground over
small drops (`snapToGround`), and with `pushBodies` pushes dynamic bodies it walks into as if it
weighed `mass`. It never needs a RigidBody, and ignores one on its node or above it.

Gravity is yours to apply: add it to the motion you pass to `move`, or use `simpleMove`.

## Extends

- [`Collider`](API-Class-Collider)

## Constructors

### Constructor

```ts
new CharacterController(): CharacterController;
```

#### Returns

`CharacterController`

#### Inherited from

[`Collider`](API-Class-Collider).[`constructor`](API-Class-Collider#constructor)

## Properties

### center

```ts
center: Vector3;
```

Defined in: [src/plugins/physics/runtime/Collider.ts:19](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Collider.ts#L19)

Offset from the node's origin, in local units.

#### Inherited from

[`Collider`](API-Class-Collider).[`center`](API-Class-Collider#center)

***

### height

```ts
height: number = 2;
```

Defined in: [src/plugins/physics/runtime/CharacterController.ts:44](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/CharacterController.ts#L44)

***

### isTrigger

```ts
isTrigger: boolean = false;
```

Defined in: [src/plugins/physics/runtime/Collider.ts:21](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Collider.ts#L21)

Triggers report overlaps (onTriggerEnter/Exit) but don't collide.

#### Inherited from

[`Collider`](API-Class-Collider).[`isTrigger`](API-Class-Collider#istrigger)

***

### layer

```ts
layer: string = "Default";
```

Defined in: [src/plugins/physics/runtime/Collider.ts:23](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Collider.ts#L23)

Collision layer name from project settings.

#### Inherited from

[`Collider`](API-Class-Collider).[`layer`](API-Class-Collider#layer)

***

### mass

```ts
mass: number = 1;
```

Defined in: [src/plugins/physics/runtime/CharacterController.ts:56](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/CharacterController.ts#L56)

How heavy it is when pushing bodies.

***

### material

```ts
material: PhysicsMaterial;
```

Defined in: [src/plugins/physics/runtime/Collider.ts:24](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Collider.ts#L24)

#### Inherited from

[`Collider`](API-Class-Collider).[`material`](API-Class-Collider#material)

***

### moveWithPlatforms

```ts
moveWithPlatforms: boolean = true;
```

Defined in: [src/plugins/physics/runtime/CharacterController.ts:58](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/CharacterController.ts#L58)

Ride kinematic and dynamic bodies it stands on (moving platforms), moving with them each fixed step.

***

### pushBodies

```ts
pushBodies: boolean = true;
```

Defined in: [src/plugins/physics/runtime/CharacterController.ts:54](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/CharacterController.ts#L54)

Push dynamic bodies it runs into.

***

### radius

```ts
radius: number = 0.5;
```

Defined in: [src/plugins/physics/runtime/CharacterController.ts:43](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/CharacterController.ts#L43)

***

### skinWidth

```ts
skinWidth: number = 0.02;
```

Defined in: [src/plugins/physics/runtime/CharacterController.ts:50](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/CharacterController.ts#L50)

Gap kept between the capsule and what it touches, in units. Small but not zero.

***

### slopeLimit

```ts
slopeLimit: number = 45;
```

Defined in: [src/plugins/physics/runtime/CharacterController.ts:46](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/CharacterController.ts#L46)

The steepest slope it walks up, in degrees; steeper ones are walls.

***

### snapToGround

```ts
snapToGround: number = 0.2;
```

Defined in: [src/plugins/physics/runtime/CharacterController.ts:52](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/CharacterController.ts#L52)

How far down it sticks to the ground when walking off small drops or down slopes, in units (0: never).

***

### stepOffset

```ts
stepOffset: number = 0.3;
```

Defined in: [src/plugins/physics/runtime/CharacterController.ts:48](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/CharacterController.ts#L48)

The highest step it climbs without jumping, in units (0: none).

## Accessors

### attachedRigidbody

#### Get Signature

```ts
get attachedRigidbody(): RigidBody | null;
```

Defined in: [src/plugins/physics/runtime/CharacterController.ts:80](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/CharacterController.ts#L80)

Never attached to a body: a character controller moves itself.

##### Returns

[`RigidBody`](API-Class-RigidBody) \| `null`

#### Overrides

[`Collider`](API-Class-Collider).[`attachedRigidbody`](API-Class-Collider#attachedrigidbody)

***

### collisionFlags

#### Get Signature

```ts
get collisionFlags(): CollisionFlags;
```

Defined in: [src/plugins/physics/runtime/CharacterController.ts:70](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/CharacterController.ts#L70)

Which sides touched something during the last `move`.

##### Returns

[`CollisionFlags`](API-Interface-CollisionFlags)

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

[`Collider`](API-Class-Collider).[`enabled`](API-Class-Collider#enabled)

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

[`Collider`](API-Class-Collider).[`gameObject`](API-Class-Collider#gameobject)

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

[`Collider`](API-Class-Collider).[`isActiveAndEnabled`](API-Class-Collider#isactiveandenabled)

***

### isGrounded

#### Get Signature

```ts
get isGrounded(): boolean;
```

Defined in: [src/plugins/physics/runtime/CharacterController.ts:65](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/CharacterController.ts#L65)

True if the last `move` ended on the ground (or snapped to it).

##### Returns

`boolean`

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

[`Collider`](API-Class-Collider).[`node`](API-Class-Collider#node)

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

[`Collider`](API-Class-Collider).[`owner`](API-Class-Collider#owner)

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

[`Collider`](API-Class-Collider).[`time`](API-Class-Collider#time)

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

[`Collider`](API-Class-Collider).[`transform`](API-Class-Collider#transform)

***

### velocity

#### Get Signature

```ts
get velocity(): Vector3;
```

Defined in: [src/plugins/physics/runtime/CharacterController.ts:75](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/CharacterController.ts#L75)

The velocity of the last `move`: how far it actually went, over the frame's `deltaTime`. Returns a copy.

##### Returns

[`Vector3`](API-Class-Vector3)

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

[`Collider`](API-Class-Collider).[`world`](API-Class-Collider#world)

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

[`Collider`](API-Class-Collider).[`instantiate`](API-Class-Collider#instantiate)

***

### move()

```ts
move(motion): CollisionFlags;
```

Defined in: [src/plugins/physics/runtime/CharacterController.ts:91](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/CharacterController.ts#L91)

Move by `motion` (world units), sliding along walls, climbing slopes and steps, and stopping at
obstacles. The node moves at once. Returns which sides it touched; `onControllerColliderHit`
runs on the node's behaviors for each collider it hit. Before 3D physics has created the
controller (its first fixed step), the node moves unobstructed. A disabled controller (or one on an inactive node)
doesn't move, with one warning (ADR 0631).

#### Parameters

##### motion

[`Vec3Like`](API-Interface-Vec3Like)

#### Returns

[`CollisionFlags`](API-Interface-CollisionFlags)

***

### simpleMove()

```ts
simpleMove(speed): boolean;
```

Defined in: [src/plugins/physics/runtime/CharacterController.ts:112](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/CharacterController.ts#L112)

Walk at `speed` (units per second, its vertical part ignored) for this frame, falling with the
World's gravity when not grounded. Returns `isGrounded`.

#### Parameters

##### speed

[`Vec3Like`](API-Interface-Vec3Like)

#### Returns

`boolean`
