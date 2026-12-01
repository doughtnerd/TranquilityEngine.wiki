# Class: GameObject

Defined in: [src/engine/core/GameObject.ts:30](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/GameObject.ts#L30)

A node in the scene graph (ADR 0008). A lightweight handle to an internal entity; game code
never sees the entity id. Handles become invalid once the node is destroyed (at the end of
the frame `destroy` was called in).

## Accessors

### active

#### Get Signature

```ts
get active(): boolean;
```

Defined in: [src/engine/core/GameObject.ts:108](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/GameObject.ts#L108)

The node's own active flag.

##### Returns

`boolean`

***

### activeInHierarchy

#### Get Signature

```ts
get activeInHierarchy(): boolean;
```

Defined in: [src/engine/core/GameObject.ts:112](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/GameObject.ts#L112)

Active only if this node and all its ancestors are active.

##### Returns

`boolean`

***

### children

#### Get Signature

```ts
get children(): GameObject[];
```

Defined in: [src/engine/core/GameObject.ts:141](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/GameObject.ts#L141)

##### Returns

`GameObject`[]

***

### id

#### Get Signature

```ts
get id(): string;
```

Defined in: [src/engine/core/GameObject.ts:98](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/GameObject.ts#L98)

Stable id from scene data (empty for nodes created at runtime).

##### Returns

`string`

***

### isComponentNode

#### Get Signature

```ts
get isComponentNode(): boolean;
```

Defined in: [src/engine/core/GameObject.ts:115](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/GameObject.ts#L115)

True for component nodes: child nodes that host components on behalf of their parent (ADR 0009).

##### Returns

`boolean`

***

### isSceneNode

#### Get Signature

```ts
get isSceneNode(): boolean;
```

Defined in: [src/engine/core/GameObject.ts:117](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/GameObject.ts#L117)

##### Returns

`boolean`

***

### isValid

#### Get Signature

```ts
get isValid(): boolean;
```

Defined in: [src/engine/core/GameObject.ts:89](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/GameObject.ts#L89)

False once the node has been destroyed.

##### Returns

`boolean`

***

### name

#### Get Signature

```ts
get name(): string;
```

Defined in: [src/engine/core/GameObject.ts:100](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/GameObject.ts#L100)

##### Returns

`string`

#### Set Signature

```ts
set name(value): void;
```

Defined in: [src/engine/core/GameObject.ts:101](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/GameObject.ts#L101)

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

Defined in: [src/engine/core/GameObject.ts:135](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/GameObject.ts#L135)

##### Returns

`GameObject` \| `null`

***

### scene

#### Get Signature

```ts
get scene(): GameObject | null;
```

Defined in: [src/engine/core/GameObject.ts:120](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/GameObject.ts#L120)

The nearest ancestor scene node, or null for persistent nodes and the root (ADR 0016).

##### Returns

`GameObject` \| `null`

***

### tags

#### Get Signature

```ts
get tags(): string[];
```

Defined in: [src/engine/core/GameObject.ts:103](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/GameObject.ts#L103)

##### Returns

`string`[]

#### Set Signature

```ts
set tags(value): void;
```

Defined in: [src/engine/core/GameObject.ts:104](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/GameObject.ts#L104)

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

Defined in: [src/engine/core/GameObject.ts:130](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/GameObject.ts#L130)

##### Returns

[`Transform`](API-Class-Transform) \| `null`

## Methods

### addBehavior()

```ts
addBehavior<T>(type, init?): T;
```

Defined in: [src/engine/core/GameObject.ts:176](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/GameObject.ts#L176)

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

Defined in: [src/engine/core/GameObject.ts:188](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/GameObject.ts#L188)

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

Defined in: [src/engine/core/GameObject.ts:252](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/GameObject.ts#L252)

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

Defined in: [src/engine/core/GameObject.ts:260](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/GameObject.ts#L260)

#### Type Parameters

##### S

`S` *extends* [`Schema`](API-Type-Schema)

#### Parameters

##### def

[`DataComponentDef`](API-Interface-DataComponentDef)\<`S`\>

##### init?

`Partial`\<`Record`\<keyof `S`, `number` \| `boolean`\>\>

#### Returns

[`DataView`](API-Type-DataView)\<`S`\>

***

### find()

```ts
find(path): GameObject | null;
```

Defined in: [src/engine/core/GameObject.ts:157](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/GameObject.ts#L157)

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

Defined in: [src/engine/core/GameObject.ts:199](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/GameObject.ts#L199)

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

Defined in: [src/engine/core/GameObject.ts:224](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/GameObject.ts#L224)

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

Defined in: [src/engine/core/GameObject.ts:212](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/GameObject.ts#L212)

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

Defined in: [src/engine/core/GameObject.ts:237](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/GameObject.ts#L237)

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

Defined in: [src/engine/core/GameObject.ts:206](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/GameObject.ts#L206)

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

Defined in: [src/engine/core/GameObject.ts:253](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/GameObject.ts#L253)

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

Defined in: [src/engine/core/GameObject.ts:255](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/GameObject.ts#L255)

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

Defined in: [src/engine/core/GameObject.ts:256](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/GameObject.ts#L256)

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

Defined in: [src/engine/core/GameObject.ts:254](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/GameObject.ts#L254)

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

Defined in: [src/engine/core/GameObject.ts:267](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/GameObject.ts#L267)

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

Defined in: [src/engine/core/GameObject.ts:273](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/GameObject.ts#L273)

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

Defined in: [src/engine/core/GameObject.ts:105](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/GameObject.ts#L105)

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

Defined in: [src/engine/core/GameObject.ts:246](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/GameObject.ts#L246)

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

Defined in: [src/engine/core/GameObject.ts:278](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/GameObject.ts#L278)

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

Defined in: [src/engine/core/GameObject.ts:109](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/GameObject.ts#L109)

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

Defined in: [src/engine/core/GameObject.ts:150](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/GameObject.ts#L150)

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

Defined in: [src/engine/core/GameObject.ts:283](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/GameObject.ts#L283)

#### Returns

`string`

***

### create()

```ts
static create(name?, options?): GameObject;
```

Defined in: [src/engine/core/GameObject.ts:44](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/GameObject.ts#L44)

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

Defined in: [src/engine/core/GameObject.ts:61](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/GameObject.ts#L61)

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

Defined in: [src/engine/core/GameObject.ts:77](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/GameObject.ts#L77)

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

Defined in: [src/engine/core/GameObject.ts:82](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/GameObject.ts#L82)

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

Defined in: [src/engine/core/GameObject.ts:56](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/GameObject.ts#L56)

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

Defined in: [src/engine/core/GameObject.ts:71](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/GameObject.ts#L71)

Move a node directly under the World root so it survives scene loads (ADR 0016). Throws for a scene node (a loaded
scene or a sub-scene, ADR 0630): under the root a scene node is a loaded scene, which the next replacing load
destroys; make the nodes inside it persistent, or list the scene as an autoload.

#### Parameters

##### node

`GameObject`

#### Returns

`void`
