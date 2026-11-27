# Class: UITextArea

Defined in: [src/engine/ui/components.ts:914](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L914)

ADR 0428: a multi-line text field (HTML's `<textarea>`): an input field whose Enter starts a new line, whose text
wraps at its width (`wrap` `soft`) and which scrolls (ADR 0427) when its text is taller than its `rows`.

## Extends

- [`UIInputField`](API-Class-UIInputField)

## Constructors

### Constructor

```ts
new UITextArea(): UITextArea;
```

Defined in: [src/engine/ui/components.ts:920](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L920)

#### Returns

`UITextArea`

#### Overrides

[`UIInputField`](API-Class-UIInputField).[`constructor`](API-Class-UIInputField#constructor)

## Properties

### alignContent

```ts
alignContent: UIAlignContent = "stretch";
```

Defined in: [src/engine/ui/components.ts:225](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L225)

How wrapped lines share the space across the direction (only with `flexWrap`).

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`alignContent`](API-Class-UIInputField#aligncontent)

***

### alignItems

```ts
alignItems: UIAlign = "stretch";
```

Defined in: [src/engine/ui/components.ts:150](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L150)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`alignItems`](API-Class-UIInputField#alignitems)

***

### alignSelf

```ts
alignSelf: UIAlignSelf = "auto";
```

Defined in: [src/engine/ui/components.ts:223](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L223)

This element's alignment across its parent's direction; `auto` takes the parent's `alignItems`.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`alignSelf`](API-Class-UIInputField#alignself)

***

### aspectRatio

```ts
aspectRatio: number = 0;
```

Defined in: [src/engine/ui/components.ts:234](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L234)

Width divided by height, kept when only one of them is set (`aspect-ratio: 16 / 9`); 0: none.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`aspectRatio`](API-Class-UIInputField#aspectratio)

***

### backdropBlur

```ts
backdropBlur: number = 0;
```

Defined in: [src/engine/ui/components.ts:372](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L372)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`backdropBlur`](API-Class-UIInputField#backdropblur)

***

### backdropBrightness

```ts
backdropBrightness: number = 1;
```

Defined in: [src/engine/ui/components.ts:373](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L373)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`backdropBrightness`](API-Class-UIInputField#backdropbrightness)

***

### backdropContrast

```ts
backdropContrast: number = 1;
```

Defined in: [src/engine/ui/components.ts:374](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L374)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`backdropContrast`](API-Class-UIInputField#backdropcontrast)

***

### backdropDropShadowBlur

```ts
backdropDropShadowBlur: number = 0;
```

Defined in: [src/engine/ui/components.ts:384](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L384)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`backdropDropShadowBlur`](API-Class-UIInputField#backdropdropshadowblur)

***

### backdropDropShadowColor

```ts
backdropDropShadowColor: Color | null = null;
```

Defined in: [src/engine/ui/components.ts:381](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L381)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`backdropDropShadowColor`](API-Class-UIInputField#backdropdropshadowcolor)

***

### backdropDropShadowOffsetX

```ts
backdropDropShadowOffsetX: number = 0;
```

Defined in: [src/engine/ui/components.ts:382](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L382)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`backdropDropShadowOffsetX`](API-Class-UIInputField#backdropdropshadowoffsetx)

***

### backdropDropShadowOffsetY

```ts
backdropDropShadowOffsetY: number = 0;
```

Defined in: [src/engine/ui/components.ts:383](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L383)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`backdropDropShadowOffsetY`](API-Class-UIInputField#backdropdropshadowoffsety)

***

### backdropGrayscale

```ts
backdropGrayscale: number = 0;
```

Defined in: [src/engine/ui/components.ts:375](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L375)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`backdropGrayscale`](API-Class-UIInputField#backdropgrayscale)

***

### backdropHueRotate

```ts
backdropHueRotate: number = 0;
```

Defined in: [src/engine/ui/components.ts:376](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L376)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`backdropHueRotate`](API-Class-UIInputField#backdrophuerotate)

***

### backdropInvert

```ts
backdropInvert: number = 0;
```

Defined in: [src/engine/ui/components.ts:377](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L377)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`backdropInvert`](API-Class-UIInputField#backdropinvert)

***

### backdropOpacity

```ts
backdropOpacity: number = 1;
```

Defined in: [src/engine/ui/components.ts:378](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L378)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`backdropOpacity`](API-Class-UIInputField#backdropopacity)

***

### backdropSaturate

```ts
backdropSaturate: number = 1;
```

Defined in: [src/engine/ui/components.ts:379](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L379)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`backdropSaturate`](API-Class-UIInputField#backdropsaturate)

***

### backdropSepia

```ts
backdropSepia: number = 0;
```

Defined in: [src/engine/ui/components.ts:380](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L380)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`backdropSepia`](API-Class-UIInputField#backdropsepia)

***

### backgroundColor

```ts
backgroundColor: Color | null = null;
```

Defined in: [src/engine/ui/components.ts:391](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L391)

Null: transparent.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`backgroundColor`](API-Class-UIInputField#backgroundcolor)

***

### backgroundImage

```ts
backgroundImage: string = "";
```

Defined in: [src/engine/ui/components.ts:418](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L418)

Drawn over the background: `url(asset:images/wood.png)` (stretched to the box), `linear-gradient(angle, stops…)`
or `radial-gradient(stops…)` (a circle at the centre), stops being a colour and an optional position in `%`.
A gradient replaces `backgroundColor`. Empty: none.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`backgroundImage`](API-Class-UIInputField#backgroundimage)

***

### borderBottomLeftRadius

```ts
borderBottomLeftRadius: number = -1;
```

Defined in: [src/engine/ui/components.ts:412](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L412)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`borderBottomLeftRadius`](API-Class-UIInputField#borderbottomleftradius)

***

### borderBottomRightRadius

```ts
borderBottomRightRadius: number = -1;
```

Defined in: [src/engine/ui/components.ts:411](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L411)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`borderBottomRightRadius`](API-Class-UIInputField#borderbottomrightradius)

***

### borderBottomWidth

```ts
borderBottomWidth: number | null = null;
```

Defined in: [src/engine/ui/components.ts:401](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L401)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`borderBottomWidth`](API-Class-UIInputField#borderbottomwidth)

***

### borderColor

```ts
borderColor: Color = Color.black;
```

Defined in: [src/engine/ui/components.ts:396](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L396)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`borderColor`](API-Class-UIInputField#bordercolor)

***

### borderLeftWidth

```ts
borderLeftWidth: number | null = null;
```

Defined in: [src/engine/ui/components.ts:402](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L402)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`borderLeftWidth`](API-Class-UIInputField#borderleftwidth)

***

### borderRadius

```ts
borderRadius: number = 0;
```

Defined in: [src/engine/ui/components.ts:393](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L393)

Every corner's radius, for the corners whose own radius below is -1.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`borderRadius`](API-Class-UIInputField#borderradius)

***

### borderRightWidth

```ts
borderRightWidth: number | null = null;
```

Defined in: [src/engine/ui/components.ts:400](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L400)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`borderRightWidth`](API-Class-UIInputField#borderrightwidth)

***

### borderTopLeftRadius

```ts
borderTopLeftRadius: number = -1;
```

Defined in: [src/engine/ui/components.ts:409](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L409)

One corner's radius in UI pixels; -1 (the default) takes `borderRadius`. A stylesheet's `border-radius` with two
to four values sets these, as CSS does (top-left, top-right, bottom-right, bottom-left).

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`borderTopLeftRadius`](API-Class-UIInputField#bordertopleftradius)

***

### borderTopRightRadius

```ts
borderTopRightRadius: number = -1;
```

Defined in: [src/engine/ui/components.ts:410](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L410)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`borderTopRightRadius`](API-Class-UIInputField#bordertoprightradius)

***

### borderTopWidth

```ts
borderTopWidth: number | null = null;
```

Defined in: [src/engine/ui/components.ts:399](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L399)

The border's width on one side (`border-top-width` …). Null (the default): `borderWidth`. Unequal sides draw each side as its own edge.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`borderTopWidth`](API-Class-UIInputField#bordertopwidth)

***

### borderWidth

```ts
borderWidth: number = 0;
```

Defined in: [src/engine/ui/components.ts:395](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L395)

The border's width on every side (`border-width` takes one to four values; `border` a width, `solid` or `none`, and a colour).

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`borderWidth`](API-Class-UIInputField#borderwidth)

***

### bottom

```ts
bottom: UILength = "auto";
```

Defined in: [src/engine/ui/components.ts:164](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L164)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`bottom`](API-Class-UIInputField#bottom)

***

### boxShadowBlur

```ts
boxShadowBlur: number = 0;
```

Defined in: [src/engine/ui/components.ts:429](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L429)

How far the shadow blurs, in UI pixels (CSS's blur radius).

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`boxShadowBlur`](API-Class-UIInputField#boxshadowblur)

***

### boxShadowColor

```ts
boxShadowColor: Color | null = null;
```

Defined in: [src/engine/ui/components.ts:423](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L423)

A shadow under the background, `box-shadow: offset-x offset-y blur colour` in a stylesheet (ADR 0422). It's
drawn by the background, so a panel without a `backgroundColor` or gradient casts none. Null: no shadow.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`boxShadowColor`](API-Class-UIInputField#boxshadowcolor)

***

### boxShadowOffsetX

```ts
boxShadowOffsetX: number = 0;
```

Defined in: [src/engine/ui/components.ts:425](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L425)

The shadow's offset to the right, in UI pixels.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`boxShadowOffsetX`](API-Class-UIInputField#boxshadowoffsetx)

***

### boxShadowOffsetY

```ts
boxShadowOffsetY: number = 0;
```

Defined in: [src/engine/ui/components.ts:427](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L427)

The shadow's offset down, in UI pixels.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`boxShadowOffsetY`](API-Class-UIInputField#boxshadowoffsety)

***

### color

```ts
color: Color = Color.white;
```

Defined in: [src/engine/ui/components.ts:848](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L848)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`color`](API-Class-UIInputField#color)

***

### direction

```ts
direction: UIDirection | null = null;
```

Defined in: [src/engine/ui/components.ts:301](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L301)

ADR 0432: its direction (CSS `direction`, HTML `dir`); null (the default) takes its parent's, and a canvas is `ltr`.
In `rtl` a row lays out from the right and a scroller's horizontal scrolling starts at the right: `scrollX` is 0
there and negative toward the left, as browsers' `scrollLeft`. A text's base direction (its runs' order, `start`/`end` alignment) is its own or an ancestor's `direction` when one is set, else the language's.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`direction`](API-Class-UIInputField#direction)

***

### display

```ts
display: UIDisplay = "flex";
```

Defined in: [src/engine/ui/components.ts:177](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L177)

`none` removes the element and its children from layout, drawing and the pointer, like CSS
`display: none`, while its node stays active (its scripts run, and its state reads as before).
`flex` (the default) lays it out.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`display`](API-Class-UIInputField#display)

***

### draggable

```ts
draggable: boolean = false;
```

Defined in: [src/engine/ui/components.ts:307](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L307)

ADR 0426: a pointer press on it (or inside it) that moves starts a UI drag: `dragstart` on it, `drag` while it
moves, `dragenter`/`dragover`/`dragleave` on the elements under the pointer, `drop` where it's released (if a
`dragover` there was prevented), then `dragend`. HTML's `draggable` attribute.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`draggable`](API-Class-UIInputField#draggable)

***

### filterBlur

```ts
filterBlur: number = 0;
```

Defined in: [src/engine/ui/components.ts:345](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L345)

`blur()`: a Gaussian blur, its standard deviation in UI pixels. 0: none.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`filterBlur`](API-Class-UIInputField#filterblur)

***

### filterBrightness

```ts
filterBrightness: number = 1;
```

Defined in: [src/engine/ui/components.ts:347](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L347)

`brightness()`: 1 as it is, 0 black, above 1 brighter.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`filterBrightness`](API-Class-UIInputField#filterbrightness)

***

### filterContrast

```ts
filterContrast: number = 1;
```

Defined in: [src/engine/ui/components.ts:349](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L349)

`contrast()`: 1 as it is, 0 flat grey.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`filterContrast`](API-Class-UIInputField#filtercontrast)

***

### filterDropShadowBlur

```ts
filterDropShadowBlur: number = 0;
```

Defined in: [src/engine/ui/components.ts:367](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L367)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`filterDropShadowBlur`](API-Class-UIInputField#filterdropshadowblur)

***

### filterDropShadowColor

```ts
filterDropShadowColor: Color | null = null;
```

Defined in: [src/engine/ui/components.ts:363](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L363)

`drop-shadow()`'s colour: a shadow of what's drawn (its shape, not its box). Null: none.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`filterDropShadowColor`](API-Class-UIInputField#filterdropshadowcolor)

***

### filterDropShadowOffsetX

```ts
filterDropShadowOffsetX: number = 0;
```

Defined in: [src/engine/ui/components.ts:365](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L365)

The drop shadow's offset right and down, and its blur, in UI pixels.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`filterDropShadowOffsetX`](API-Class-UIInputField#filterdropshadowoffsetx)

***

### filterDropShadowOffsetY

```ts
filterDropShadowOffsetY: number = 0;
```

Defined in: [src/engine/ui/components.ts:366](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L366)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`filterDropShadowOffsetY`](API-Class-UIInputField#filterdropshadowoffsety)

***

### filterGrayscale

```ts
filterGrayscale: number = 0;
```

Defined in: [src/engine/ui/components.ts:351](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L351)

`grayscale()`: 0 as it is, 1 fully grey.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`filterGrayscale`](API-Class-UIInputField#filtergrayscale)

***

### filterHueRotate

```ts
filterHueRotate: number = 0;
```

Defined in: [src/engine/ui/components.ts:353](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L353)

`hue-rotate()`, in degrees.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`filterHueRotate`](API-Class-UIInputField#filterhuerotate)

***

### filterInvert

```ts
filterInvert: number = 0;
```

Defined in: [src/engine/ui/components.ts:355](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L355)

`invert()`: 0 as it is, 1 inverted.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`filterInvert`](API-Class-UIInputField#filterinvert)

***

### filterOpacity

```ts
filterOpacity: number = 1;
```

Defined in: [src/engine/ui/components.ts:357](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L357)

`opacity()`: like `opacity`, applied as a filter step (after the ones before it). 1 as it is.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`filterOpacity`](API-Class-UIInputField#filteropacity)

***

### filterSaturate

```ts
filterSaturate: number = 1;
```

Defined in: [src/engine/ui/components.ts:359](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L359)

`saturate()`: 1 as it is, 0 grey, above 1 more saturated.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`filterSaturate`](API-Class-UIInputField#filtersaturate)

***

### filterSepia

```ts
filterSepia: number = 0;
```

Defined in: [src/engine/ui/components.ts:361](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L361)

`sepia()`: 0 as it is, 1 fully sepia.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`filterSepia`](API-Class-UIInputField#filtersepia)

***

### flexBasis

```ts
flexBasis: UILength = "auto";
```

Defined in: [src/engine/ui/components.ts:232](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L232)

Its size along the parent's direction before growing and shrinking: pixels, a percentage, or `"auto"` (its `width`/`height`).

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`flexBasis`](API-Class-UIInputField#flexbasis)

***

### flexDirection

```ts
flexDirection: UIFlexDirection = "row";
```

Defined in: [src/engine/ui/components.ts:148](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L148)

How this element lays out its children.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`flexDirection`](API-Class-UIInputField#flexdirection)

***

### flexGrow

```ts
flexGrow: number = 0;
```

Defined in: [src/engine/ui/components.ts:167](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L167)

How much of the parent's free space this element takes, relative to its siblings.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`flexGrow`](API-Class-UIInputField#flexgrow)

***

### flexShrink

```ts
flexShrink: number | null = null;
```

Defined in: [src/engine/ui/components.ts:230](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L230)

How much this element shrinks, relative to its siblings, when they don't fit. Null (the default): its kind's,
as before: text shrinks (and wraps to what's left), other elements keep their size.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`flexShrink`](API-Class-UIInputField#flexshrink)

***

### flexWrap

```ts
flexWrap: UIFlexWrap = "nowrap";
```

Defined in: [src/engine/ui/components.ts:221](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L221)

Whether children that don't fit on one line wrap onto more (`wrap-reverse`: new lines go before the first).

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`flexWrap`](API-Class-UIInputField#flexwrap)

***

### focusable

```ts
focusable: boolean = true;
```

Defined in: [src/engine/ui/components.ts:740](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L740)

False takes it out of focus: navigation skips it and a click doesn't focus it.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`focusable`](API-Class-UIInputField#focusable)

***

### focusColor

```ts
focusColor: Color;
```

Defined in: [src/engine/ui/components.ts:747](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L747)

Drawn while it has focus and the last UI input was navigation, not the pointer.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`focusColor`](API-Class-UIInputField#focuscolor)

***

### font

```ts
font: string = "";
```

Defined in: [src/engine/ui/components.ts:846](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L846)

A font file in the project, as `UIText.font`; empty is the bundled Inter. The text is drawn at weight 400.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`font`](API-Class-UIInputField#font)

***

### fontSize

```ts
fontSize: number = 16;
```

Defined in: [src/engine/ui/components.ts:847](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L847)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`fontSize`](API-Class-UIInputField#fontsize)

***

### gap

```ts
gap: number = 0;
```

Defined in: [src/engine/ui/components.ts:152](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L152)

Space between children.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`gap`](API-Class-UIInputField#gap)

***

### height

```ts
height: UILength = "auto";
```

Defined in: [src/engine/ui/components.ts:159](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L159)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`height`](API-Class-UIInputField#height)

***

### inert

```ts
inert: boolean = false;
```

Defined in: [src/engine/ui/components.ts:198](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L198)

HTML's `inert`: the element and everything inside it are drawn as before but take no part in interaction: the
pointer passes through them (to what's behind), and they can't take focus or be navigated to (focus inside leaves).
Svelte's outros set it on outroing elements.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`inert`](API-Class-UIInputField#inert)

***

### interactable

```ts
interactable: boolean = true;
```

Defined in: [src/engine/ui/components.ts:745](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L745)

False: it ignores the pointer (it still blocks it from the game), can't take focus, and matches `:disabled` (HTML's
`disabled` attribute sets it false). ADR 0428: every control has it (buttons, fields, checkboxes, sliders, selects…).

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`interactable`](API-Class-UIInputField#interactable)

***

### justifyContent

```ts
justifyContent: UIJustify = "flex-start";
```

Defined in: [src/engine/ui/components.ts:149](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L149)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`justifyContent`](API-Class-UIInputField#justifycontent)

***

### left

```ts
left: UILength = "auto";
```

Defined in: [src/engine/ui/components.ts:165](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L165)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`left`](API-Class-UIInputField#left)

***

### margin

```ts
margin: number = 0;
```

Defined in: [src/engine/ui/components.ts:156](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L156)

Space around the element, on every side.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`margin`](API-Class-UIInputField#margin)

***

### marginBottom

```ts
marginBottom: number | null = null;
```

Defined in: [src/engine/ui/components.ts:212](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L212)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`marginBottom`](API-Class-UIInputField#marginbottom)

***

### marginLeft

```ts
marginLeft: number | null = null;
```

Defined in: [src/engine/ui/components.ts:213](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L213)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`marginLeft`](API-Class-UIInputField#marginleft)

***

### marginRight

```ts
marginRight: number | null = null;
```

Defined in: [src/engine/ui/components.ts:211](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L211)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`marginRight`](API-Class-UIInputField#marginright)

***

### marginTop

```ts
marginTop: number | null = null;
```

Defined in: [src/engine/ui/components.ts:210](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L210)

Space around the element on one side (`margin-top` …; the `margin` shorthand takes one to four values). Null: `margin`.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`marginTop`](API-Class-UIInputField#margintop)

***

### max

```ts
max: number | null = null;
```

Defined in: [src/engine/ui/components.ts:864](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L864)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`max`](API-Class-UIInputField#max)

***

### maxHeight

```ts
maxHeight: UILength = "none";
```

Defined in: [src/engine/ui/components.ts:219](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L219)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`maxHeight`](API-Class-UIInputField#maxheight)

***

### maxLength

```ts
maxLength: number = 0;
```

Defined in: [src/engine/ui/components.ts:844](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L844)

0: no limit.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`maxLength`](API-Class-UIInputField#maxlength)

***

### maxWidth

```ts
maxWidth: UILength = "none";
```

Defined in: [src/engine/ui/components.ts:218](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L218)

The largest size layout gives it: pixels, a percentage of the parent, or `"none"` (no maximum).

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`maxWidth`](API-Class-UIInputField#maxwidth)

***

### min

```ts
min: number | null = null;
```

Defined in: [src/engine/ui/components.ts:863](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L863)

ADR 0428, `number` fields: the lowest and highest values the arrow keys step to (null: no limit), and the step.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`min`](API-Class-UIInputField#min)

***

### minHeight

```ts
minHeight: UILength = "auto";
```

Defined in: [src/engine/ui/components.ts:216](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L216)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`minHeight`](API-Class-UIInputField#minheight)

***

### minWidth

```ts
minWidth: UILength = "auto";
```

Defined in: [src/engine/ui/components.ts:215](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L215)

The smallest size layout gives it: pixels, a percentage of the parent, or `"auto"` (no minimum).

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`minWidth`](API-Class-UIInputField#minwidth)

***

### navDown

```ts
navDown: GameObject | null = null;
```

Defined in: [src/engine/ui/components.ts:752](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L752)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`navDown`](API-Class-UIInputField#navdown)

***

### navigation

```ts
navigation: UINavigationMode = "auto";
```

Defined in: [src/engine/ui/components.ts:749](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L749)

`auto`: explicit neighbours, else the nearest element that way; `explicit`: neighbours only; `none`: `navigate` doesn't leave it.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`navigation`](API-Class-UIInputField#navigation)

***

### navLeft

```ts
navLeft: GameObject | null = null;
```

Defined in: [src/engine/ui/components.ts:753](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L753)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`navLeft`](API-Class-UIInputField#navleft)

***

### navRight

```ts
navRight: GameObject | null = null;
```

Defined in: [src/engine/ui/components.ts:754](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L754)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`navRight`](API-Class-UIInputField#navright)

***

### navUp

```ts
navUp: GameObject | null = null;
```

Defined in: [src/engine/ui/components.ts:751](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L751)

Explicit neighbours: where `navigate` up, down, left and right goes from here (null: the search, in `auto`).

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`navUp`](API-Class-UIInputField#navup)

***

### opacity

```ts
opacity: number = 1;
```

Defined in: [src/engine/ui/components.ts:169](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L169)

0..1, multiplied into its children's.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`opacity`](API-Class-UIInputField#opacity)

***

### overflow

```ts
overflow: UIOverflow = "visible";
```

Defined in: [src/engine/ui/components.ts:242](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L242)

`hidden` clips its children to its padding box (inside its border): they are drawn and take the pointer only
there. It also draws them together, at its own place in the order (as an element with a `zIndex` does).
`auto` and `scroll` clip them the same way and scroll them (ADR 0427): by the wheel, a touch or pen drag, the
keyboard, a draggable scrollbar, navigation and `scrollX`/`scrollY`. The stylesheet's `overflow: x y` sets the
two axes (`overflowX`, `overflowY`).

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`overflow`](API-Class-UIInputField#overflow)

***

### overflowX

```ts
overflowX: UIOverflow | null = null;
```

Defined in: [src/engine/ui/components.ts:244](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L244)

ADR 0427: the horizontal axis's overflow (`overflow-x`); null (the default) takes `overflow`.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`overflowX`](API-Class-UIInputField#overflowx)

***

### overflowY

```ts
overflowY: UIOverflow | null = null;
```

Defined in: [src/engine/ui/components.ts:246](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L246)

ADR 0427: the vertical axis's overflow (`overflow-y`); null takes `overflow`.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`overflowY`](API-Class-UIInputField#overflowy)

***

### overscrollBehavior

```ts
overscrollBehavior: UIOverscrollBehavior = "auto";
```

Defined in: [src/engine/ui/components.ts:259](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L259)

ADR 0427: `contain` or `none`: once it can't scroll further, the wheel and drags don't go on to scroll its ancestors.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`overscrollBehavior`](API-Class-UIInputField#overscrollbehavior)

***

### padding

```ts
padding: number = 0;
```

Defined in: [src/engine/ui/components.ts:154](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L154)

Space inside the element, on every side.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`padding`](API-Class-UIInputField#padding)

***

### paddingBottom

```ts
paddingBottom: number | null = null;
```

Defined in: [src/engine/ui/components.ts:207](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L207)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`paddingBottom`](API-Class-UIInputField#paddingbottom)

***

### paddingLeft

```ts
paddingLeft: number | null = null;
```

Defined in: [src/engine/ui/components.ts:208](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L208)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`paddingLeft`](API-Class-UIInputField#paddingleft)

***

### paddingRight

```ts
paddingRight: number | null = null;
```

Defined in: [src/engine/ui/components.ts:206](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L206)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`paddingRight`](API-Class-UIInputField#paddingright)

***

### paddingTop

```ts
paddingTop: number | null = null;
```

Defined in: [src/engine/ui/components.ts:205](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L205)

Space inside the element on one side (`padding-top` …; the `padding` shorthand takes one to four values, as in
CSS). Null (the default): `padding`, the all-sides value.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`paddingTop`](API-Class-UIInputField#paddingtop)

***

### placeholder

```ts
placeholder: string = "";
```

Defined in: [src/engine/ui/components.ts:842](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L842)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`placeholder`](API-Class-UIInputField#placeholder)

***

### placeholderColor

```ts
placeholderColor: Color;
```

Defined in: [src/engine/ui/components.ts:850](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L850)

The placeholder's colour: browsers' default, `darkgray` (#a9a9a9, Chromium's user-agent stylesheet), legible on light and dark fields.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`placeholderColor`](API-Class-UIInputField#placeholdercolor)

***

### placeholderFontStyle

```ts
placeholderFontStyle: UIFontStyle = "normal";
```

Defined in: [src/engine/ui/components.ts:852](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L852)

ADR 0432: the placeholder's slant (`::placeholder`'s `font-style`): `italic` or `oblique` draw it italic.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`placeholderFontStyle`](API-Class-UIInputField#placeholderfontstyle)

***

### positionType

```ts
positionType: UIPositionType = "relative";
```

Defined in: [src/engine/ui/components.ts:161](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L161)

`absolute` takes the element out of its parent's flow, placed by `top/right/bottom/left`.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`positionType`](API-Class-UIInputField#positiontype)

***

### raycastTarget

```ts
raycastTarget: boolean = true;
```

Defined in: [src/engine/ui/components.ts:192](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L192)

Whether the pointer stops at this element, like Unity's `Graphic.raycastTarget` (ADR 0385). True (the default):
a press over it goes to the UI, never to the game (`Input.pointerOverUI` is true), and reaches the button or
input field it's in, if any; over text, an image or a panel outside one, it does nothing. False: the pointer
passes through to whatever is behind it (other UI, or the game). Text, images, buttons and input fields stop
it; a panel only when it draws a background (even a transparent one) or a border, as a panel without either is
a layout box (Unity's empty RectTransform). Children aren't affected: each element has its own.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`raycastTarget`](API-Class-UIInputField#raycasttarget)

***

### right

```ts
right: UILength = "auto";
```

Defined in: [src/engine/ui/components.ts:163](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L163)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`right`](API-Class-UIInputField#right)

***

### rotate

```ts
rotate: number = 0;
```

Defined in: [src/engine/ui/components.ts:328](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L328)

How far it's drawn turned clockwise about its transform origin, in degrees (`rotate: 45deg`, `0.25turn`, `1rad`).

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`rotate`](API-Class-UIInputField#rotate)

***

### rows

```ts
rows: number = 2;
```

Defined in: [src/engine/ui/components.ts:916](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L916)

Its height in lines when `height` is `auto`.

***

### scaleX

```ts
scaleX: number = 1;
```

Defined in: [src/engine/ui/components.ts:325](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L325)

How much it's drawn stretched across (`scale: 2` sets both; `scale: 2 1` each), about its transform origin. 1: as laid out.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`scaleX`](API-Class-UIInputField#scalex)

***

### scaleY

```ts
scaleY: number = 1;
```

Defined in: [src/engine/ui/components.ts:326](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L326)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`scaleY`](API-Class-UIInputField#scaley)

***

### scrollbarGutter

```ts
scrollbarGutter: UIScrollbarGutter = "auto";
```

Defined in: [src/engine/ui/components.ts:271](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L271)

ADR 0432: whether the vertical scrollbar's space is kept (`scrollbar-gutter`): `auto` draws the bar over the content;
`stable` (on an element that clips) reserves it beside the padding box, on the bar's side, whether or not the bar
shows, so `clientWidth` is smaller and the content doesn't move when it appears; `stable both-edges` on both sides.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`scrollbarGutter`](API-Class-UIInputField#scrollbargutter)

***

### scrollbarThumbColor

```ts
scrollbarThumbColor: Color | null = null;
```

Defined in: [src/engine/ui/components.ts:263](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L263)

ADR 0427: its scrollbars' thumb colour (`scrollbar-color: thumb track`); null: the default, a light grey.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`scrollbarThumbColor`](API-Class-UIInputField#scrollbarthumbcolor)

***

### scrollbarTrackColor

```ts
scrollbarTrackColor: Color | null = null;
```

Defined in: [src/engine/ui/components.ts:265](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L265)

ADR 0427: its scrollbars' track colour; null: the default, a faint dark strip.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`scrollbarTrackColor`](API-Class-UIInputField#scrollbartrackcolor)

***

### scrollbarWidth

```ts
scrollbarWidth: UIScrollbarWidth = "auto";
```

Defined in: [src/engine/ui/components.ts:261](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L261)

ADR 0427: its scrollbars' thickness (`scrollbar-width`): `auto`, `thin` or `none`.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`scrollbarWidth`](API-Class-UIInputField#scrollbarwidth)

***

### scrollBehavior

```ts
scrollBehavior: UIScrollBehavior = "auto";
```

Defined in: [src/engine/ui/components.ts:257](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L257)

ADR 0427: `smooth` animates scripted scrolling (`scrollTo`, `scrollBy`, `scrollIntoView` and navigation's); `auto` jumps.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`scrollBehavior`](API-Class-UIInputField#scrollbehavior)

***

### scrollMarginBottom

```ts
scrollMarginBottom: number = 0;
```

Defined in: [src/engine/ui/components.ts:294](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L294)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`scrollMarginBottom`](API-Class-UIInputField#scrollmarginbottom)

***

### scrollMarginLeft

```ts
scrollMarginLeft: number = 0;
```

Defined in: [src/engine/ui/components.ts:295](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L295)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`scrollMarginLeft`](API-Class-UIInputField#scrollmarginleft)

***

### scrollMarginRight

```ts
scrollMarginRight: number = 0;
```

Defined in: [src/engine/ui/components.ts:293](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L293)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`scrollMarginRight`](API-Class-UIInputField#scrollmarginright)

***

### scrollMarginTop

```ts
scrollMarginTop: number = 0;
```

Defined in: [src/engine/ui/components.ts:292](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L292)

ADR 0432: this element's snap area outset from its border box (`scroll-margin`), UI pixels per side.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`scrollMarginTop`](API-Class-UIInputField#scrollmargintop)

***

### scrollPaddingBottom

```ts
scrollPaddingBottom: number = 0;
```

Defined in: [src/engine/ui/components.ts:289](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L289)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`scrollPaddingBottom`](API-Class-UIInputField#scrollpaddingbottom)

***

### scrollPaddingLeft

```ts
scrollPaddingLeft: number = 0;
```

Defined in: [src/engine/ui/components.ts:290](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L290)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`scrollPaddingLeft`](API-Class-UIInputField#scrollpaddingleft)

***

### scrollPaddingRight

```ts
scrollPaddingRight: number = 0;
```

Defined in: [src/engine/ui/components.ts:288](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L288)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`scrollPaddingRight`](API-Class-UIInputField#scrollpaddingright)

***

### scrollPaddingTop

```ts
scrollPaddingTop: number = 0;
```

Defined in: [src/engine/ui/components.ts:287](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L287)

ADR 0432: a scroller's snapport inset from its padding box (`scroll-padding`), UI pixels per side.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`scrollPaddingTop`](API-Class-UIInputField#scrollpaddingtop)

***

### scrollSnapAlignBlock

```ts
scrollSnapAlignBlock: UIScrollSnapAlign = "none";
```

Defined in: [src/engine/ui/components.ts:281](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L281)

ADR 0432: how this element lines up in its scroller when snapped, vertically (`scroll-snap-align`'s first value).

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`scrollSnapAlignBlock`](API-Class-UIInputField#scrollsnapalignblock)

***

### scrollSnapAlignInline

```ts
scrollSnapAlignInline: UIScrollSnapAlign = "none";
```

Defined in: [src/engine/ui/components.ts:283](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L283)

ADR 0432: …and horizontally (`scroll-snap-align`'s second value; one value sets both).

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`scrollSnapAlignInline`](API-Class-UIInputField#scrollsnapaligninline)

***

### scrollSnapAxis

```ts
scrollSnapAxis: UIScrollSnapAxis = "none";
```

Defined in: [src/engine/ui/components.ts:277](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L277)

ADR 0432: CSS Scroll Snap on a scroller (`scroll-snap-type: <axis> [mandatory | proximity]`): the axes it snaps
on. After the wheel settles, a touch drag's momentum, keys, `scrollTo`/`scrollBy`, `scrollIntoView` and
navigation, it rests where a descendant's `scroll-snap-align` says; after a layout change it snaps again.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`scrollSnapAxis`](API-Class-UIInputField#scrollsnapaxis)

***

### scrollSnapStop

```ts
scrollSnapStop: UIScrollSnapStop = "normal";
```

Defined in: [src/engine/ui/components.ts:285](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L285)

ADR 0432: `always`: a scroll gesture stops at this element's snap position rather than passing over it.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`scrollSnapStop`](API-Class-UIInputField#scrollsnapstop)

***

### scrollSnapStrictness

```ts
scrollSnapStrictness: UIScrollSnapStrictness = "proximity";
```

Defined in: [src/engine/ui/components.ts:279](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L279)

ADR 0432: `mandatory` always rests on a snap position; `proximity` (the default) only near one.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`scrollSnapStrictness`](API-Class-UIInputField#scrollsnapstrictness)

***

### scrollX

```ts
scrollX: number = 0;
```

Defined in: [src/engine/ui/components.ts:254](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L254)

ADR 0427: how far its content is scrolled right and down, in UI pixels (`scrollLeft`/`scrollTop` on the web).
Scripts write them; the UI core keeps them between 0 and how far the content reaches past its padding box, at
each layout. Only an element that clips (`overflow` other than `visible`) scrolls. ADR 0432: an axis whose content
starts at its far end (`row-reverse`, `column-reverse`, `direction: rtl`) is 0 showing that end and negative
toward the other, as CSSOM's offsets are.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`scrollX`](API-Class-UIInputField#scrollx)

***

### scrollY

```ts
scrollY: number = 0;
```

Defined in: [src/engine/ui/components.ts:255](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L255)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`scrollY`](API-Class-UIInputField#scrolly)

***

### selectionBackgroundColor

```ts
selectionBackgroundColor: Color | null = null;
```

Defined in: [src/engine/ui/components.ts:856](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L856)

ADR 0432: painted behind selected text while typing (`::selection`'s `background-color`); null: the default highlight.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`selectionBackgroundColor`](API-Class-UIInputField#selectionbackgroundcolor)

***

### selectionColor

```ts
selectionColor: Color | null = null;
```

Defined in: [src/engine/ui/components.ts:854](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L854)

ADR 0432: selected text's colour while typing (`::selection`'s `color`); null keeps the text's.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`selectionColor`](API-Class-UIInputField#selectioncolor)

***

### step

```ts
step: number = 1;
```

Defined in: [src/engine/ui/components.ts:865](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L865)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`step`](API-Class-UIInputField#step)

***

### top

```ts
top: UILength = "auto";
```

Defined in: [src/engine/ui/components.ts:162](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L162)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`top`](API-Class-UIInputField#top)

***

### transformMatrix

```ts
transformMatrix: string = "";
```

Defined in: [src/engine/ui/components.ts:340](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L340)

ADR 0430: a full 2D matrix applied after translate, rotate and scale, as `matrix(a, b, c, d, e, f)` (pixels); "" (the
default) for none. A stylesheet's `transform` list that doesn't fold into the three (one with `skew()`, `skewX()`,
`skewY()` or `matrix()`, or a rotation after an unequal scale) sets it. It animates as CSS interpolates matrices.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`transformMatrix`](API-Class-UIInputField#transformmatrix)

***

### transformOriginX

```ts
transformOriginX: UILength = "50%";
```

Defined in: [src/engine/ui/components.ts:333](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L333)

The point it turns and scales about, across its own box: pixels from its left edge, or a percentage of its width
(`transform-origin: left top`, `25% 75%`, `10px 4px`). Default: the middle.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`transformOriginX`](API-Class-UIInputField#transformoriginx)

***

### transformOriginY

```ts
transformOriginY: UILength = "50%";
```

Defined in: [src/engine/ui/components.ts:334](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L334)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`transformOriginY`](API-Class-UIInputField#transformoriginy)

***

### translateX

```ts
translateX: UILength = "0";
```

Defined in: [src/engine/ui/components.ts:321](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L321)

How far the element is drawn moved right: pixels, or a percentage of its own width (`"50%"`). A stylesheet's
`translate: x y` or `transform: translate(x, y)` sets it with `translateY`. (The `translate` attribute stays
HTML's localisation marker: in markup write `transform="translate(…)"` or `translate-x`.)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`translateX`](API-Class-UIInputField#translatex)

***

### translateY

```ts
translateY: UILength = "0";
```

Defined in: [src/engine/ui/components.ts:323](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L323)

How far it's drawn moved down: pixels, or a percentage of its own height.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`translateY`](API-Class-UIInputField#translatey)

***

### type

```ts
type: UIInputType = "text";
```

Defined in: [src/engine/ui/components.ts:861](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L861)

ADR 0428: `text`; `password`, drawn as dots; or `number`, whose arrow keys (while typing) step `value` by `step`
between `min` and `max`. The value stays text, as on the web.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`type`](API-Class-UIInputField#type)

***

### value

```ts
value: string = "";
```

Defined in: [src/engine/ui/components.ts:841](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L841)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`value`](API-Class-UIInputField#value)

***

### verticalAlign

```ts
verticalAlign: UIVerticalAlign = "baseline";
```

Defined in: [src/engine/ui/components.ts:183](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L183)

Its place on a text's line (`vertical-align`), as an inline run or (ADR 0432) an atomic inline box: `sub` and `super`
lower and raise its baseline; `middle`, `top`, `bottom`, `text-top`, `text-bottom` align its box. Outside a text it
does nothing.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`verticalAlign`](API-Class-UIInputField#verticalalign)

***

### visible

```ts
visible: boolean = true;
```

Defined in: [src/engine/ui/components.ts:171](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L171)

False hides the element and its children but keeps its space (a disabled component or inactive node takes none).

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`visible`](API-Class-UIInputField#visible)

***

### width

```ts
width: UILength = "auto";
```

Defined in: [src/engine/ui/components.ts:158](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L158)

Pixels (`120`), a percentage of the parent (`"50%"`) or `"auto"` (sized by its content).

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`width`](API-Class-UIInputField#width)

***

### wrap

```ts
wrap: UITextAreaWrap = "soft";
```

Defined in: [src/engine/ui/components.ts:918](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L918)

`soft`: lines wrap at its width; `off`: only at line breaks.

***

### zIndex

```ts
zIndex: number = 0;
```

Defined in: [src/engine/ui/components.ts:312](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L312)

Draw and pointer order among its siblings (higher on top, then document order), as in CSS. A non-zero value
draws the element and its children together, ordered within it.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`zIndex`](API-Class-UIInputField#zindex)

## Accessors

### changed

#### Get Signature

```ts
get changed(): boolean;
```

Defined in: [src/engine/ui/components.ts:777](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L777)

ADR 0428: true for the one frame the player changed it (typed, toggled, dragged, chose), in every phase of that frame; a script's write never counts.

##### Returns

`boolean`

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`changed`](API-Class-UIInputField#changed)

***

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

[`UIInputField`](API-Class-UIInputField).[`enabled`](API-Class-UIInputField#enabled)

***

### focused

#### Get Signature

```ts
get focused(): boolean;
```

Defined in: [src/engine/ui/components.ts:882](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L882)

True while it has focus. Set it to focus the field and start typing in it (as a click does), or to
unfocus it; one element in a World has focus, so focusing one unfocuses the others.

##### Returns

`boolean`

#### Set Signature

```ts
set focused(value): void;
```

Defined in: [src/engine/ui/components.ts:886](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L886)

True while it has focus (a click, a script or navigation gave it). Set it to focus or unfocus it.

##### Parameters

###### value

`boolean`

##### Returns

`void`

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`focused`](API-Class-UIInputField#focused)

***

### focusedChanged

#### Get Signature

```ts
get focusedChanged(): boolean;
```

Defined in: [src/engine/ui/components.ts:770](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L770)

True for the one frame the player (the pointer or navigation) gave it focus or took it away, in every phase of that frame.

##### Returns

`boolean`

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`focusedChanged`](API-Class-UIInputField#focusedchanged)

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

[`UIInputField`](API-Class-UIInputField).[`gameObject`](API-Class-UIInputField#gameobject)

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

[`UIInputField`](API-Class-UIInputField).[`isActiveAndEnabled`](API-Class-UIInputField#isactiveandenabled)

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

[`UIInputField`](API-Class-UIInputField).[`node`](API-Class-UIInputField#node)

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

[`UIInputField`](API-Class-UIInputField).[`owner`](API-Class-UIInputField#owner)

***

### submitted

#### Get Signature

```ts
get submitted(): boolean;
```

Defined in: [src/engine/ui/components.ts:899](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L899)

True for the one frame Enter was pressed in the field while typing (never in a `UITextArea`, where Enter starts a line).

##### Returns

`boolean`

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`submitted`](API-Class-UIInputField#submitted)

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

[`UIInputField`](API-Class-UIInputField).[`time`](API-Class-UIInputField#time)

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

[`UIInputField`](API-Class-UIInputField).[`transform`](API-Class-UIInputField#transform)

***

### typing

#### Get Signature

```ts
get typing(): boolean;
```

Defined in: [src/engine/ui/components.ts:894](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L894)

True while it takes the keyboard: from a click, a script's `focused = true` or `submit`, until Escape, Tab or navigation leaves it.

##### Returns

`boolean`

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`typing`](API-Class-UIInputField#typing)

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

[`UIInputField`](API-Class-UIInputField).[`world`](API-Class-UIInputField#world)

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

[`UIInputField`](API-Class-UIInputField).[`instantiate`](API-Class-UIInputField#instantiate)
