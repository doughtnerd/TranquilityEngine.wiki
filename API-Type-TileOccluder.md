# Type Alias: TileOccluder

```ts
type TileOccluder = 
  | "collision"
  | "none"
  | "full"
  | TileShapes;
```

Defined in: [src/plugins/tilemaps/runtime/tileset.ts:51](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/tilemaps/runtime/tileset.ts#L51)

ADR 0439: what a tile casts 2D shadows with. `"collision"` (the default): its collision shapes.
