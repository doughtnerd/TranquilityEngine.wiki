# Interface: TileStampLayer

Defined in: [src/plugins/tilemaps/runtime/tileset.ts:71](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/tilemaps/runtime/tileset.ts#L71)

ADR 0442: one layer of a saved stamp, in the layer encoding (palette numbers to tile uuids, run-length cells).

## Properties

### cells

```ts
cells: string;
```

Defined in: [src/plugins/tilemaps/runtime/tileset.ts:75](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/tilemaps/runtime/tileset.ts#L75)

Run-length cell values, `size[0] × size[1]` of them, row by row from the bottom-left; 0 leaves the map's cell alone.

***

### name

```ts
name: string;
```

Defined in: [src/plugins/tilemaps/runtime/tileset.ts:72](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/tilemaps/runtime/tileset.ts#L72)

***

### palette

```ts
palette: Record<string, string>;
```

Defined in: [src/plugins/tilemaps/runtime/tileset.ts:73](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/tilemaps/runtime/tileset.ts#L73)
