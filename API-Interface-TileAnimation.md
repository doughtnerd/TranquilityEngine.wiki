# Interface: TileAnimation

Defined in: [src/plugins/tilemaps/runtime/tileset.ts:62](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/tilemaps/runtime/tileset.ts#L62)

ADR 0437: a tile's frame animation.

## Properties

### frames

```ts
frames: TileFrameDef[];
```

Defined in: [src/plugins/tilemaps/runtime/tileset.ts:63](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/tilemaps/runtime/tileset.ts#L63)

***

### start?

```ts
start?: "together" | "random";
```

Defined in: [src/plugins/tilemaps/runtime/tileset.ts:65](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/tilemaps/runtime/tileset.ts#L65)

`"together"` (default): every cell shows the same frame. `"random"`: each cell starts at an offset from `cellRandom`.
