# Interface: TileAnimation

Defined in: [src/plugins/tilemaps/runtime/tileset.ts:61](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/tilemaps/runtime/tileset.ts#L61)

ADR 0437: a tile's frame animation.

## Properties

### frames

```ts
frames: TileFrameDef[];
```

Defined in: [src/plugins/tilemaps/runtime/tileset.ts:62](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/tilemaps/runtime/tileset.ts#L62)

***

### start?

```ts
start?: "together" | "random";
```

Defined in: [src/plugins/tilemaps/runtime/tileset.ts:64](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/tilemaps/runtime/tileset.ts#L64)

`"together"` (default): every cell shows the same frame. `"random"`: each cell starts at an offset from `cellRandom`.
