# Class: PolygonCollider2D

Defined in: [src/plugins/physics/runtime/Collider2D.ts:81](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Collider2D.ts#L81)

A polygon collider (ADR 0039): the outline through `points`, in order, closed back to the first.
Points are in local units, scaled, rotated and offset (`center`) with the node like the other
colliders. Either winding works. A concave polygon is split into convex parts; one that crosses
itself collides along its outline only.

## Extends

- [`Collider2D`](API-Class-Collider2D)

## Constructors

### Constructor

```ts
new PolygonCollider2D(): PolygonCollider2D;
```

#### Returns

`PolygonCollider2D`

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

### fromSprite

```ts
fromSprite: boolean = false;
```

Defined in: [src/plugins/physics/runtime/Collider2D.ts:95](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Collider2D.ts#L95)

Collide along the node's SpriteRenderer outline instead of `points` (ADR 0415): its slice's traced outline (the
Sprite Editor's, ADR 0414; the largest loop when it has several), else its rectangle. It follows the sprite, its
size and flips. Without a SpriteRenderer, `points`. A whole-texture sprite needs its texture's size, so a World
without a renderer (a server) collides along its unit quad; a slice needs only its rect.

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

### material

```ts
material: PhysicsMaterial;
```

Defined in: [src/plugins/physics/runtime/Collider2D.ts:26](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Collider2D.ts#L26)

#### Inherited from

[`Collider2D`](API-Class-Collider2D).[`material`](API-Class-Collider2D#material)

***

### oneWay

```ts
oneWay: boolean = false;
```

Defined in: [src/plugins/physics/runtime/Collider2D.ts:32](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Collider2D.ts#L32)

Collide only with bodies coming down onto it from above, along the node's +Y (turned and mirrored with the node):
bodies and character controllers pass up through it and land on top (ADR 0439). Triggers ignore it. On a
ShapeCollider2D every shape it builds is one-way. A backend without one-way platforms keeps it solid.

#### Inherited from

[`Collider2D`](API-Class-Collider2D).[`oneWay`](API-Class-Collider2D#oneway)

***

### points

```ts
points: ColliderPoint2D[];
```

Defined in: [src/plugins/physics/runtime/Collider2D.ts:83](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Collider2D.ts#L83)

The outline's vertices, at least 3. Changes (even in place) rebuild the shape on the next physics step.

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

#### Inherited from

[`Collider2D`](API-Class-Collider2D).[`attachedRigidbody`](API-Class-Collider2D#attachedrigidbody)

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

[`Collider2D`](API-Class-Collider2D).[`enabled`](API-Class-Collider2D#enabled)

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

[`Collider2D`](API-Class-Collider2D).[`gameObject`](API-Class-Collider2D#gameobject)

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

[`Collider2D`](API-Class-Collider2D).[`isActiveAndEnabled`](API-Class-Collider2D#isactiveandenabled)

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

[`Collider2D`](API-Class-Collider2D).[`node`](API-Class-Collider2D#node)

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

[`Collider2D`](API-Class-Collider2D).[`owner`](API-Class-Collider2D#owner)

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

[`Collider2D`](API-Class-Collider2D).[`time`](API-Class-Collider2D#time)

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

[`Collider2D`](API-Class-Collider2D).[`transform`](API-Class-Collider2D#transform)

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

[`Collider2D`](API-Class-Collider2D).[`world`](API-Class-Collider2D#world)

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

[`Collider2D`](API-Class-Collider2D).[`instantiate`](API-Class-Collider2D#instantiate)
