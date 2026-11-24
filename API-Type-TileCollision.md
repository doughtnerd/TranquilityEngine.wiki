# Type Alias: TileCollision

```ts
type TileCollision = 
  | "none"
  | "full"
  | "oneWay"
  | TilePolygon;
```

Defined in: [src/plugins/tilemaps/runtime/tileset.ts:39](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/tilemaps/runtime/tileset.ts#L39)

How a tile collides: not at all, as the whole cell, as a one-way platform the size of the cell, or as a polygon.
