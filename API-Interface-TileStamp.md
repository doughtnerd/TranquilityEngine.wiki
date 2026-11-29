# Interface: TileStamp

Defined in: [src/plugins/tilemaps/runtime/tileset.ts:80](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/tilemaps/runtime/tileset.ts#L80)

ADR 0442: a named multi-cell stamp saved in the tileset.

## Properties

### layers

```ts
layers: TileStampLayer[];
```

Defined in: [src/plugins/tilemaps/runtime/tileset.ts:83](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/tilemaps/runtime/tileset.ts#L83)

***

### name

```ts
name: string;
```

Defined in: [src/plugins/tilemaps/runtime/tileset.ts:81](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/tilemaps/runtime/tileset.ts#L81)

***

### size

```ts
size: [number, number];
```

Defined in: [src/plugins/tilemaps/runtime/tileset.ts:82](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/tilemaps/runtime/tileset.ts#L82)

***

### stagger?

```ts
stagger?: object;
```

Defined in: [src/plugins/tilemaps/runtime/tileset.ts:90](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/tilemaps/runtime/tileset.ts#L90)

ADR 0444: where the stamp was copied on a staggered or hexagonal map: the map's stagger axis, and whether the
stamp's bottom-left row (axis y) or column (axis x) is a shifted one. With it the stamp keeps its shape wherever it
is placed (its cells move by the grid's lattice); without it (stamps from square and isometric maps, and stamps
saved before ADR 0444) its cells land cell for cell in offset coordinates.

#### axis

```ts
axis: "y" | "x";
```

#### shifted

```ts
shifted: boolean;
```
