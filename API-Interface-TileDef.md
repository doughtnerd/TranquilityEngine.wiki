# Interface: TileDef

Defined in: [src/plugins/tilemaps/runtime/tileset.ts:44](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/tilemaps/runtime/tileset.ts#L44)

## Properties

### anchor?

```ts
anchor?: [number, number];
```

Defined in: [src/plugins/tilemaps/runtime/tileset.ts:61](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/tilemaps/runtime/tileset.ts#L61)

Where the tile's sprite sits in its cell, `[x, y]` 0..1: the sprite's point lands on the same point of the cell (ADR 0119). Default: the tileset's, else `[0, 0]`.

***

### collision

```ts
collision: TileCollision;
```

Defined in: [src/plugins/tilemaps/runtime/tileset.ts:53](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/tilemaps/runtime/tileset.ts#L53)

***

### data?

```ts
data?: Record<string, unknown>;
```

Defined in: [src/plugins/tilemaps/runtime/tileset.ts:63](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/tilemaps/runtime/tileset.ts#L63)

Anything the game wants, read with `Tilemap.getTileData`.

***

### id

```ts
id: number;
```

Defined in: [src/plugins/tilemaps/runtime/tileset.ts:46](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/tilemaps/runtime/tileset.ts#L46)

Unique within the tileset, 1 to 16777215: what scripts name the tile by (`Tilemap.setTile`, `getTile`).

***

### name?

```ts
name?: string;
```

Defined in: [src/plugins/tilemaps/runtime/tileset.ts:50](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/tilemaps/runtime/tileset.ts#L50)

Optional display name.

***

### pattern?

```ts
pattern?: string;
```

Defined in: [src/plugins/tilemaps/runtime/tileset.ts:57](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/tilemaps/runtime/tileset.ts#L57)

Where this tile fits in its terrain (default all `*`).

***

### sprite

```ts
sprite: string;
```

Defined in: [src/plugins/tilemaps/runtime/tileset.ts:52](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/tilemaps/runtime/tileset.ts#L52)

Sprite reference, usually a slice: `asset:images/tiles.png#grass_0`.

***

### terrain?

```ts
terrain?: string;
```

Defined in: [src/plugins/tilemaps/runtime/tileset.ts:55](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/tilemaps/runtime/tileset.ts#L55)

Terrain this tile belongs to, for auto-tiling.

***

### uuid

```ts
uuid: string;
```

Defined in: [src/plugins/tilemaps/runtime/tileset.ts:48](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/tilemaps/runtime/tileset.ts#L48)

Unique within the tileset, never changed and never reused: what Tilemap layers' palettes name the tile by (ADR 0392).

***

### weight?

```ts
weight?: number;
```

Defined in: [src/plugins/tilemaps/runtime/tileset.ts:59](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/tilemaps/runtime/tileset.ts#L59)

Relative chance for random brushes and auto-tiling ties (default 1).
