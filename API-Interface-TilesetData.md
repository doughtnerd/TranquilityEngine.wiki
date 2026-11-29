# Interface: TilesetData

Defined in: [src/plugins/tilemaps/runtime/tileset.ts:130](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/tilemaps/runtime/tileset.ts#L130)

## Properties

### anchor?

```ts
anchor?: [number, number];
```

Defined in: [src/plugins/tilemaps/runtime/tileset.ts:134](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/tilemaps/runtime/tileset.ts#L134)

Default anchor of the tiles' sprites in their cells (ADR 0119); tiles may set their own. Written only when not `[0, 0]`.

***

### format

```ts
format: string;
```

Defined in: [src/plugins/tilemaps/runtime/tileset.ts:131](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/tilemaps/runtime/tileset.ts#L131)

***

### prefabs?

```ts
prefabs?: string[];
```

Defined in: [src/plugins/tilemaps/runtime/tileset.ts:142](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/tilemaps/runtime/tileset.ts#L142)

ADR 0442: prefabs offered by the prefab brush (`asset:` references).

***

### previewGrid?

```ts
previewGrid?: TilesetPreviewGrid;
```

Defined in: [src/plugins/tilemaps/runtime/tileset.ts:138](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/tilemaps/runtime/tileset.ts#L138)

ADR 0439: the cell outline the editor draws over tiles. Editor-only.

***

### stamps?

```ts
stamps?: TileStamp[];
```

Defined in: [src/plugins/tilemaps/runtime/tileset.ts:140](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/tilemaps/runtime/tileset.ts#L140)

ADR 0442: saved stamps.

***

### terrains

```ts
terrains: TerrainDef[];
```

Defined in: [src/plugins/tilemaps/runtime/tileset.ts:135](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/tilemaps/runtime/tileset.ts#L135)

***

### tiles

```ts
tiles: TileDef[];
```

Defined in: [src/plugins/tilemaps/runtime/tileset.ts:136](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/tilemaps/runtime/tileset.ts#L136)

***

### tileSize

```ts
tileSize: [number, number];
```

Defined in: [src/plugins/tilemaps/runtime/tileset.ts:132](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/tilemaps/runtime/tileset.ts#L132)
