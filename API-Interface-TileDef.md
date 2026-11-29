# Interface: TileDef

Defined in: [src/plugins/tilemaps/runtime/tileset.ts:96](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/tilemaps/runtime/tileset.ts#L96)

## Properties

### anchor?

```ts
anchor?: [number, number];
```

Defined in: [src/plugins/tilemaps/runtime/tileset.ts:113](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/tilemaps/runtime/tileset.ts#L113)

Where the tile's sprite sits in its cell, `[x, y]` 0..1: the sprite's point lands on the same point of the cell (ADR 0119). Default: the tileset's, else `[0, 0]`.

***

### animation?

```ts
animation?: TileAnimation;
```

Defined in: [src/plugins/tilemaps/runtime/tileset.ts:117](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/tilemaps/runtime/tileset.ts#L117)

ADR 0437: frame animation.

***

### collision

```ts
collision: TileCollision;
```

Defined in: [src/plugins/tilemaps/runtime/tileset.ts:105](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/tilemaps/runtime/tileset.ts#L105)

***

### data?

```ts
data?: Record<string, unknown>;
```

Defined in: [src/plugins/tilemaps/runtime/tileset.ts:115](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/tilemaps/runtime/tileset.ts#L115)

Anything the game wants, read with `Tilemap.getTileData`.

***

### id

```ts
id: number;
```

Defined in: [src/plugins/tilemaps/runtime/tileset.ts:98](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/tilemaps/runtime/tileset.ts#L98)

Unique within the tileset, 1 to 16777215: what scripts name the tile by (`Tilemap.setTile`, `getTile`).

***

### name?

```ts
name?: string;
```

Defined in: [src/plugins/tilemaps/runtime/tileset.ts:102](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/tilemaps/runtime/tileset.ts#L102)

Optional display name.

***

### occluder?

```ts
occluder?: TileOccluder;
```

Defined in: [src/plugins/tilemaps/runtime/tileset.ts:119](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/tilemaps/runtime/tileset.ts#L119)

ADR 0439: shadow shapes; absent means `"collision"`.

***

### pattern?

```ts
pattern?: string;
```

Defined in: [src/plugins/tilemaps/runtime/tileset.ts:109](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/tilemaps/runtime/tileset.ts#L109)

Where this tile fits in its terrain (default all `*`).

***

### sortOffset?

```ts
sortOffset?: number;
```

Defined in: [src/plugins/tilemaps/runtime/tileset.ts:121](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/tilemaps/runtime/tileset.ts#L121)

ADR 0440: in a y-sorted layer, the tile sorts this many cells above its cell's bottom. Absent: 0.

***

### sprite

```ts
sprite: string;
```

Defined in: [src/plugins/tilemaps/runtime/tileset.ts:104](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/tilemaps/runtime/tileset.ts#L104)

Sprite reference, usually a slice: `asset:images/tiles.png#grass_0`.

***

### terrain?

```ts
terrain?: string;
```

Defined in: [src/plugins/tilemaps/runtime/tileset.ts:107](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/tilemaps/runtime/tileset.ts#L107)

Terrain this tile belongs to, for auto-tiling.

***

### uuid

```ts
uuid: string;
```

Defined in: [src/plugins/tilemaps/runtime/tileset.ts:100](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/tilemaps/runtime/tileset.ts#L100)

Unique within the tileset, never changed and never reused: what Tilemap layers' palettes name the tile by (ADR 0392).

***

### weight?

```ts
weight?: number;
```

Defined in: [src/plugins/tilemaps/runtime/tileset.ts:111](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/tilemaps/runtime/tileset.ts#L111)

Relative chance for random brushes and auto-tiling ties (default 1).
