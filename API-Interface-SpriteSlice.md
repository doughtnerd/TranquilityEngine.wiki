# Interface: SpriteSlice

Defined in: [src/engine/scene/importSettings.ts:142](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L142)

## Properties

### border?

```ts
border?: [number, number, number, number];
```

Defined in: [src/engine/scene/importSettings.ts:150](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L150)

9-slice borders in pixels, `[left, bottom, right, top]` (drawn 9-sliced by SpriteRenderer, ADR 0115).

***

### fill?

```ts
fill?: SpriteFill;
```

Defined in: [src/engine/scene/importSettings.ts:152](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L152)

How the edges and centre fill their area: `stretch` (default) or `tile` (repeat at pixel size; ADR 0115). Written only when `tile`.

***

### name

```ts
name: string;
```

Defined in: [src/engine/scene/importSettings.ts:144](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L144)

Unique within the image; no `#`, `/` or quotes.

***

### outline?

```ts
outline?: [number, number][][];
```

Defined in: [src/engine/scene/importSettings.ts:156](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L156)

Closed polygons in slice pixels from the slice's bottom-left, y up (ADR 0414): its outline, for 2D shadow casters (ADR 0413). Absent: the rect.

***

### pivot

```ts
pivot: [number, number];
```

Defined in: [src/engine/scene/importSettings.ts:148](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L148)

The point the sprite is placed and turned about, 0..1 across the rect from its bottom-left.

***

### rect

```ts
rect: [number, number, number, number];
```

Defined in: [src/engine/scene/importSettings.ts:146](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L146)

`[x, y, width, height]` in pixels, from the image's top-left corner.

***

### skin?

```ts
skin?: SliceSkin;
```

Defined in: [src/engine/scene/importSettings.ts:154](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L154)

A 2D skin (ADR 0371): bones, a mesh and weights, drawn deformed under a `Skeleton2D` (`animation/sprites/sidecar.ts`).
