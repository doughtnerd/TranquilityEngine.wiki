# Class: Replicated

Defined in: [src/engine/net/Replicated.ts:19](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/Replicated.ts#L19)

The settings of the `net.Replicated` component (its declared fields).

## Extends

- [`Component`](API-Class-Component)

## Implements

- [`ReplicatedSettings`](API-Interface-ReplicatedSettings)

## Constructors

### Constructor

```ts
new Replicated(): Replicated;
```

#### Returns

`Replicated`

#### Inherited from

[`Component`](API-Class-Component).[`constructor`](API-Class-Component#constructor)

## Properties

### group

```ts
group: string = "";
```

Defined in: [src/engine/net/Replicated.ts:34](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/Replicated.ts#L34)

Interest group (ADR 0121): sent only to connections in it (`Interest.join`). "": no group.

#### Implementation of

[`ReplicatedSettings`](API-Interface-ReplicatedSettings).[`group`](API-Interface-ReplicatedSettings#group)

***

### importance

```ts
importance: number = 1;
```

Defined in: [src/engine/net/Replicated.ts:25](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/Replicated.ts#L25)

Relative priority when a snapshot is full (1 = normal).

#### Implementation of

[`ReplicatedSettings`](API-Interface-ReplicatedSettings).[`importance`](API-Interface-ReplicatedSettings#importance)

***

### mode

```ts
mode: ReplicationMode = "interpolated";
```

Defined in: [src/engine/net/Replicated.ts:21](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/Replicated.ts#L21)

`"interpolated"` (default) or `"predicted"` (the owning client predicts it, T13).

#### Implementation of

[`ReplicatedSettings`](API-Interface-ReplicatedSettings).[`mode`](API-Interface-ReplicatedSettings#mode)

***

### ownerId

```ts
ownerId: number = 0;
```

Defined in: [src/engine/net/Replicated.ts:23](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/Replicated.ts#L23)

The owning connection's id (`Connection.id`); 0: the server owns it. (Not `owner`: that's every component's owning node.)

#### Implementation of

[`ReplicatedSettings`](API-Interface-ReplicatedSettings).[`ownerId`](API-Interface-ReplicatedSettings#ownerid)

***

### relevantDistance

```ts
relevantDistance: number = 0;
```

Defined in: [src/engine/net/Replicated.ts:32](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/Replicated.ts#L32)

Interest management (ADR 0121): sent only to connections with a viewpoint within this many
world units (`Interest.setViewer`, else the ghosts they own). 0: any distance.

#### Implementation of

[`ReplicatedSettings`](API-Interface-ReplicatedSettings).[`relevantDistance`](API-Interface-ReplicatedSettings#relevantdistance)

***

### replicateTransform

```ts
replicateTransform: boolean = true;
```

Defined in: [src/engine/net/Replicated.ts:27](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/Replicated.ts#L27)

Replicate the local position, rotation and scale (default true).

#### Implementation of

[`ReplicatedSettings`](API-Interface-ReplicatedSettings).[`replicateTransform`](API-Interface-ReplicatedSettings#replicatetransform)

## Accessors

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

[`Component`](API-Class-Component).[`enabled`](API-Class-Component#enabled)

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

[`Component`](API-Class-Component).[`gameObject`](API-Class-Component#gameobject)

***

### ghostId

#### Get Signature

```ts
get ghostId(): number;
```

Defined in: [src/engine/net/Replicated.ts:42](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/Replicated.ts#L42)

The ghost id the server gave this node (the same in every World), or 0 before it has one.

##### Returns

`number`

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

[`Component`](API-Class-Component).[`isActiveAndEnabled`](API-Class-Component#isactiveandenabled)

***

### isGhost

#### Get Signature

```ts
get isGhost(): boolean;
```

Defined in: [src/engine/net/Replicated.ts:47](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/Replicated.ts#L47)

True on a client World for nodes the server drives.

##### Returns

`boolean`

***

### isOwnedLocally

#### Get Signature

```ts
get isOwnedLocally(): boolean;
```

Defined in: [src/engine/net/Replicated.ts:56](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/Replicated.ts#L56)

True if this World owns the node: on a client, if `ownerId` is its connection's id; on a
server, if `ownerId` is 0; in a World that isn't networked, always. Inputs (T12) and prediction
(T13) act on locally owned nodes.

##### Returns

`boolean`

***

### isPredictedLocally

#### Get Signature

```ts
get isPredictedLocally(): boolean;
```

Defined in: [src/engine/net/Replicated.ts:61](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/Replicated.ts#L61)

True on the owning client of a `"predicted"` ghost: the node T13 predicts.

##### Returns

`boolean`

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

[`Component`](API-Class-Component).[`node`](API-Class-Component#node)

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

[`Component`](API-Class-Component).[`owner`](API-Class-Component#owner)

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

[`Component`](API-Class-Component).[`time`](API-Class-Component#time)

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

[`Component`](API-Class-Component).[`transform`](API-Class-Component#transform)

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

[`Component`](API-Class-Component).[`world`](API-Class-Component#world)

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

[`Component`](API-Class-Component).[`instantiate`](API-Class-Component#instantiate)

***

### isOwnedLocally()

```ts
static isOwnedLocally(node): boolean;
```

Defined in: [src/engine/net/Replicated.ts:66](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/Replicated.ts#L66)

Whether `node` has a `Replicated` component that's owned in its World (see `isOwnedLocally`).

#### Parameters

##### node

[`GameObject`](API-Class-GameObject)

#### Returns

`boolean`
