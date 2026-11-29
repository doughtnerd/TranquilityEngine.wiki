# Interface: SpriteSlice

Defined in: [src/engine/scene/importSettings.ts:130](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L130)

## Properties

### border?

```ts
border?: [number, number, number, number];
```

Defined in: [src/engine/scene/importSettings.ts:138](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L138)

9-slice borders in pixels, `[left, bottom, right, top]` (drawn 9-sliced by SpriteRenderer, ADR 0115).

***

### fill?

```ts
fill?: SpriteFill;
```

Defined in: [src/engine/scene/importSettings.ts:140](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L140)

How the edges and centre fill their area: `stretch` (default) or `tile` (repeat at pixel size; ADR 0115). Written only when `tile`.

***

### name

```ts
name: string;
```

Defined in: [src/engine/scene/importSettings.ts:132](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L132)

Unique within the image; no `#`, `/` or quotes.

***

### outline?

```ts
outline?: [number, number][][];
```

Defined in: [src/engine/scene/importSettings.ts:144](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L144)

Closed polygons in slice pixels from the slice's bottom-left, y up (ADR 0414): its outline, for 2D shadow casters (ADR 0413). Absent: the rect.

***

### pivot

```ts
pivot: [number, number];
```

Defined in: [src/engine/scene/importSettings.ts:136](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L136)

The point the sprite is placed and turned about, 0..1 across the rect from its bottom-left.

***

### rect

```ts
rect: [number, number, number, number];
```

Defined in: [src/engine/scene/importSettings.ts:134](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L134)

`[x, y, width, height]` in pixels, from the image's top-left corner.

***

### skin?

```ts
skin?: SliceSkin;
```

Defined in: [src/engine/scene/importSettings.ts:142](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L142)

A 2D skin (ADR 0371): bones, a mesh and weights, drawn deformed under a `Skeleton2D` (`animation/sprites/sidecar.ts`).
