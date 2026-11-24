# Interface: InputGlyph

Defined in: [src/engine/input/glyphs.ts:18](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/glyphs.ts#L18)

One glyph: its SVG markup and size, a URL for it, and its asset path.

## Properties

### asset

```ts
readonly asset: string;
```

Defined in: [src/engine/input/glyphs.ts:29](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/glyphs.ts#L29)

Its asset path (`asset:@myco/glyphs/xbox/buttonSouth.svg`), for `UIImage.image` and anything else that takes a texture asset.

***

### height

```ts
readonly height: number;
```

Defined in: [src/engine/input/glyphs.ts:25](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/glyphs.ts#L25)

***

### key

```ts
readonly key: string;
```

Defined in: [src/engine/input/glyphs.ts:20](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/glyphs.ts#L20)

The icon key (`xbox/buttonSouth`).

***

### svg

```ts
readonly svg: string;
```

Defined in: [src/engine/input/glyphs.ts:22](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/glyphs.ts#L22)

The SVG markup.

***

### url

```ts
readonly url: string;
```

Defined in: [src/engine/input/glyphs.ts:27](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/glyphs.ts#L27)

A URL showing it (a blob URL, or a data URL where there are no blob URLs), for `<img>` or CSS.

***

### width

```ts
readonly width: number;
```

Defined in: [src/engine/input/glyphs.ts:24](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/glyphs.ts#L24)

Its size in pixels (64 high; keycaps with long labels are wider).
