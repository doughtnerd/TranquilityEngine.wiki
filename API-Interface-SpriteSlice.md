# Interface: SpriteSlice

Defined in: [src/engine/scene/importSettings.ts:137](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L137)

## Properties

### border?

```ts
border?: [number, number, number, number];
```

Defined in: [src/engine/scene/importSettings.ts:145](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L145)

9-slice borders in pixels, `[left, bottom, right, top]` (drawn 9-sliced by SpriteRenderer, ADR 0115).

***

### fill?

```ts
fill?: SpriteFill;
```

Defined in: [src/engine/scene/importSettings.ts:147](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L147)

How the edges and centre fill their area: `stretch` (default) or `tile` (repeat at pixel size; ADR 0115). Written only when `tile`.

***

### name

```ts
name: string;
```

Defined in: [src/engine/scene/importSettings.ts:139](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L139)

Unique within the image; no `#`, `/` or quotes.

***

### outline?

```ts
outline?: [number, number][][];
```

Defined in: [src/engine/scene/importSettings.ts:151](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L151)

Closed polygons in slice pixels from the slice's bottom-left, y up (ADR 0414): its outline, for 2D shadow casters (ADR 0413). Absent: the rect.

***

### pivot

```ts
pivot: [number, number];
```

Defined in: [src/engine/scene/importSettings.ts:143](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L143)

The point the sprite is placed and turned about, 0..1 across the rect from its bottom-left.

***

### rect

```ts
rect: [number, number, number, number];
```

Defined in: [src/engine/scene/importSettings.ts:141](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L141)

`[x, y, width, height]` in pixels, from the image's top-left corner.

***

### skin?

```ts
skin?: SliceSkin;
```

Defined in: [src/engine/scene/importSettings.ts:149](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/scene/importSettings.ts#L149)

A 2D skin (ADR 0371): bones, a mesh and weights, drawn deformed under a `Skeleton2D` (`animation/sprites/sidecar.ts`).
