# Class: NavChunk

Defined in: [src/plugins/navigation/runtime/components.ts:79](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/navigation/runtime/components.ts#L79)

A scene's navigation chunk: its bake, loaded while the chunk node exists.

## Extends

- [`Component`](API-Class-Component)

## Constructors

### Constructor

```ts
new NavChunk(): NavChunk;
```

#### Returns

`NavChunk`

#### Inherited from

[`Component`](API-Class-Component).[`constructor`](API-Class-Component#constructor)

## Properties

### bake

```ts
bake: string = "";
```

Defined in: [src/plugins/navigation/runtime/components.ts:81](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/navigation/runtime/components.ts#L81)

The baked `<scene>.nav.bin`, written by the editor's Bake.

***

### center

```ts
center: Vector3;
```

Defined in: [src/plugins/navigation/runtime/components.ts:84](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/navigation/runtime/components.ts#L84)

***

### collect

```ts
collect: string = "both";
```

Defined in: [src/plugins/navigation/runtime/components.ts:87](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/navigation/runtime/components.ts#L87)

What the bake collects: render meshes, colliders, both or nothing (only NavSurface / NavObstacle nodes).

***

### maxOverlayDepth

```ts
maxOverlayDepth: number = 2;
```

Defined in: [src/plugins/navigation/runtime/components.ts:93](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/navigation/runtime/components.ts#L93)

***

### minOverlayDepth

```ts
minOverlayDepth: number = 1;
```

Defined in: [src/plugins/navigation/runtime/components.ts:92](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/navigation/runtime/components.ts#L92)

***

### scope

```ts
scope: string = "scene";
```

Defined in: [src/plugins/navigation/runtime/components.ts:89](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/navigation/runtime/components.ts#L89)

Collect from the chunk node's children or the whole scene.

***

### size

```ts
size: Vector3;
```

Defined in: [src/plugins/navigation/runtime/components.ts:85](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/navigation/runtime/components.ts#L85)

***

### skipAgents

```ts
skipAgents: string[] = [];
```

Defined in: [src/plugins/navigation/runtime/components.ts:91](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/navigation/runtime/components.ts#L91)

Agent type ids that get nothing in this chunk.

***

### useChunkBounds

```ts
useChunkBounds: boolean = false;
```

Defined in: [src/plugins/navigation/runtime/components.ts:83](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/navigation/runtime/components.ts#L83)

Bake only inside the box `center` / `size` (world space).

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

#### Inherited from

[`Component`](API-Class-Component).[`isActiveAndEnabled`](API-Class-Component#isactiveandenabled)

***

### isLoaded

#### Get Signature

```ts
get isLoaded(): boolean;
```

Defined in: [src/plugins/navigation/runtime/components.ts:98](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/navigation/runtime/components.ts#L98)

True once the chunk's bake is loaded into the World's navigation.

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
