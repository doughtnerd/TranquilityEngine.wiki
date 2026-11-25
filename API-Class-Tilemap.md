# Class: Tilemap

Defined in: [src/plugins/tilemaps/runtime/Tilemap.ts:136](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/tilemaps/runtime/Tilemap.ts#L136)

Base class for everything attached to a node: built-in engine components and user
GameBehaviors (ADR 0007, 0009). Instances are created by the engine
(`node.addBehavior(Type)` or scene loading), never with `new` by game code.

## Extends

- [`Component`](API-Class-Component)

## Implements

- `CollisionShapeSource2D`

## Constructors

### Constructor

```ts
new Tilemap(): Tilemap;
```

#### Returns

`Tilemap`

#### Inherited from

[`Component`](API-Class-Component).[`constructor`](API-Class-Component#constructor)

## Properties

### cellSize

```ts
cellSize: Vector2;
```

Defined in: [src/plugins/tilemaps/runtime/Tilemap.ts:140](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/tilemaps/runtime/Tilemap.ts#L140)

One cell's width and height in local units.

***

### layers

```ts
layers: TilemapLayerData[];
```

Defined in: [src/plugins/tilemaps/runtime/Tilemap.ts:144](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/tilemaps/runtime/Tilemap.ts#L144)

The layers, back to front within the same sorting layer and order. Scene data; see `format.ts`.

***

### material

```ts
material: string = "";
```

Defined in: [src/plugins/tilemaps/runtime/Tilemap.ts:142](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/tilemaps/runtime/Tilemap.ts#L142)

A sprite material asset for every layer (ADR 0399: Sprite Lit or Sprite Unlit). Empty: Sprite Lit, lit by 2D lights when the World has any.

***

### tileset

```ts
tileset: string = "";
```

Defined in: [src/plugins/tilemaps/runtime/Tilemap.ts:138](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/tilemaps/runtime/Tilemap.ts#L138)

The tileset asset (`*.tileset.json`) the cells' tile ids refer to.

***

### variantSeed

```ts
variantSeed: number = 0;
```

Defined in: [src/plugins/tilemaps/runtime/Tilemap.ts:151](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/tilemaps/runtime/Tilemap.ts#L151)

Chooses among equally fitting variants (ADR 0400): auto-tiling's pick between terrain tiles that fit a cell alike,
and `fillRect`'s pick among several tiles, are a hash of the cell and this seed, so the same strokes always paint
the same map. Changing it affects later painting; `retileTerrain()` re-picks the terrain cells already painted.
The editor's Re-roll button does both. Shown under the Tilemap's fields rather than as one.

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

### layerCount

#### Get Signature

```ts
get layerCount(): number;
```

Defined in: [src/plugins/tilemaps/runtime/Tilemap.ts:312](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/tilemaps/runtime/Tilemap.ts#L312)

How many layers there are.

##### Returns

`number`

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

### tilesetAsset

#### Get Signature

```ts
get tilesetAsset(): Tileset | null;
```

Defined in: [src/plugins/tilemaps/runtime/Tilemap.ts:282](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/tilemaps/runtime/Tilemap.ts#L282)

The tileset asset, or null while it's missing.

##### Returns

`Tileset` \| `null`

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

### cellBounds()

```ts
cellBounds(layer?): 
  | {
  maxX: number;
  maxY: number;
  minX: number;
  minY: number;
}
  | null;
```

Defined in: [src/plugins/tilemaps/runtime/Tilemap.ts:487](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/tilemaps/runtime/Tilemap.ts#L487)

The smallest rectangle of cells holding every tile of a layer (or all layers), or null if empty.

#### Parameters

##### layer?

`string` \| `number`

#### Returns

  \| \{
  `maxX`: `number`;
  `maxY`: `number`;
  `minX`: `number`;
  `minY`: `number`;
\}
  \| `null`

***

### cellToLocal()

```ts
cellToLocal(x, y): Vector2;
```

Defined in: [src/plugins/tilemaps/runtime/Tilemap.ts:521](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/tilemaps/runtime/Tilemap.ts#L521)

A cell's centre in the node's local space.

#### Parameters

##### x

`number`

##### y

`number`

#### Returns

[`Vector2`](API-Class-Vector2)

***

### cellToWorld()

```ts
cellToWorld(x, y): Vector3;
```

Defined in: [src/plugins/tilemaps/runtime/Tilemap.ts:533](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/tilemaps/runtime/Tilemap.ts#L533)

A cell's centre in world space.

#### Parameters

##### x

`number`

##### y

`number`

#### Returns

[`Vector3`](API-Class-Vector3)

***

### clearAll()

```ts
clearAll(layer?): void;
```

Defined in: [src/plugins/tilemaps/runtime/Tilemap.ts:425](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/tilemaps/runtime/Tilemap.ts#L425)

Remove every tile from a layer (or every layer).

#### Parameters

##### layer?

`string` \| `number`

#### Returns

`void`

***

### clearTile()

```ts
clearTile(
   x, 
   y, 
   layer?
): boolean;
```

Defined in: [src/plugins/tilemaps/runtime/Tilemap.ts:368](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/tilemaps/runtime/Tilemap.ts#L368)

Empty a cell.

#### Parameters

##### x

`number`

##### y

`number`

##### layer?

`string` \| `number` = `0`

#### Returns

`boolean`

***

### fillRect()

```ts
fillRect(
   x, 
   y, 
   width, 
   height, 
   id, 
   layer?
): void;
```

Defined in: [src/plugins/tilemaps/runtime/Tilemap.ts:411](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/tilemaps/runtime/Tilemap.ts#L411)

Fill a rectangle of cells with tile `id` (0 clears). With several ids, each cell picks one by the tiles' weights,
the pick drawn from the cell and `variantSeed` (ADR 0400), so the same call fills the same way; change the seed
for another arrangement.

#### Parameters

##### x

`number`

##### y

`number`

##### width

`number`

##### height

`number`

##### id

`number` \| readonly `number`[]

##### layer?

`string` \| `number` = `0`

#### Returns

`void`

***

### getCell()

```ts
getCell(
   x, 
   y, 
   layer?
): number;
```

Defined in: [src/plugins/tilemaps/runtime/Tilemap.ts:339](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/tilemaps/runtime/Tilemap.ts#L339)

The cell's raw value: tile id plus flip flags (`FLIP_X`, `FLIP_Y`, `FLIP_DIAGONAL`).

#### Parameters

##### x

`number`

##### y

`number`

##### layer?

`string` \| `number` = `0`

#### Returns

`number`

***

### getTile()

```ts
getTile(
   x, 
   y, 
   layer?
): number;
```

Defined in: [src/plugins/tilemaps/runtime/Tilemap.ts:334](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/tilemaps/runtime/Tilemap.ts#L334)

The tile id at a cell (0 when empty or the layer doesn't exist).

#### Parameters

##### x

`number`

##### y

`number`

##### layer?

`string` \| `number` = `0`

#### Returns

`number`

***

### getTileData()

```ts
getTileData<T>(
   x, 
   y, 
   layer?
): T | undefined;
```

Defined in: [src/plugins/tilemaps/runtime/Tilemap.ts:353](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/tilemaps/runtime/Tilemap.ts#L353)

The custom data of the tile at a cell (from the tileset), or undefined.

#### Type Parameters

##### T

`T` = `Record`\<`string`, `unknown`\>

#### Parameters

##### x

`number`

##### y

`number`

##### layer?

`string` \| `number` = `0`

#### Returns

`T` \| `undefined`

***

### getTileDef()

```ts
getTileDef(
   x, 
   y, 
   layer?
): Readonly<TileDef> | undefined;
```

Defined in: [src/plugins/tilemaps/runtime/Tilemap.ts:347](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/tilemaps/runtime/Tilemap.ts#L347)

The tileset's definition of the tile at a cell.

#### Parameters

##### x

`number`

##### y

`number`

##### layer?

`string` \| `number` = `0`

#### Returns

`Readonly`\<[`TileDef`](API-Interface-TileDef)\> \| `undefined`

***

### hasTile()

```ts
hasTile(
   x, 
   y, 
   layer?
): boolean;
```

Defined in: [src/plugins/tilemaps/runtime/Tilemap.ts:358](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/tilemaps/runtime/Tilemap.ts#L358)

True if the cell has a tile.

#### Parameters

##### x

`number`

##### y

`number`

##### layer?

`string` \| `number` = `0`

#### Returns

`boolean`

***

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

### layerIndex()

```ts
layerIndex(name): number;
```

Defined in: [src/plugins/tilemaps/runtime/Tilemap.ts:317](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/tilemaps/runtime/Tilemap.ts#L317)

A layer's index by name, or -1.

#### Parameters

##### name

`string`

#### Returns

`number`

***

### localToCell()

```ts
localToCell(p): Vector2;
```

Defined in: [src/plugins/tilemaps/runtime/Tilemap.ts:516](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/tilemaps/runtime/Tilemap.ts#L516)

The cell holding a point in the node's local space.

#### Parameters

##### p

[`Vec2Like`](API-Interface-Vec2Like)

#### Returns

[`Vector2`](API-Class-Vector2)

***

### onTileChanged()

```ts
onTileChanged(listener): () => void;
```

Defined in: [src/plugins/tilemaps/runtime/Tilemap.ts:505](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/tilemaps/runtime/Tilemap.ts#L505)

Call `listener` for every changed cell (script edits); returns a function that stops it.

#### Parameters

##### listener

(`change`) => `void`

#### Returns

() => `void`

***

### paintTerrain()

```ts
paintTerrain(
   cells, 
   terrain, 
   layer?
): [number, number][];
```

Defined in: [src/plugins/tilemaps/runtime/Tilemap.ts:435](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/tilemaps/runtime/Tilemap.ts#L435)

Paint a terrain into cells and re-pick the terrain tiles around them to fit (auto-tiling), or
erase the terrain with `terrain` null. Returns the cells that changed.

#### Parameters

##### cells

readonly (readonly \[`number`, `number`\])[]

##### terrain

`string` \| `null`

##### layer?

`string` \| `number` = `0`

#### Returns

\[`number`, `number`\][]

***

### retileTerrain()

```ts
retileTerrain(layer?): [number, number][];
```

Defined in: [src/plugins/tilemaps/runtime/Tilemap.ts:447](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/tilemaps/runtime/Tilemap.ts#L447)

Re-pick every terrain cell of a layer (or every layer) for its neighbours, with `variantSeed` choosing among
equally fitting variants (ADR 0400): after changing the seed, to re-roll the variants, or after the tileset's
terrain tiles changed. Cells of tiles without a terrain are left alone. Returns the cells that changed (of every
layer re-tiled).

#### Parameters

##### layer?

`string` \| `number`

#### Returns

\[`number`, `number`\][]

***

### setCell()

```ts
setCell(
   x, 
   y, 
   value, 
   layer?
): boolean;
```

Defined in: [src/plugins/tilemaps/runtime/Tilemap.ts:374](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/tilemaps/runtime/Tilemap.ts#L374)

Set a cell's raw value (tile id plus flip flags). Returns whether the cell changed. Throws for a missing layer, a
coordinate that isn't a finite number, or a tile id the tileset doesn't have.

#### Parameters

##### x

`number`

##### y

`number`

##### value

`number`

##### layer?

`string` \| `number` = `0`

#### Returns

`boolean`

***

### setTile()

```ts
setTile(
   x, 
   y, 
   id, 
   layer?, 
   flags?
): boolean;
```

Defined in: [src/plugins/tilemaps/runtime/Tilemap.ts:363](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/tilemaps/runtime/Tilemap.ts#L363)

Put tile `id` (0 clears) in a cell, with optional flip flags. Returns whether the cell changed.

#### Parameters

##### x

`number`

##### y

`number`

##### id

`number`

##### layer?

`string` \| `number` = `0`

##### flags?

`number` = `0`

#### Returns

`boolean`

***

### tiles()

```ts
tiles(layer?): Generator<{
  flags: number;
  id: number;
  value: number;
  x: number;
  y: number;
}>;
```

Defined in: [src/plugins/tilemaps/runtime/Tilemap.ts:465](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/tilemaps/runtime/Tilemap.ts#L465)

Every non-empty cell of a layer (a cell whose tile the tileset no longer has reads as empty).

#### Parameters

##### layer?

`string` \| `number` = `0`

#### Returns

`Generator`\<\{
  `flags`: `number`;
  `id`: `number`;
  `value`: `number`;
  `x`: `number`;
  `y`: `number`;
\}\>

***

### toLayerData()

```ts
toLayerData(): TilemapLayerData[];
```

Defined in: [src/plugins/tilemaps/runtime/Tilemap.ts:210](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/tilemaps/runtime/Tilemap.ts#L210)

The layers' current cells as scene data (what the `layers` field would hold to reproduce them): each layer's
cells as its tile numbers, and its palette with the numbers its cells use (unused entries pruned).

#### Returns

[`TilemapLayerData`](API-Interface-TilemapLayerData)[]

***

### worldToCell()

```ts
worldToCell(p): Vector2;
```

Defined in: [src/plugins/tilemaps/runtime/Tilemap.ts:526](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/tilemaps/runtime/Tilemap.ts#L526)

The cell holding a world point.

#### Parameters

##### p

  \| [`Vec2Like`](API-Interface-Vec2Like)
  \| [`Vec3Like`](API-Interface-Vec3Like)

#### Returns

[`Vector2`](API-Class-Vector2)
