# Interface: TilemapLayerData

Defined in: [src/plugins/tilemaps/runtime/format.ts:37](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/tilemaps/runtime/format.ts#L37)

One layer of a Tilemap as stored in scene files.

## Properties

### chunks

```ts
chunks: Record<string, string>;
```

Defined in: [src/plugins/tilemaps/runtime/format.ts:54](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/tilemaps/runtime/format.ts#L54)

`"cx,cy"` → run-length string of the chunk's 256 cell values.

***

### collision

```ts
collision: boolean;
```

Defined in: [src/plugins/tilemaps/runtime/format.ts:46](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/tilemaps/runtime/format.ts#L46)

Whether this layer's tiles make colliders (with a ShapeCollider2D).

***

### locked?

```ts
locked?: boolean;
```

Defined in: [src/plugins/tilemaps/runtime/format.ts:60](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/tilemaps/runtime/format.ts#L60)

ADR 0441: the editor's brushes skip it. Absent: false.

***

### name

```ts
name: string;
```

Defined in: [src/plugins/tilemaps/runtime/format.ts:40](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/tilemaps/runtime/format.ts#L40)

***

### offset?

```ts
offset?: [number, number];
```

Defined in: [src/plugins/tilemaps/runtime/format.ts:56](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/tilemaps/runtime/format.ts#L56)

ADR 0441: shifts the layer's drawing and collision, in local units. Absent: `[0, 0]`.

***

### opacity

```ts
opacity: number;
```

Defined in: [src/plugins/tilemaps/runtime/format.ts:50](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/tilemaps/runtime/format.ts#L50)

0..1, multiplied with the tiles' alpha.

***

### orderInLayer

```ts
orderInLayer: number;
```

Defined in: [src/plugins/tilemaps/runtime/format.ts:43](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/tilemaps/runtime/format.ts#L43)

***

### palette

```ts
palette: Record<string, string>;
```

Defined in: [src/plugins/tilemaps/runtime/format.ts:52](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/tilemaps/runtime/format.ts#L52)

The layer's tile numbers (the cell values' low bits, as strings) → the tileset tiles' uuids (ADR 0392).

***

### parallax?

```ts
parallax?: [number, number];
```

Defined in: [src/plugins/tilemaps/runtime/format.ts:58](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/tilemaps/runtime/format.ts#L58)

ADR 0441: how much the layer moves with the view camera (Tiled's parallax factor), visual only. Absent: `[1, 1]`.

***

### sortingLayer

```ts
sortingLayer: string;
```

Defined in: [src/plugins/tilemaps/runtime/format.ts:42](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/tilemaps/runtime/format.ts#L42)

Sorting layer name from project settings (back to front).

***

### tint

```ts
tint: string;
```

Defined in: [src/plugins/tilemaps/runtime/format.ts:48](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/tilemaps/runtime/format.ts#L48)

Tint as `#rrggbb`, multiplied with the tiles.

***

### v?

```ts
v?: number;
```

Defined in: [src/plugins/tilemaps/runtime/format.ts:39](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/tilemaps/runtime/format.ts#L39)

Format version; absent means 1.

***

### visible

```ts
visible: boolean;
```

Defined in: [src/plugins/tilemaps/runtime/format.ts:44](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/tilemaps/runtime/format.ts#L44)
