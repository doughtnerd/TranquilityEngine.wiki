# Class: TerrainCollider

Defined in: [src/plugins/physics/runtime/Collider.ts:103](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Collider.ts#L103)

A heightfield collider (ADR 0689 §2): the shape of the heightfield source on its node (a Terrain), scaled with the
node. It collides like ground, with no thickness below the surface, and has no shape until its source has loaded.

## Extends

- [`Collider`](API-Class-Collider)

## Constructors

### Constructor

```ts
new TerrainCollider(): TerrainCollider;
```

#### Returns

`TerrainCollider`

#### Inherited from

[`Collider`](API-Class-Collider).[`constructor`](API-Class-Collider#constructor)

## Properties

### center

```ts
center: Vector3;
```

Defined in: [src/plugins/physics/runtime/Collider.ts:20](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Collider.ts#L20)

Offset from the node's origin, in local units.

#### Inherited from

[`Collider`](API-Class-Collider).[`center`](API-Class-Collider#center)

***

### isTrigger

```ts
isTrigger: boolean = false;
```

Defined in: [src/plugins/physics/runtime/Collider.ts:22](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Collider.ts#L22)

Triggers report overlaps (onTriggerEnter/Exit) but don't collide.

#### Inherited from

[`Collider`](API-Class-Collider).[`isTrigger`](API-Class-Collider#istrigger)

***

### layer

```ts
layer: string = "Default";
```

Defined in: [src/plugins/physics/runtime/Collider.ts:24](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Collider.ts#L24)

Collision layer name from project settings.

#### Inherited from

[`Collider`](API-Class-Collider).[`layer`](API-Class-Collider#layer)

***

### material

```ts
material: PhysicsMaterial;
```

Defined in: [src/plugins/physics/runtime/Collider.ts:25](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Collider.ts#L25)

#### Inherited from

[`Collider`](API-Class-Collider).[`material`](API-Class-Collider#material)

## Accessors

### attachedRigidbody

#### Get Signature

```ts
get attachedRigidbody(): RigidBody | null;
```

Defined in: [src/plugins/physics/runtime/Collider.ts:30](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Collider.ts#L30)

The body this collider is attached to: the nearest active RigidBody on this node or an ancestor.

##### Returns

[`RigidBody`](API-Class-RigidBody) \| `null`

#### Inherited from

[`Collider`](API-Class-Collider).[`attachedRigidbody`](API-Class-Collider#attachedrigidbody)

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

### source

#### Get Signature

```ts
get source(): HeightfieldSource3D | null;
```

Defined in: [src/plugins/physics/runtime/Collider.ts:105](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Collider.ts#L105)

The source it builds from: the first Component on its node that offers a heightfield, or null.

##### Returns

`HeightfieldSource3D` \| `null`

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
