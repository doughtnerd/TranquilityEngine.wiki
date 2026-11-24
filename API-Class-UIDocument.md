# Class: UIDocument

Defined in: [src/engine/ui/UIDocument.ts:401](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/UIDocument.ts#L401)

Builds a UI document (`*.ui.xml`, ADR 0077) as this node's children. Scripts reach its elements with
`query`/`queryAll`, fill `{name}` bindings through `data`, and repeat a `<Template>` with `list()`.

## Extends

- [`Component`](API-Class-Component)

## Constructors

### Constructor

```ts
new UIDocument(): UIDocument;
```

#### Returns

`UIDocument`

#### Inherited from

[`Component`](API-Class-Component).[`constructor`](API-Class-Component#constructor)

## Properties

### data

```ts
data: Record<string, unknown> = {};
```

Defined in: [src/engine/ui/UIDocument.ts:406](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/UIDocument.ts#L406)

Values for `{name}` bindings, checked each frame: `ui.data.score += 10` updates the text.

***

### document

```ts
document: string = "";
```

Defined in: [src/engine/ui/UIDocument.ts:403](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/UIDocument.ts#L403)

The markup file (`asset:ui/menu.ui.xml`).

## Accessors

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

[`Component`](API-Class-Component).[`enabled`](API-Class-Component#enabled)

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

[`Component`](API-Class-Component).[`gameObject`](API-Class-Component#gameobject)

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

[`Component`](API-Class-Component).[`isActiveAndEnabled`](API-Class-Component#isactiveandenabled)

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

[`Component`](API-Class-Component).[`node`](API-Class-Component#node)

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

[`Component`](API-Class-Component).[`owner`](API-Class-Component#owner)

***

### problems

#### Get Signature

```ts
get problems(): readonly SourceProblem[];
```

Defined in: [src/engine/ui/UIDocument.ts:437](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/UIDocument.ts#L437)

Problems found in the markup and stylesheets at the last build (each is also logged once).

##### Returns

readonly `SourceProblem`[]

***

### ready

#### Get Signature

```ts
get ready(): Promise<void>;
```

Defined in: [src/engine/ui/UIDocument.ts:426](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/UIDocument.ts#L426)

Resolves once the document has been built (at once if it already is).

##### Returns

`Promise`\<`void`\>

***

### root

#### Get Signature

```ts
get root(): UIDocumentElement | null;
```

Defined in: [src/engine/ui/UIDocument.ts:432](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/UIDocument.ts#L432)

The document's root element, or null before it's built (or when it has none).

##### Returns

[`UIDocumentElement`](API-Class-UIDocumentElement) \| `null`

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

[`Component`](API-Class-Component).[`time`](API-Class-Component#time)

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

[`Component`](API-Class-Component).[`transform`](API-Class-Component#transform)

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

[`Component`](API-Class-Component).[`world`](API-Class-Component#world)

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

[`Component`](API-Class-Component).[`instantiate`](API-Class-Component#instantiate)

***

### list()

```ts
list<T>(
   selector, 
   items, 
   setup?, 
   options?
): UIDocumentElement[];
```

Defined in: [src/engine/ui/UIDocument.ts:457](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/UIDocument.ts#L457)

One row per item, made from the `<Template>` of the element `selector` matches, inside it after its
own children. `{field}` in a row reads the item's fields (then `data`). `setup(row, item)` runs once
per new row: add row handlers there. Calling it again reuses rows by `key` (default: index),
makes rows for new items and removes the rest. Returns the rows, in item order.

#### Type Parameters

##### T

`T`

#### Parameters

##### selector

`string`

##### items

readonly `T`[]

##### setup?

(`row`, `item`) => `void`

##### options?

[`UIListOptions`](API-Interface-UIListOptions)\<`T`\> = `{}`

#### Returns

[`UIDocumentElement`](API-Class-UIDocumentElement)[]

***

### query()

```ts
query(selector): UIDocumentElement | null;
```

Defined in: [src/engine/ui/UIDocument.ts:442](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/UIDocument.ts#L442)

The first element a selector matches (the root included), or null.

#### Parameters

##### selector

`string`

#### Returns

[`UIDocumentElement`](API-Class-UIDocumentElement) \| `null`

***

### queryAll()

```ts
queryAll(selector): UIDocumentElement[];
```

Defined in: [src/engine/ui/UIDocument.ts:447](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/UIDocument.ts#L447)

Every element a selector matches, in document order.

#### Parameters

##### selector

`string`

#### Returns

[`UIDocumentElement`](API-Class-UIDocumentElement)[]

***

### reload()

```ts
reload(): void;
```

Defined in: [src/engine/ui/UIDocument.ts:568](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/UIDocument.ts#L568)

Rebuild from the files now (the engine does this by itself when one of them changes).

#### Returns

`void`
