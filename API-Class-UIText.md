# Class: UIText

Defined in: [src/engine/ui/components.ts:440](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L440)

Text laid out as an element. Its font is the bundled Inter (weights 100–900; Latin, Latin-1 and
common punctuation, other characters falling back to the system font), or the project font file
`font` names.

## Extends

- `UIElement`

## Constructors

### Constructor

```ts
new UIText(): UIText;
```

#### Returns

`UIText`

#### Inherited from

`UIElement.constructor`

## Properties

### alignContent

```ts
alignContent: UIAlignContent = "stretch";
```

Defined in: [src/engine/ui/components.ts:227](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L227)

How wrapped lines share the space across the direction (only with `flexWrap`).

#### Inherited from

`UIElement.alignContent`

***

### alignItems

```ts
alignItems: UIAlign = "stretch";
```

Defined in: [src/engine/ui/components.ts:152](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L152)

#### Inherited from

`UIElement.alignItems`

***

### alignSelf

```ts
alignSelf: UIAlignSelf = "auto";
```

Defined in: [src/engine/ui/components.ts:225](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L225)

This element's alignment across its parent's direction; `auto` takes the parent's `alignItems`.

#### Inherited from

`UIElement.alignSelf`

***

### aspectRatio

```ts
aspectRatio: number = 0;
```

Defined in: [src/engine/ui/components.ts:236](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L236)

Width divided by height, kept when only one of them is set (`aspect-ratio: 16 / 9`); 0: none.

#### Inherited from

`UIElement.aspectRatio`

***

### backdropBlur

```ts
backdropBlur: number = 0;
```

Defined in: [src/engine/ui/components.ts:374](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L374)

#### Inherited from

`UIElement.backdropBlur`

***

### backdropBrightness

```ts
backdropBrightness: number = 1;
```

Defined in: [src/engine/ui/components.ts:375](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L375)

#### Inherited from

`UIElement.backdropBrightness`

***

### backdropContrast

```ts
backdropContrast: number = 1;
```

Defined in: [src/engine/ui/components.ts:376](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L376)

#### Inherited from

`UIElement.backdropContrast`

***

### backdropDropShadowBlur

```ts
backdropDropShadowBlur: number = 0;
```

Defined in: [src/engine/ui/components.ts:386](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L386)

#### Inherited from

`UIElement.backdropDropShadowBlur`

***

### backdropDropShadowColor

```ts
backdropDropShadowColor: Color | null = null;
```

Defined in: [src/engine/ui/components.ts:383](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L383)

#### Inherited from

`UIElement.backdropDropShadowColor`

***

### backdropDropShadowOffsetX

```ts
backdropDropShadowOffsetX: number = 0;
```

Defined in: [src/engine/ui/components.ts:384](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L384)

#### Inherited from

`UIElement.backdropDropShadowOffsetX`

***

### backdropDropShadowOffsetY

```ts
backdropDropShadowOffsetY: number = 0;
```

Defined in: [src/engine/ui/components.ts:385](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L385)

#### Inherited from

`UIElement.backdropDropShadowOffsetY`

***

### backdropGrayscale

```ts
backdropGrayscale: number = 0;
```

Defined in: [src/engine/ui/components.ts:377](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L377)

#### Inherited from

`UIElement.backdropGrayscale`

***

### backdropHueRotate

```ts
backdropHueRotate: number = 0;
```

Defined in: [src/engine/ui/components.ts:378](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L378)

#### Inherited from

`UIElement.backdropHueRotate`

***

### backdropInvert

```ts
backdropInvert: number = 0;
```

Defined in: [src/engine/ui/components.ts:379](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L379)

#### Inherited from

`UIElement.backdropInvert`

***

### backdropOpacity

```ts
backdropOpacity: number = 1;
```

Defined in: [src/engine/ui/components.ts:380](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L380)

#### Inherited from

`UIElement.backdropOpacity`

***

### backdropSaturate

```ts
backdropSaturate: number = 1;
```

Defined in: [src/engine/ui/components.ts:381](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L381)

#### Inherited from

`UIElement.backdropSaturate`

***

### backdropSepia

```ts
backdropSepia: number = 0;
```

Defined in: [src/engine/ui/components.ts:382](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L382)

#### Inherited from

`UIElement.backdropSepia`

***

### backgroundColor

```ts
backgroundColor: Color | null = null;
```

Defined in: [src/engine/ui/components.ts:480](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L480)

Painted behind the text: an inline run's glyphs (and its inline children's), or the whole box of a text element; null paints nothing.

***

### borderBottomWidth

```ts
borderBottomWidth: number | null = null;
```

Defined in: [src/engine/ui/components.ts:506](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L506)

***

### borderColor

```ts
borderColor: Color = Color.black;
```

Defined in: [src/engine/ui/components.ts:508](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L508)

***

### borderLeftWidth

```ts
borderLeftWidth: number | null = null;
```

Defined in: [src/engine/ui/components.ts:507](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L507)

***

### borderRadius

```ts
borderRadius: number = 0;
```

Defined in: [src/engine/ui/components.ts:510](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L510)

Rounds the corners of its border and background, in UI pixels (`border-radius` with one value).

***

### borderRightWidth

```ts
borderRightWidth: number | null = null;
```

Defined in: [src/engine/ui/components.ts:505](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L505)

***

### borderTopWidth

```ts
borderTopWidth: number | null = null;
```

Defined in: [src/engine/ui/components.ts:504](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L504)

The border's width on one side (`border-top-width` …). Null (the default): `borderWidth`.

***

### borderWidth

```ts
borderWidth: number = 0;
```

Defined in: [src/engine/ui/components.ts:502](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L502)

A border on every side, in UI pixels (`border-width`; `border` takes a width, `solid` or `none`, and a colour). It
lays out and draws around a text's box; on an inline run, around its part of each line (its start and end sides
only where the run starts and ends, as CSS slices an inline box), taking room on the line only at those sides.

***

### bottom

```ts
bottom: UILength = "auto";
```

Defined in: [src/engine/ui/components.ts:166](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L166)

#### Inherited from

`UIElement.bottom`

***

### color

```ts
color: Color = Color.white;
```

Defined in: [src/engine/ui/components.ts:448](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L448)

***

### contentEditable

```ts
contentEditable: boolean = false;
```

Defined in: [src/engine/ui/components.ts:482](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L482)

`contenteditable`: the player edits the text (a press puts the caret, typing and the IME go through the hidden input, `input` events follow); whitespace is kept as typed.

***

### direction

```ts
direction: UIDirection | null = null;
```

Defined in: [src/engine/ui/components.ts:303](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L303)

ADR 0432: its direction (CSS `direction`, HTML `dir`); null (the default) takes its parent's, and a canvas is `ltr`.
In `rtl` a row lays out from the right and a scroller's horizontal scrolling starts at the right: `scrollX` is 0
there and negative toward the left, as browsers' `scrollLeft`. A text's base direction (its runs' order, `start`/`end` alignment) is its own or an ancestor's `direction` when one is set, else the language's.

#### Inherited from

`UIElement.direction`

***

### display

```ts
display: UIDisplay = "flex";
```

Defined in: [src/engine/ui/components.ts:179](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L179)

`none` removes the element and its children from layout, drawing and the pointer, like CSS
`display: none`, while its node stays active (its scripts run, and its state reads as before).
`flex` (the default) lays it out.

#### Inherited from

`UIElement.display`

***

### draggable

```ts
draggable: boolean = false;
```

Defined in: [src/engine/ui/components.ts:309](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L309)

ADR 0426: a pointer press on it (or inside it) that moves starts a UI drag: `dragstart` on it, `drag` while it
moves, `dragenter`/`dragover`/`dragleave` on the elements under the pointer, `drop` where it's released (if a
`dragover` there was prevented), then `dragend`. HTML's `draggable` attribute.

#### Inherited from

`UIElement.draggable`

***

### filterBlur

```ts
filterBlur: number = 0;
```

Defined in: [src/engine/ui/components.ts:347](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L347)

`blur()`: a Gaussian blur, its standard deviation in UI pixels. 0: none.

#### Inherited from

`UIElement.filterBlur`

***

### filterBrightness

```ts
filterBrightness: number = 1;
```

Defined in: [src/engine/ui/components.ts:349](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L349)

`brightness()`: 1 as it is, 0 black, above 1 brighter.

#### Inherited from

`UIElement.filterBrightness`

***

### filterContrast

```ts
filterContrast: number = 1;
```

Defined in: [src/engine/ui/components.ts:351](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L351)

`contrast()`: 1 as it is, 0 flat grey.

#### Inherited from

`UIElement.filterContrast`

***

### filterDropShadowBlur

```ts
filterDropShadowBlur: number = 0;
```

Defined in: [src/engine/ui/components.ts:369](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L369)

#### Inherited from

`UIElement.filterDropShadowBlur`

***

### filterDropShadowColor

```ts
filterDropShadowColor: Color | null = null;
```

Defined in: [src/engine/ui/components.ts:365](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L365)

`drop-shadow()`'s colour: a shadow of what's drawn (its shape, not its box). Null: none.

#### Inherited from

`UIElement.filterDropShadowColor`

***

### filterDropShadowOffsetX

```ts
filterDropShadowOffsetX: number = 0;
```

Defined in: [src/engine/ui/components.ts:367](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L367)

The drop shadow's offset right and down, and its blur, in UI pixels.

#### Inherited from

`UIElement.filterDropShadowOffsetX`

***

### filterDropShadowOffsetY

```ts
filterDropShadowOffsetY: number = 0;
```

Defined in: [src/engine/ui/components.ts:368](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L368)

#### Inherited from

`UIElement.filterDropShadowOffsetY`

***

### filterGrayscale

```ts
filterGrayscale: number = 0;
```

Defined in: [src/engine/ui/components.ts:353](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L353)

`grayscale()`: 0 as it is, 1 fully grey.

#### Inherited from

`UIElement.filterGrayscale`

***

### filterHueRotate

```ts
filterHueRotate: number = 0;
```

Defined in: [src/engine/ui/components.ts:355](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L355)

`hue-rotate()`, in degrees.

#### Inherited from

`UIElement.filterHueRotate`

***

### filterInvert

```ts
filterInvert: number = 0;
```

Defined in: [src/engine/ui/components.ts:357](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L357)

`invert()`: 0 as it is, 1 inverted.

#### Inherited from

`UIElement.filterInvert`

***

### filterOpacity

```ts
filterOpacity: number = 1;
```

Defined in: [src/engine/ui/components.ts:359](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L359)

`opacity()`: like `opacity`, applied as a filter step (after the ones before it). 1 as it is.

#### Inherited from

`UIElement.filterOpacity`

***

### filterSaturate

```ts
filterSaturate: number = 1;
```

Defined in: [src/engine/ui/components.ts:361](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L361)

`saturate()`: 1 as it is, 0 grey, above 1 more saturated.

#### Inherited from

`UIElement.filterSaturate`

***

### filterSepia

```ts
filterSepia: number = 0;
```

Defined in: [src/engine/ui/components.ts:363](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L363)

`sepia()`: 0 as it is, 1 fully sepia.

#### Inherited from

`UIElement.filterSepia`

***

### flexBasis

```ts
flexBasis: UILength = "auto";
```

Defined in: [src/engine/ui/components.ts:234](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L234)

Its size along the parent's direction before growing and shrinking: pixels, a percentage, or `"auto"` (its `width`/`height`).

#### Inherited from

`UIElement.flexBasis`

***

### flexDirection

```ts
flexDirection: UIFlexDirection = "row";
```

Defined in: [src/engine/ui/components.ts:150](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L150)

How this element lays out its children.

#### Inherited from

`UIElement.flexDirection`

***

### flexGrow

```ts
flexGrow: number = 0;
```

Defined in: [src/engine/ui/components.ts:169](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L169)

How much of the parent's free space this element takes, relative to its siblings.

#### Inherited from

`UIElement.flexGrow`

***

### flexShrink

```ts
flexShrink: number | null = null;
```

Defined in: [src/engine/ui/components.ts:232](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L232)

How much this element shrinks, relative to its siblings, when they don't fit. Null (the default): its kind's,
as before: text shrinks (and wraps to what's left), other elements keep their size.

#### Inherited from

`UIElement.flexShrink`

***

### flexWrap

```ts
flexWrap: UIFlexWrap = "nowrap";
```

Defined in: [src/engine/ui/components.ts:223](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L223)

Whether children that don't fit on one line wrap onto more (`wrap-reverse`: new lines go before the first).

#### Inherited from

`UIElement.flexWrap`

***

### font

```ts
font: string = "";
```

Defined in: [src/engine/ui/components.ts:446](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L446)

A font file in the project (`asset:fonts/Pirata.ttf`; `.ttf`, `.otf`, `.woff` or `.woff2`), loaded
the first time it's used; empty is the bundled Inter. Characters the font lacks use Inter.

***

### fontSize

```ts
fontSize: number = 16;
```

Defined in: [src/engine/ui/components.ts:447](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L447)

***

### fontStyle

```ts
fontStyle: UIFontStyle = "normal";
```

Defined in: [src/engine/ui/components.ts:476](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L476)

`italic` (or `oblique`, drawn italic) slants the glyphs (`font-style`, inherited).

***

### fontWeight

```ts
fontWeight: string = "normal";
```

Defined in: [src/engine/ui/components.ts:450](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L450)

`"light"` (300), `"normal"` (400), `"medium"` (500), `"semi-bold"` (600), `"bold"` (700), or a whole number 1–1000 (anything else is 400).

***

### gap

```ts
gap: number = 0;
```

Defined in: [src/engine/ui/components.ts:154](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L154)

Space between children.

#### Inherited from

`UIElement.gap`

***

### height

```ts
height: UILength = "auto";
```

Defined in: [src/engine/ui/components.ts:161](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L161)

#### Inherited from

`UIElement.height`

***

### inert

```ts
inert: boolean = false;
```

Defined in: [src/engine/ui/components.ts:200](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L200)

HTML's `inert`: the element and everything inside it are drawn as before but take no part in interaction: the
pointer passes through them (to what's behind), and they can't take focus or be navigated to (focus inside leaves).
Svelte's outros set it on outroing elements.

#### Inherited from

`UIElement.inert`

***

### justifyContent

```ts
justifyContent: UIJustify = "flex-start";
```

Defined in: [src/engine/ui/components.ts:151](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L151)

#### Inherited from

`UIElement.justifyContent`

***

### left

```ts
left: UILength = "auto";
```

Defined in: [src/engine/ui/components.ts:167](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L167)

#### Inherited from

`UIElement.left`

***

### margin

```ts
margin: number = 0;
```

Defined in: [src/engine/ui/components.ts:158](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L158)

Space around the element, on every side.

#### Inherited from

`UIElement.margin`

***

### marginBottom

```ts
marginBottom: number | null = null;
```

Defined in: [src/engine/ui/components.ts:214](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L214)

#### Inherited from

`UIElement.marginBottom`

***

### marginLeft

```ts
marginLeft: number | null = null;
```

Defined in: [src/engine/ui/components.ts:215](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L215)

#### Inherited from

`UIElement.marginLeft`

***

### marginRight

```ts
marginRight: number | null = null;
```

Defined in: [src/engine/ui/components.ts:213](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L213)

#### Inherited from

`UIElement.marginRight`

***

### marginTop

```ts
marginTop: number | null = null;
```

Defined in: [src/engine/ui/components.ts:212](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L212)

Space around the element on one side (`margin-top` …; the `margin` shorthand takes one to four values). Null: `margin`.

#### Inherited from

`UIElement.marginTop`

***

### maxHeight

```ts
maxHeight: UILength = "none";
```

Defined in: [src/engine/ui/components.ts:221](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L221)

#### Inherited from

`UIElement.maxHeight`

***

### maxWidth

```ts
maxWidth: UILength = "none";
```

Defined in: [src/engine/ui/components.ts:220](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L220)

The largest size layout gives it: pixels, a percentage of the parent, or `"none"` (no maximum).

#### Inherited from

`UIElement.maxWidth`

***

### minHeight

```ts
minHeight: UILength = "auto";
```

Defined in: [src/engine/ui/components.ts:218](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L218)

#### Inherited from

`UIElement.minHeight`

***

### minWidth

```ts
minWidth: UILength = "auto";
```

Defined in: [src/engine/ui/components.ts:217](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L217)

The smallest size layout gives it: pixels, a percentage of the parent, or `"auto"` (no minimum).

#### Inherited from

`UIElement.minWidth`

***

### opacity

```ts
opacity: number = 1;
```

Defined in: [src/engine/ui/components.ts:171](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L171)

0..1, multiplied into its children's.

#### Inherited from

`UIElement.opacity`

***

### overflow

```ts
overflow: UIOverflow = "visible";
```

Defined in: [src/engine/ui/components.ts:244](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L244)

`hidden` clips its children to its padding box (inside its border): they are drawn and take the pointer only
there. It also draws them together, at its own place in the order (as an element with a `zIndex` does).
`auto` and `scroll` clip them the same way and scroll them (ADR 0427): by the wheel, a touch or pen drag, the
keyboard, a draggable scrollbar, navigation and `scrollX`/`scrollY`. The stylesheet's `overflow: x y` sets the
two axes (`overflowX`, `overflowY`).

#### Inherited from

`UIElement.overflow`

***

### overflowX

```ts
overflowX: UIOverflow | null = null;
```

Defined in: [src/engine/ui/components.ts:246](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L246)

ADR 0427: the horizontal axis's overflow (`overflow-x`); null (the default) takes `overflow`.

#### Inherited from

`UIElement.overflowX`

***

### overflowY

```ts
overflowY: UIOverflow | null = null;
```

Defined in: [src/engine/ui/components.ts:248](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L248)

ADR 0427: the vertical axis's overflow (`overflow-y`); null takes `overflow`.

#### Inherited from

`UIElement.overflowY`

***

### overscrollBehavior

```ts
overscrollBehavior: UIOverscrollBehavior = "auto";
```

Defined in: [src/engine/ui/components.ts:261](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L261)

ADR 0427: `contain` or `none`: once it can't scroll further, the wheel and drags don't go on to scroll its ancestors.

#### Inherited from

`UIElement.overscrollBehavior`

***

### padding

```ts
padding: number = 0;
```

Defined in: [src/engine/ui/components.ts:156](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L156)

Space inside the element, on every side.

#### Inherited from

`UIElement.padding`

***

### paddingBottom

```ts
paddingBottom: number | null = null;
```

Defined in: [src/engine/ui/components.ts:209](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L209)

#### Inherited from

`UIElement.paddingBottom`

***

### paddingLeft

```ts
paddingLeft: number | null = null;
```

Defined in: [src/engine/ui/components.ts:210](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L210)

#### Inherited from

`UIElement.paddingLeft`

***

### paddingRight

```ts
paddingRight: number | null = null;
```

Defined in: [src/engine/ui/components.ts:208](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L208)

#### Inherited from

`UIElement.paddingRight`

***

### paddingTop

```ts
paddingTop: number | null = null;
```

Defined in: [src/engine/ui/components.ts:207](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L207)

Space inside the element on one side (`padding-top` …; the `padding` shorthand takes one to four values, as in
CSS). Null (the default): `padding`, the all-sides value.

#### Inherited from

`UIElement.paddingTop`

***

### positionType

```ts
positionType: UIPositionType = "relative";
```

Defined in: [src/engine/ui/components.ts:163](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L163)

`absolute` takes the element out of its parent's flow, placed by `top/right/bottom/left`.

#### Inherited from

`UIElement.positionType`

***

### raycastTarget

```ts
raycastTarget: boolean = true;
```

Defined in: [src/engine/ui/components.ts:194](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L194)

Whether the pointer stops at this element, like Unity's `Graphic.raycastTarget` (ADR 0385). True (the default):
a press over it goes to the UI, never to the game (`Input.pointerOverUI` is true), and reaches the button or
input field it's in, if any; over text, an image or a panel outside one, it does nothing. False: the pointer
passes through to whatever is behind it (other UI, or the game). Text, images, buttons and input fields stop
it; a panel only when it draws a background (even a transparent one) or a border, as a panel without either is
a layout box (Unity's empty RectTransform). Children aren't affected: each element has its own.

#### Inherited from

`UIElement.raycastTarget`

***

### right

```ts
right: UILength = "auto";
```

Defined in: [src/engine/ui/components.ts:165](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L165)

#### Inherited from

`UIElement.right`

***

### rotate

```ts
rotate: number = 0;
```

Defined in: [src/engine/ui/components.ts:330](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L330)

How far it's drawn turned clockwise about its transform origin, in degrees (`rotate: 45deg`, `0.25turn`, `1rad`).

#### Inherited from

`UIElement.rotate`

***

### scaleX

```ts
scaleX: number = 1;
```

Defined in: [src/engine/ui/components.ts:327](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L327)

How much it's drawn stretched across (`scale: 2` sets both; `scale: 2 1` each), about its transform origin. 1: as laid out.

#### Inherited from

`UIElement.scaleX`

***

### scaleY

```ts
scaleY: number = 1;
```

Defined in: [src/engine/ui/components.ts:328](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L328)

#### Inherited from

`UIElement.scaleY`

***

### scrollbarGutter

```ts
scrollbarGutter: UIScrollbarGutter = "auto";
```

Defined in: [src/engine/ui/components.ts:273](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L273)

ADR 0432: whether the vertical scrollbar's space is kept (`scrollbar-gutter`): `auto` draws the bar over the content;
`stable` (on an element that clips) reserves it beside the padding box, on the bar's side, whether or not the bar
shows, so `clientWidth` is smaller and the content doesn't move when it appears; `stable both-edges` on both sides.

#### Inherited from

`UIElement.scrollbarGutter`

***

### scrollbarThumbColor

```ts
scrollbarThumbColor: Color | null = null;
```

Defined in: [src/engine/ui/components.ts:265](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L265)

ADR 0427: its scrollbars' thumb colour (`scrollbar-color: thumb track`); null: the default, a light grey.

#### Inherited from

`UIElement.scrollbarThumbColor`

***

### scrollbarTrackColor

```ts
scrollbarTrackColor: Color | null = null;
```

Defined in: [src/engine/ui/components.ts:267](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L267)

ADR 0427: its scrollbars' track colour; null: the default, a faint dark strip.

#### Inherited from

`UIElement.scrollbarTrackColor`

***

### scrollbarWidth

```ts
scrollbarWidth: UIScrollbarWidth = "auto";
```

Defined in: [src/engine/ui/components.ts:263](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L263)

ADR 0427: its scrollbars' thickness (`scrollbar-width`): `auto`, `thin` or `none`.

#### Inherited from

`UIElement.scrollbarWidth`

***

### scrollBehavior

```ts
scrollBehavior: UIScrollBehavior = "auto";
```

Defined in: [src/engine/ui/components.ts:259](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L259)

ADR 0427: `smooth` animates scripted scrolling (`scrollTo`, `scrollBy`, `scrollIntoView` and navigation's); `auto` jumps.

#### Inherited from

`UIElement.scrollBehavior`

***

### scrollMarginBottom

```ts
scrollMarginBottom: number = 0;
```

Defined in: [src/engine/ui/components.ts:296](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L296)

#### Inherited from

`UIElement.scrollMarginBottom`

***

### scrollMarginLeft

```ts
scrollMarginLeft: number = 0;
```

Defined in: [src/engine/ui/components.ts:297](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L297)

#### Inherited from

`UIElement.scrollMarginLeft`

***

### scrollMarginRight

```ts
scrollMarginRight: number = 0;
```

Defined in: [src/engine/ui/components.ts:295](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L295)

#### Inherited from

`UIElement.scrollMarginRight`

***

### scrollMarginTop

```ts
scrollMarginTop: number = 0;
```

Defined in: [src/engine/ui/components.ts:294](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L294)

ADR 0432: this element's snap area outset from its border box (`scroll-margin`), UI pixels per side.

#### Inherited from

`UIElement.scrollMarginTop`

***

### scrollPaddingBottom

```ts
scrollPaddingBottom: number = 0;
```

Defined in: [src/engine/ui/components.ts:291](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L291)

#### Inherited from

`UIElement.scrollPaddingBottom`

***

### scrollPaddingLeft

```ts
scrollPaddingLeft: number = 0;
```

Defined in: [src/engine/ui/components.ts:292](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L292)

#### Inherited from

`UIElement.scrollPaddingLeft`

***

### scrollPaddingRight

```ts
scrollPaddingRight: number = 0;
```

Defined in: [src/engine/ui/components.ts:290](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L290)

#### Inherited from

`UIElement.scrollPaddingRight`

***

### scrollPaddingTop

```ts
scrollPaddingTop: number = 0;
```

Defined in: [src/engine/ui/components.ts:289](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L289)

ADR 0432: a scroller's snapport inset from its padding box (`scroll-padding`), UI pixels per side.

#### Inherited from

`UIElement.scrollPaddingTop`

***

### scrollSnapAlignBlock

```ts
scrollSnapAlignBlock: UIScrollSnapAlign = "none";
```

Defined in: [src/engine/ui/components.ts:283](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L283)

ADR 0432: how this element lines up in its scroller when snapped, vertically (`scroll-snap-align`'s first value).

#### Inherited from

`UIElement.scrollSnapAlignBlock`

***

### scrollSnapAlignInline

```ts
scrollSnapAlignInline: UIScrollSnapAlign = "none";
```

Defined in: [src/engine/ui/components.ts:285](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L285)

ADR 0432: …and horizontally (`scroll-snap-align`'s second value; one value sets both).

#### Inherited from

`UIElement.scrollSnapAlignInline`

***

### scrollSnapAxis

```ts
scrollSnapAxis: UIScrollSnapAxis = "none";
```

Defined in: [src/engine/ui/components.ts:279](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L279)

ADR 0432: CSS Scroll Snap on a scroller (`scroll-snap-type: <axis> [mandatory | proximity]`): the axes it snaps
on. After the wheel settles, a touch drag's momentum, keys, `scrollTo`/`scrollBy`, `scrollIntoView` and
navigation, it rests where a descendant's `scroll-snap-align` says; after a layout change it snaps again.

#### Inherited from

`UIElement.scrollSnapAxis`

***

### scrollSnapStop

```ts
scrollSnapStop: UIScrollSnapStop = "normal";
```

Defined in: [src/engine/ui/components.ts:287](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L287)

ADR 0432: `always`: a scroll gesture stops at this element's snap position rather than passing over it.

#### Inherited from

`UIElement.scrollSnapStop`

***

### scrollSnapStrictness

```ts
scrollSnapStrictness: UIScrollSnapStrictness = "proximity";
```

Defined in: [src/engine/ui/components.ts:281](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L281)

ADR 0432: `mandatory` always rests on a snap position; `proximity` (the default) only near one.

#### Inherited from

`UIElement.scrollSnapStrictness`

***

### scrollX

```ts
scrollX: number = 0;
```

Defined in: [src/engine/ui/components.ts:256](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L256)

ADR 0427: how far its content is scrolled right and down, in UI pixels (`scrollLeft`/`scrollTop` on the web).
Scripts write them; the UI core keeps them between 0 and how far the content reaches past its padding box, at
each layout. Only an element that clips (`overflow` other than `visible`) scrolls. ADR 0432: an axis whose content
starts at its far end (`row-reverse`, `column-reverse`, `direction: rtl`) is 0 showing that end and negative
toward the other, as CSSOM's offsets are.

#### Inherited from

`UIElement.scrollX`

***

### scrollY

```ts
scrollY: number = 0;
```

Defined in: [src/engine/ui/components.ts:257](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L257)

#### Inherited from

`UIElement.scrollY`

***

### selectionBackgroundColor

```ts
selectionBackgroundColor: Color | null = null;
```

Defined in: [src/engine/ui/components.ts:486](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L486)

ADR 0432: painted behind an editable text's selection (`::selection`'s `background-color`); null: the default highlight.

***

### selectionColor

```ts
selectionColor: Color | null = null;
```

Defined in: [src/engine/ui/components.ts:484](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L484)

ADR 0432: an editable text's selected glyphs (`::selection`'s `color`); null keeps their own colour.

***

### text

```ts
text: string = "";
```

Defined in: [src/engine/ui/components.ts:441](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L441)

***

### textAlign

```ts
textAlign: UITextAlign = "start";
```

Defined in: [src/engine/ui/components.ts:452](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L452)

`start` (the default) and `end` follow the language's direction: `start` is left in English, right in Arabic.

***

### textDecoration

```ts
textDecoration: string = "none";
```

Defined in: [src/engine/ui/components.ts:478](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L478)

Lines drawn with the glyphs (`text-decoration`): `none`, or any of `underline`, `line-through` and `overline`, space-separated. A run's reach its inline children.

***

### textOutlineColor

```ts
textOutlineColor: Color | null = null;
```

Defined in: [src/engine/ui/components.ts:459](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L459)

The colour of an outline drawn around the glyphs (ADR 0421; `text-outline-color` in a stylesheet, inherited like
`color`); null draws none. It shows only with a `textOutlineWidth` above 0.

***

### textOutlineWidth

```ts
textOutlineWidth: number = 0;
```

Defined in: [src/engine/ui/components.ts:461](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L461)

How far the outline reaches outside the glyphs, in UI pixels (`text-outline-width`, inherited); 0 draws none. It doesn't change the layout.

***

### textShadowBlur

```ts
textShadowBlur: number = 0;
```

Defined in: [src/engine/ui/components.ts:471](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L471)

How far the text shadow blurs, in UI pixels (`text-shadow-blur`, inherited).

***

### textShadowColor

```ts
textShadowColor: Color | null = null;
```

Defined in: [src/engine/ui/components.ts:465](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L465)

A shadow under the glyphs (`text-shadow: offset-x offset-y blur colour`, inherited); null draws none.

***

### textShadowOffsetX

```ts
textShadowOffsetX: number = 0;
```

Defined in: [src/engine/ui/components.ts:467](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L467)

The text shadow's offset to the right, in UI pixels (`text-shadow-offset-x`, inherited).

***

### textShadowOffsetY

```ts
textShadowOffsetY: number = 0;
```

Defined in: [src/engine/ui/components.ts:469](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L469)

The text shadow's offset down, in UI pixels (`text-shadow-offset-y`, inherited).

***

### textWrapMode

```ts
textWrapMode: UITextWrapMode = "wrap";
```

Defined in: [src/engine/ui/components.ts:496](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L496)

Whether lines wrap at the text's width (`text-wrap-mode`, inherited); `nowrap` keeps them whole, so only line breaks break them.

***

### top

```ts
top: UILength = "auto";
```

Defined in: [src/engine/ui/components.ts:164](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L164)

#### Inherited from

`UIElement.top`

***

### transformMatrix

```ts
transformMatrix: string = "";
```

Defined in: [src/engine/ui/components.ts:342](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L342)

ADR 0430: a full 2D matrix applied after translate, rotate and scale, as `matrix(a, b, c, d, e, f)` (pixels); "" (the
default) for none. A stylesheet's `transform` list that doesn't fold into the three (one with `skew()`, `skewX()`,
`skewY()` or `matrix()`, or a rotation after an unequal scale) sets it. It animates as CSS interpolates matrices.

#### Inherited from

`UIElement.transformMatrix`

***

### transformOriginX

```ts
transformOriginX: UILength = "50%";
```

Defined in: [src/engine/ui/components.ts:335](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L335)

The point it turns and scales about, across its own box: pixels from its left edge, or a percentage of its width
(`transform-origin: left top`, `25% 75%`, `10px 4px`). Default: the middle.

#### Inherited from

`UIElement.transformOriginX`

***

### transformOriginY

```ts
transformOriginY: UILength = "50%";
```

Defined in: [src/engine/ui/components.ts:336](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L336)

#### Inherited from

`UIElement.transformOriginY`

***

### translateX

```ts
translateX: UILength = "0";
```

Defined in: [src/engine/ui/components.ts:323](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L323)

How far the element is drawn moved right: pixels, or a percentage of its own width (`"50%"`). A stylesheet's
`translate: x y` or `transform: translate(x, y)` sets it with `translateY`. (The `translate` attribute stays
HTML's localisation marker: in markup write `transform="translate(…)"` or `translate-x`.)

#### Inherited from

`UIElement.translateX`

***

### translateY

```ts
translateY: UILength = "0";
```

Defined in: [src/engine/ui/components.ts:325](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L325)

How far it's drawn moved down: pixels, or a percentage of its own height.

#### Inherited from

`UIElement.translateY`

***

### verticalAlign

```ts
verticalAlign: UIVerticalAlign = "baseline";
```

Defined in: [src/engine/ui/components.ts:185](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L185)

Its place on a text's line (`vertical-align`), as an inline run or (ADR 0432) an atomic inline box: `sub` and `super`
lower and raise its baseline; `middle`, `top`, `bottom`, `text-top`, `text-bottom` align its box. Outside a text it
does nothing.

#### Inherited from

`UIElement.verticalAlign`

***

### visible

```ts
visible: boolean = true;
```

Defined in: [src/engine/ui/components.ts:173](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L173)

False hides the element and its children but keeps its space (a disabled component or inactive node takes none).

#### Inherited from

`UIElement.visible`

***

### whiteSpaceCollapse

```ts
whiteSpaceCollapse: UIWhiteSpaceCollapse = "collapse";
```

Defined in: [src/engine/ui/components.ts:494](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L494)

How spaces and line breaks show (`white-space-collapse`, inherited; a stylesheet's `white-space` sets it with `textWrapMode`). An editable text keeps them as typed.

***

### width

```ts
width: UILength = "auto";
```

Defined in: [src/engine/ui/components.ts:160](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L160)

Pixels (`120`), a percentage of the parent (`"50%"`) or `"auto"` (sized by its content).

#### Inherited from

`UIElement.width`

***

### wordBreak

```ts
wordBreak: UIWordBreak = "break-word";
```

Defined in: [src/engine/ui/components.ts:454](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L454)

How lines wrap: at word boundaries, anywhere, or never.

***

### zIndex

```ts
zIndex: number = 0;
```

Defined in: [src/engine/ui/components.ts:314](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L314)

Draw and pointer order among its siblings (higher on top, then document order), as in CSS. A non-zero value
draws the element and its children together, ordered within it.

#### Inherited from

`UIElement.zIndex`

## Accessors

### enabled

#### Get Signature

```ts
get enabled(): boolean;
```

Defined in: [src/engine/core/Component.ts:57](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L57)

##### Returns

`boolean`

#### Set Signature

```ts
set enabled(value): void;
```

Defined in: [src/engine/core/Component.ts:61](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L61)

##### Parameters

###### value

`boolean`

##### Returns

`void`

#### Inherited from

`UIElement.enabled`

***

### gameObject

#### Get Signature

```ts
get gameObject(): GameObject;
```

Defined in: [src/engine/core/Component.ts:37](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L37)

Unity-style alias for `node`.

##### Returns

[`GameObject`](API-Class-GameObject)

#### Inherited from

`UIElement.gameObject`

***

### isActiveAndEnabled

#### Get Signature

```ts
get isActiveAndEnabled(): boolean;
```

Defined in: [src/engine/core/Component.ts:68](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L68)

True when enabled, the node is active in the hierarchy, and the node is in a loaded world.

##### Returns

`boolean`

#### Inherited from

`UIElement.isActiveAndEnabled`

***

### node

#### Get Signature

```ts
get node(): GameObject;
```

Defined in: [src/engine/core/Component.ts:32](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L32)

The node this component is on.

##### Returns

[`GameObject`](API-Class-GameObject)

#### Inherited from

`UIElement.node`

***

### owner

#### Get Signature

```ts
get owner(): GameObject;
```

Defined in: [src/engine/core/Component.ts:45](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L45)

The node this component acts for: the node itself when attached directly, or the parent
node when this component lives on a component node (ADR 0009).

##### Returns

[`GameObject`](API-Class-GameObject)

#### Inherited from

`UIElement.owner`

***

### time

#### Get Signature

```ts
get time(): Readonly<TimeState>;
```

Defined in: [src/engine/core/Component.ts:93](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L93)

This component's World's clock (ADR 0032): the same values as `Time`, but safe to read
outside the World's frame too (after an `await`, say).

##### Returns

`Readonly`\<[`TimeState`](API-Interface-TimeState)\>

#### Inherited from

`UIElement.time`

***

### transform

#### Get Signature

```ts
get transform(): Transform;
```

Defined in: [src/engine/core/Component.ts:51](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L51)

The Transform of the node this component is on, if it has one.

##### Returns

[`Transform`](API-Class-Transform)

#### Inherited from

`UIElement.transform`

***

### world

#### Get Signature

```ts
get world(): WorldHandle;
```

Defined in: [src/engine/core/Component.ts:82](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L82)

A handle on this component's World (ADR 0132): the same one `Engine.findWorld` returns. Load
a scene into it, pause, connect or destroy it: `this.world.loadScene("scenes/level2.scene.json")`.
Throws for a World no Engine owns.

##### Returns

[`WorldHandle`](API-Interface-WorldHandle)

#### Inherited from

`UIElement.world`

## Methods

### instantiate()

```ts
instantiate(prefabPath, options?): GameObject;
```

Defined in: [src/engine/core/Component.ts:103](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L103)

Instantiate a prefab in this component's World (ADR 0034), like `GameObject.instantiate`.
Use it in code that may run after an `await`: by then the frame is over and the current World
is the Engine's default one, which may not be this component's. A `parent` from another
World throws.

#### Parameters

##### prefabPath

`string`

##### options?

[`InstantiateOptions`](API-Interface-InstantiateOptions) = `{}`

#### Returns

[`GameObject`](API-Class-GameObject)

#### Inherited from

`UIElement.instantiate`
