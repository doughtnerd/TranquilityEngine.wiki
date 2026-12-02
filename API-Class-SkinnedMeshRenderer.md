# Class: SkinnedMeshRenderer

Defined in: [src/plugins/animation/runtime/components/SkinnedMeshRenderer.ts:16](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/components/SkinnedMeshRenderer.ts#L16)

Base class for everything attached to a node: built-in engine components and user
GameBehaviors (ADR 0007, 0009). Instances are created by the engine
(`node.addBehavior(Type)` or scene loading), never with `new` by game code.

## Extends

- [`Component`](API-Class-Component)

## Implements

- `LodMember`

## Constructors

### Constructor

```ts
new SkinnedMeshRenderer(): SkinnedMeshRenderer;
```

#### Returns

`SkinnedMeshRenderer`

#### Inherited from

[`Component`](API-Class-Component).[`constructor`](API-Class-Component#constructor)

## Properties

### boundsCenter

```ts
boundsCenter: Vector3;
```

Defined in: [src/plugins/animation/runtime/components/SkinnedMeshRenderer.ts:34](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/components/SkinnedMeshRenderer.ts#L34)

With `boundsMode: "fixed"`: the bounds' centre, relative to the node.

***

### boundsMode

```ts
boundsMode: SkinnedBoundsMode = "bones";
```

Defined in: [src/plugins/animation/runtime/components/SkinnedMeshRenderer.ts:31](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/components/SkinnedMeshRenderer.ts#L31)

How culling bounds are found: from the animated bones each frame, or the fixed box below.

***

### boundsSize

```ts
boundsSize: Vector3;
```

Defined in: [src/plugins/animation/runtime/components/SkinnedMeshRenderer.ts:37](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/components/SkinnedMeshRenderer.ts#L37)

With `boundsMode: "fixed"`: the bounds' size.

***

### castShadows

```ts
castShadows: boolean = true;
```

Defined in: [src/plugins/animation/runtime/components/SkinnedMeshRenderer.ts:43](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/components/SkinnedMeshRenderer.ts#L43)

Cast shadows from Lights with `castShadows` on.

#### Implementation of

`LodMember.castShadows`

***

### material

```ts
material: string = "";
```

Defined in: [src/plugins/animation/runtime/components/SkinnedMeshRenderer.ts:22](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/components/SkinnedMeshRenderer.ts#L22)

A material asset for the whole mesh. Empty: the model's own materials.

***

### materials

```ts
materials: string[] = [];
```

Defined in: [src/plugins/animation/runtime/components/SkinnedMeshRenderer.ts:25](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/components/SkinnedMeshRenderer.ts#L25)

A material asset per material slot, drawn in place of `material` for that slot (as `MeshRenderer.materials`, ADR 0089).

***

### mesh

```ts
mesh: string = "";
```

Defined in: [src/plugins/animation/runtime/components/SkinnedMeshRenderer.ts:19](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/components/SkinnedMeshRenderer.ts#L19)

The skinned mesh (`asset:hero.glb#Body`).

***

### morphWeights

```ts
morphWeights: number[] = [];
```

Defined in: [src/plugins/animation/runtime/components/SkinnedMeshRenderer.ts:40](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/components/SkinnedMeshRenderer.ts#L40)

Morph target weights, in the mesh's morph target order (0–1 each). Animated by `morph` tracks.

***

### occlusion

```ts
occlusion: OcclusionRole = "auto";
```

Defined in: [src/plugins/animation/runtime/components/SkinnedMeshRenderer.ts:56](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/components/SkinnedMeshRenderer.ts#L56)

Its part in occlusion culling (ADR 0543 §3). A skinned mesh is an occludee only: it is hidden when something covers
it and never hides anything, whatever this says; "none" always draws it.

#### Implementation of

`LodMember.occlusion`

***

### receiveShadows

```ts
receiveShadows: boolean = true;
```

Defined in: [src/plugins/animation/runtime/components/SkinnedMeshRenderer.ts:46](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/components/SkinnedMeshRenderer.ts#L46)

Show shadows cast onto it.

***

### skeleton

```ts
skeleton: GameObject | null = null;
```

Defined in: [src/plugins/animation/runtime/components/SkinnedMeshRenderer.ts:28](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/animation/runtime/components/SkinnedMeshRenderer.ts#L28)

The node with the `Skeleton` that deforms the mesh. Null: the nearest ancestor with one.

## Accessors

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

#### Implementation of

`LodMember.gameObject`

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

#### Implementation of

`LodMember.isActiveAndEnabled`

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
