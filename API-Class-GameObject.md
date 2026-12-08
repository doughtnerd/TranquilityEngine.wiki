# Class: GameObject

Defined in: [src/engine/core/GameObject.ts:31](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/GameObject.ts#L31)

A node in the scene graph (ADR 0008). A lightweight handle to an internal entity; game code
never sees the entity id. Handles become invalid once the node is destroyed (at the end of
the frame `destroy` was called in).

## Accessors

### active

#### Get Signature

```ts
get active(): boolean;
```

Defined in: [src/engine/core/GameObject.ts:121](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/GameObject.ts#L121)

The node's own active flag.

##### Returns

`boolean`

***

### activeInHierarchy

#### Get Signature

```ts
get activeInHierarchy(): boolean;
```

Defined in: [src/engine/core/GameObject.ts:125](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/GameObject.ts#L125)

Active only if this node and all its ancestors are active.

##### Returns

`boolean`

***

### children

#### Get Signature

```ts
get children(): GameObject[];
```

Defined in: [src/engine/core/GameObject.ts:154](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/GameObject.ts#L154)

##### Returns

`GameObject`[]

***

### id

#### Get Signature

```ts
get id(): string;
```

Defined in: [src/engine/core/GameObject.ts:99](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/GameObject.ts#L99)

Stable id from scene data (empty for nodes created at runtime).

##### Returns

`string`

***

### isComponentNode

#### Get Signature

```ts
get isComponentNode(): boolean;
```

Defined in: [src/engine/core/GameObject.ts:128](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/GameObject.ts#L128)

True for component nodes: child nodes that host components on behalf of their parent (ADR 0009).

##### Returns

`boolean`

***

### isSceneNode

#### Get Signature

```ts
get isSceneNode(): boolean;
```

Defined in: [src/engine/core/GameObject.ts:130](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/GameObject.ts#L130)

##### Returns

`boolean`

***

### isValid

#### Get Signature

```ts
get isValid(): boolean;
```

Defined in: [src/engine/core/GameObject.ts:90](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/GameObject.ts#L90)

False once the node has been destroyed.

##### Returns

`boolean`

***

### layer

#### Get Signature

```ts
get layer(): number;
```

Defined in: [src/engine/core/GameObject.ts:113](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/GameObject.ts#L113)

The node's layer (ADR 0696, Unity's `GameObject.layer`): a number from 0 (Default) to 30, named in the project's
layer table (`LayerMask.layerToName`). Cameras and lights draw and light it only when their `cullingMask` has its
bit. Children don't inherit it. Setting anything else throws a RangeError.

##### Returns

`number`

#### Set Signature

```ts
set layer(value): void;
```

Defined in: [src/engine/core/GameObject.ts:114](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/GameObject.ts#L114)

##### Parameters

###### value

`number`

##### Returns

`void`

***

### name

#### Get Signature

```ts
get name(): string;
```

Defined in: [src/engine/core/GameObject.ts:101](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/GameObject.ts#L101)

##### Returns

`string`

#### Set Signature

```ts
set name(value): void;
```

Defined in: [src/engine/core/GameObject.ts:102](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/GameObject.ts#L102)

##### Parameters

###### value

`string`

##### Returns

`void`

***

### parent

#### Get Signature

```ts
get parent(): GameObject | null;
```

Defined in: [src/engine/core/GameObject.ts:148](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/GameObject.ts#L148)

##### Returns

`GameObject` \| `null`

***

### scene

#### Get Signature

```ts
get scene(): GameObject | null;
```

Defined in: [src/engine/core/GameObject.ts:133](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/GameObject.ts#L133)

The nearest ancestor scene node, or null for persistent nodes and the root (ADR 0016).

##### Returns

`GameObject` \| `null`

***

### tags

#### Get Signature

```ts
get tags(): string[];
```

Defined in: [src/engine/core/GameObject.ts:104](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/GameObject.ts#L104)

##### Returns

`string`[]

#### Set Signature

```ts
set tags(value): void;
```

Defined in: [src/engine/core/GameObject.ts:105](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/GameObject.ts#L105)

##### Parameters

###### value

`string`[]

##### Returns

`void`

***

### transform

#### Get Signature

```ts
get transform(): Transform | null;
```

Defined in: [src/engine/core/GameObject.ts:143](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/GameObject.ts#L143)

##### Returns

[`Transform`](API-Class-Transform) \| `null`

## Methods

### addBehavior()

```ts
addBehavior<T>(type, init?): T;
```

Defined in: [src/engine/core/GameObject.ts:189](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/GameObject.ts#L189)

Attach a component to this node. `init` values that are another World's nodes or components
throw (ADR 0032). A component registered for other Worlds (`@behavior(id, { worlds })`, ADR
0033) isn't attached: you get a detached instance that never runs and that `getBehavior`
doesn't find (see `_componentAllowedIn`). UI components (`UICanvas`, `UIPanel`, `UIText`,
`UIImage`, `UIButton`, `UIInputField`…) throw: only a `UIView` rendering its component makes them
(ADR 0421, amended by 0423).

#### Type Parameters

##### T

`T` *extends* [`Component`](API-Class-Component)

#### Parameters

##### type

`ConcreteComponentType`\<`T`\>

##### init?

`ComponentInit`\<`T`\>

#### Returns

`T`

***

### addChildBehavior()

```ts
addChildBehavior<T>(type, options?): T;
```

Defined in: [src/engine/core/GameObject.ts:201](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/GameObject.ts#L201)

Attach a component on a new component node under this node (ADR 0009). The component's
`owner` is this node; the component node has its own transform for offsets.

#### Type Parameters

##### T

`T` *extends* [`Component`](API-Class-Component)

#### Parameters

##### type

`ConcreteComponentType`\<`T`\>

##### options?

###### init?

`ComponentInit`\<`T`\>

###### name?

`string`

###### position?

[`Vec3Input`](API-Type-Vec3Input)

#### Returns

`T`

***

### addComponent()

```ts
addComponent<T>(type, init?): T;
```

Defined in: [src/engine/core/GameObject.ts:265](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/GameObject.ts#L265)

#### Type Parameters

##### T

`T` *extends* [`Component`](API-Class-Component)

#### Parameters

##### type

`ConcreteComponentType`\<`T`\>

##### init?

`ComponentInit`\<`T`\>

#### Returns

`T`

***

### addData()

```ts
addData<S>(def, init?): DataView<S>;
```

Defined in: [src/engine/core/GameObject.ts:273](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/GameObject.ts#L273)

#### Type Parameters

##### S

`S` *extends* [`Schema`](API-Type-Schema)

#### Parameters

##### def

[`DataComponentDef`](API-Interface-DataComponentDef)\<`S`\>

##### init?

[`DataInit`](API-Type-DataInit)\<`S`\>

#### Returns

[`DataView`](API-Type-DataView)\<`S`\>

***

### find()

```ts
find(path): GameObject | null;
```

Defined in: [src/engine/core/GameObject.ts:170](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/GameObject.ts#L170)

Find a descendant by slash-separated name path, e.g. `"Weapon/Muzzle"`.

#### Parameters

##### path

`string`

#### Returns

`GameObject` \| `null`

***

### getBehavior()

```ts
getBehavior<T>(type): T | null;
```

Defined in: [src/engine/core/GameObject.ts:212](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/GameObject.ts#L212)

First component of `type` attached directly to this node.

#### Type Parameters

##### T

`T` *extends* [`Component`](API-Class-Component)

#### Parameters

##### type

`ComponentType`\<`T`\>

#### Returns

`T` \| `null`

***

### getBehaviorInChildren()

```ts
getBehaviorInChildren<T>(type, includeInactive?): T | null;
```

Defined in: [src/engine/core/GameObject.ts:237](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/GameObject.ts#L237)

First component of `type` on this node or any descendant (depth-first).

#### Type Parameters

##### T

`T` *extends* [`Component`](API-Class-Component)

#### Parameters

##### type

`ComponentType`\<`T`\>

##### includeInactive?

`boolean` = `false`

#### Returns

`T` \| `null`

***

### getBehaviorInComponents()

```ts
getBehaviorInComponents<T>(type): T | null;
```

Defined in: [src/engine/core/GameObject.ts:225](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/GameObject.ts#L225)

Attached components plus those on this node's component-node children (ADR 0009).

#### Type Parameters

##### T

`T` *extends* [`Component`](API-Class-Component)

#### Parameters

##### type

`ComponentType`\<`T`\>

#### Returns

`T` \| `null`

***

### getBehaviorInParent()

```ts
getBehaviorInParent<T>(type): T | null;
```

Defined in: [src/engine/core/GameObject.ts:250](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/GameObject.ts#L250)

First component of `type` on this node or any ancestor.

#### Type Parameters

##### T

`T` *extends* [`Component`](API-Class-Component)

#### Parameters

##### type

`ComponentType`\<`T`\>

#### Returns

`T` \| `null`

***

### getBehaviors()

```ts
getBehaviors<T>(type): T[];
```

Defined in: [src/engine/core/GameObject.ts:219](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/GameObject.ts#L219)

All components of `type` attached directly to this node.

#### Type Parameters

##### T

`T` *extends* [`Component`](API-Class-Component)

#### Parameters

##### type

`ComponentType`\<`T`\>

#### Returns

`T`[]

***

### getComponent()

```ts
getComponent<T>(type): T | null;
```

Defined in: [src/engine/core/GameObject.ts:266](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/GameObject.ts#L266)

#### Type Parameters

##### T

`T` *extends* [`Component`](API-Class-Component)

#### Parameters

##### type

`ComponentType`\<`T`\>

#### Returns

`T` \| `null`

***

### getComponentInChildren()

```ts
getComponentInChildren<T>(type, includeInactive?): T | null;
```

Defined in: [src/engine/core/GameObject.ts:268](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/GameObject.ts#L268)

#### Type Parameters

##### T

`T` *extends* [`Component`](API-Class-Component)

#### Parameters

##### type

`ComponentType`\<`T`\>

##### includeInactive?

`boolean` = `false`

#### Returns

`T` \| `null`

***

### getComponentInParent()

```ts
getComponentInParent<T>(type): T | null;
```

Defined in: [src/engine/core/GameObject.ts:269](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/GameObject.ts#L269)

#### Type Parameters

##### T

`T` *extends* [`Component`](API-Class-Component)

#### Parameters

##### type

`ComponentType`\<`T`\>

#### Returns

`T` \| `null`

***

### getComponents()

```ts
getComponents<T>(type): T[];
```

Defined in: [src/engine/core/GameObject.ts:267](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/GameObject.ts#L267)

#### Type Parameters

##### T

`T` *extends* [`Component`](API-Class-Component)

#### Parameters

##### type

`ComponentType`\<`T`\>

#### Returns

`T`[]

***

### getData()

```ts
getData<S>(def): DataView<S> | null;
```

Defined in: [src/engine/core/GameObject.ts:280](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/GameObject.ts#L280)

#### Type Parameters

##### S

`S` *extends* [`Schema`](API-Type-Schema)

#### Parameters

##### def

[`DataComponentDef`](API-Interface-DataComponentDef)\<`S`\>

#### Returns

[`DataView`](API-Type-DataView)\<`S`\> \| `null`

***

### hasData()

```ts
hasData(def): boolean;
```

Defined in: [src/engine/core/GameObject.ts:286](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/GameObject.ts#L286)

#### Parameters

##### def

[`DataComponentDef`](API-Interface-DataComponentDef)

#### Returns

`boolean`

***

### hasTag()

```ts
hasTag(tag): boolean;
```

Defined in: [src/engine/core/GameObject.ts:106](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/GameObject.ts#L106)

#### Parameters

##### tag

`string`

#### Returns

`boolean`

***

### removeBehavior()

```ts
removeBehavior(component): void;
```

Defined in: [src/engine/core/GameObject.ts:259](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/GameObject.ts#L259)

Queue a component on this node for removal at the end of the frame.

#### Parameters

##### component

[`Component`](API-Class-Component)

#### Returns

`void`

***

### removeData()

```ts
removeData(def): void;
```

Defined in: [src/engine/core/GameObject.ts:291](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/GameObject.ts#L291)

#### Parameters

##### def

[`DataComponentDef`](API-Interface-DataComponentDef)

#### Returns

`void`

***

### setActive()

```ts
setActive(active): void;
```

Defined in: [src/engine/core/GameObject.ts:122](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/GameObject.ts#L122)

#### Parameters

##### active

`boolean`

#### Returns

`void`

***

### setParent()

```ts
setParent(parent, options?): boolean;
```

Defined in: [src/engine/core/GameObject.ts:163](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/GameObject.ts#L163)

Reparent. By default the world transform is kept. Returns false if it would create a cycle.
Throws for a parent in another World (ADR 0032).

#### Parameters

##### parent

`GameObject`

##### options?

###### keepWorldTransform?

`boolean`

#### Returns

`boolean`

***

### toString()

```ts
toString(): string;
```

Defined in: [src/engine/core/GameObject.ts:296](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/GameObject.ts#L296)

#### Returns

`string`

***

### create()

```ts
static create(name?, options?): GameObject;
```

Defined in: [src/engine/core/GameObject.ts:45](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/GameObject.ts#L45)

Create an empty node: in the `parent`'s World when one is given, else in the current World
(ADR 0032, 0034). Passing a parent is how code after an `await` stays in its own World.

#### Parameters

##### name?

`string` = `"GameObject"`

##### options?

###### parent?

`GameObject` \| `null`

###### transform?

`boolean`

#### Returns

`GameObject`

***

### destroy()

```ts
static destroy(target): void;
```

Defined in: [src/engine/core/GameObject.ts:62](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/GameObject.ts#L62)

Queue a node (with its subtree) or a component for destruction at the end of the frame.

#### Parameters

##### target

[`Component`](API-Class-Component) \| `GameObject`

#### Returns

`void`

***

### findObjectOfType()

```ts
static findObjectOfType<T>(type): T | null;
```

Defined in: [src/engine/core/GameObject.ts:78](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/GameObject.ts#L78)

First active component of `type` in the active world.

#### Type Parameters

##### T

`T` *extends* [`Component`](API-Class-Component)

#### Parameters

##### type

`ComponentType`\<`T`\>

#### Returns

`T` \| `null`

***

### findObjectsOfType()

```ts
static findObjectsOfType<T>(type): T[];
```

Defined in: [src/engine/core/GameObject.ts:83](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/GameObject.ts#L83)

All active components of `type` in the active world.

#### Type Parameters

##### T

`T` *extends* [`Component`](API-Class-Component)

#### Parameters

##### type

`ComponentType`\<`T`\>

#### Returns

`T`[]

***

### instantiate()

```ts
static instantiate(prefabPath, options?): GameObject;
```

Defined in: [src/engine/core/GameObject.ts:57](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/GameObject.ts#L57)

Instantiate a prefab file (a scene file with one root node, ADR 0013/0016) and return its
root: in the `parent`'s World when one is given, else in the current World (ADR 0032, 0034).
awake/onEnable run before this returns; start runs next frame. In a behavior,
`this.instantiate` always uses the behavior's own World.

#### Parameters

##### prefabPath

`string`

##### options?

[`InstantiateOptions`](API-Interface-InstantiateOptions) = `{}`

#### Returns

`GameObject`

***

### makePersistent()

```ts
static makePersistent(node): void;
```

Defined in: [src/engine/core/GameObject.ts:72](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/GameObject.ts#L72)

Move a node directly under the World root so it survives scene loads (ADR 0016). Throws for a scene node (a loaded
scene or a sub-scene, ADR 0630): under the root a scene node is a loaded scene, which the next replacing load
destroys; make the nodes inside it persistent, or list the scene as an autoload.

#### Parameters

##### node

`GameObject`

#### Returns

`void`
