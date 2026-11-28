# Interface: TilesetData

Defined in: [src/plugins/tilemaps/runtime/tileset.ts:129](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/tilemaps/runtime/tileset.ts#L129)

## Properties

### anchor?

```ts
anchor?: [number, number];
```

Defined in: [src/plugins/tilemaps/runtime/tileset.ts:133](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/tilemaps/runtime/tileset.ts#L133)

Default anchor of the tiles' sprites in their cells (ADR 0119); tiles may set their own. Written only when not `[0, 0]`.

***

### format

```ts
format: string;
```

Defined in: [src/plugins/tilemaps/runtime/tileset.ts:130](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/tilemaps/runtime/tileset.ts#L130)

***

### prefabs?

```ts
prefabs?: string[];
```

Defined in: [src/plugins/tilemaps/runtime/tileset.ts:141](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/tilemaps/runtime/tileset.ts#L141)

ADR 0442: prefabs offered by the prefab brush (`asset:` references).

***

### previewGrid?

```ts
previewGrid?: TilesetPreviewGrid;
```

Defined in: [src/plugins/tilemaps/runtime/tileset.ts:137](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/tilemaps/runtime/tileset.ts#L137)

ADR 0439: the cell outline the editor draws over tiles. Editor-only.

***

### stamps?

```ts
stamps?: TileStamp[];
```

Defined in: [src/plugins/tilemaps/runtime/tileset.ts:139](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/tilemaps/runtime/tileset.ts#L139)

ADR 0442: saved stamps.

***

### terrains

```ts
terrains: TerrainDef[];
```

Defined in: [src/plugins/tilemaps/runtime/tileset.ts:134](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/tilemaps/runtime/tileset.ts#L134)

***

### tiles

```ts
tiles: TileDef[];
```

Defined in: [src/plugins/tilemaps/runtime/tileset.ts:135](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/tilemaps/runtime/tileset.ts#L135)

***

### tileSize

```ts
tileSize: [number, number];
```

Defined in: [src/plugins/tilemaps/runtime/tileset.ts:131](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/tilemaps/runtime/tileset.ts#L131)
