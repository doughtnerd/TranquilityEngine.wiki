# Class: CapsuleCollider

Defined in: [src/plugins/physics/runtime/Collider.ts:71](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Collider.ts#L71)

A capsule along one of the node's axes: `height` is its full length, end caps included (as in
Unity), never less than its diameter. The radius is scaled by the larger of the other two axes.

## Extends

- [`Collider`](API-Class-Collider)

## Constructors

### Constructor

```ts
new CapsuleCollider(): CapsuleCollider;
```

#### Returns

`CapsuleCollider`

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

### direction

```ts
direction: CapsuleDirection = "y";
```

Defined in: [src/plugins/physics/runtime/Collider.ts:74](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Collider.ts#L74)

***

### height

```ts
height: number = 2;
```

Defined in: [src/plugins/physics/runtime/Collider.ts:73](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Collider.ts#L73)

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

### material

```ts
material: PhysicsMaterial;
```

Defined in: [src/plugins/physics/runtime/Collider.ts:24](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Collider.ts#L24)

#### Inherited from

[`Collider`](API-Class-Collider).[`material`](API-Class-Collider#material)

***

### radius

```ts
radius: number = 0.5;
```

Defined in: [src/plugins/physics/runtime/Collider.ts:72](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Collider.ts#L72)

## Accessors

### attachedRigidbody

#### Get Signature

```ts
get attachedRigidbody(): RigidBody | null;
```

Defined in: [src/plugins/physics/runtime/Collider.ts:29](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/physics/runtime/Collider.ts#L29)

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

[`Collider`](API-Class-Collider).[`enabled`](API-Class-Collider#enabled)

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

[`Collider`](API-Class-Collider).[`gameObject`](API-Class-Collider#gameobject)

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

[`Collider`](API-Class-Collider).[`isActiveAndEnabled`](API-Class-Collider#isactiveandenabled)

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

[`Collider`](API-Class-Collider).[`node`](API-Class-Collider#node)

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

[`Collider`](API-Class-Collider).[`owner`](API-Class-Collider#owner)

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

[`Collider`](API-Class-Collider).[`time`](API-Class-Collider#time)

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

[`Collider`](API-Class-Collider).[`transform`](API-Class-Collider#transform)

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

[`Collider`](API-Class-Collider).[`world`](API-Class-Collider#world)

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

[`Collider`](API-Class-Collider).[`instantiate`](API-Class-Collider#instantiate)
