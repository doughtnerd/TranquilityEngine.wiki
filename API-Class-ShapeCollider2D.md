# Class: ShapeCollider2D

Defined in: [src/plugins/physics/runtime/ShapeCollider2D.ts:21](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/ShapeCollider2D.ts#L21)

Collision built from the 2D shapes another Component on the same node offers (ADR 0105, 0136, 0439): any
`CollisionShapeSource2D`, such as a Tilemap (each tile's collision from its tileset: `"full"`,
`"oneWay"` or a polygon; layers with `collision: false` skipped). Whole-cell shapes merge into a few
rectangles (`"rectangles"`, solid, the default) or into outlines around each solid region
(`"outline"`, hollow: only the edges collide); seams between merged parts don't snag sliding bodies.
One-way shapes let bodies pass up through them and land on top; `oneWay` makes every shape one-way.
With no shape source on the node it builds nothing. Without a RigidBody2D on the node or an ancestor the
colliders are static. Until ADR 0439 it was `TilemapCollider2D` (`engine.TilemapCollider2D`, read as this).

## Extends

- [`Collider2D`](API-Class-Collider2D)

## Constructors

### Constructor

```ts
new ShapeCollider2D(): ShapeCollider2D;
```

#### Returns

`ShapeCollider2D`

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

### mode

```ts
mode: ShapeMerge2D = "rectangles";
```

Defined in: [src/plugins/physics/runtime/ShapeCollider2D.ts:22](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/ShapeCollider2D.ts#L22)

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

### source

#### Get Signature

```ts
get source(): Component & CollisionShapeSource2D | null;
```

Defined in: [src/plugins/physics/runtime/ShapeCollider2D.ts:27](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/ShapeCollider2D.ts#L27)

The Component whose shapes collide: the first on this node that offers 2D collision shapes (a Tilemap, say), or null.

##### Returns

[`Component`](API-Class-Component) & `CollisionShapeSource2D` \| `null`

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
