# Class: UITextArea

Defined in: [src/engine/ui/components.ts:912](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L912)

ADR 0428: a multi-line text field (HTML's `<textarea>`): an input field whose Enter starts a new line, whose text
wraps at its width (`wrap` `soft`) and which scrolls (ADR 0427) when its text is taller than its `rows`.

## Extends

- [`UIInputField`](API-Class-UIInputField)

## Constructors

### Constructor

```ts
new UITextArea(): UITextArea;
```

Defined in: [src/engine/ui/components.ts:918](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L918)

#### Returns

`UITextArea`

#### Overrides

[`UIInputField`](API-Class-UIInputField).[`constructor`](API-Class-UIInputField#constructor)

## Properties

### alignContent

```ts
alignContent: UIAlignContent = "stretch";
```

Defined in: [src/engine/ui/components.ts:230](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L230)

How wrapped lines share the space across the direction (only with `flexWrap`).

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`alignContent`](API-Class-UIInputField#aligncontent)

***

### alignItems

```ts
alignItems: UIAlign = "stretch";
```

Defined in: [src/engine/ui/components.ts:148](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L148)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`alignItems`](API-Class-UIInputField#alignitems)

***

### alignSelf

```ts
alignSelf: UIAlignSelf = "auto";
```

Defined in: [src/engine/ui/components.ts:228](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L228)

This element's alignment across its parent's direction; `auto` takes the parent's `alignItems`.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`alignSelf`](API-Class-UIInputField#alignself)

***

### aspectRatio

```ts
aspectRatio: number = 0;
```

Defined in: [src/engine/ui/components.ts:239](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L239)

Width divided by height, kept when only one of them is set (`aspect-ratio: 16 / 9`); 0: none.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`aspectRatio`](API-Class-UIInputField#aspectratio)

***

### backdropBlur

```ts
backdropBlur: number = 0;
```

Defined in: [src/engine/ui/components.ts:377](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L377)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`backdropBlur`](API-Class-UIInputField#backdropblur)

***

### backdropBrightness

```ts
backdropBrightness: number = 1;
```

Defined in: [src/engine/ui/components.ts:378](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L378)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`backdropBrightness`](API-Class-UIInputField#backdropbrightness)

***

### backdropContrast

```ts
backdropContrast: number = 1;
```

Defined in: [src/engine/ui/components.ts:379](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L379)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`backdropContrast`](API-Class-UIInputField#backdropcontrast)

***

### backdropDropShadowBlur

```ts
backdropDropShadowBlur: number = 0;
```

Defined in: [src/engine/ui/components.ts:389](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L389)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`backdropDropShadowBlur`](API-Class-UIInputField#backdropdropshadowblur)

***

### backdropDropShadowColor

```ts
backdropDropShadowColor: Color | null = null;
```

Defined in: [src/engine/ui/components.ts:386](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L386)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`backdropDropShadowColor`](API-Class-UIInputField#backdropdropshadowcolor)

***

### backdropDropShadowOffsetX

```ts
backdropDropShadowOffsetX: number = 0;
```

Defined in: [src/engine/ui/components.ts:387](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L387)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`backdropDropShadowOffsetX`](API-Class-UIInputField#backdropdropshadowoffsetx)

***

### backdropDropShadowOffsetY

```ts
backdropDropShadowOffsetY: number = 0;
```

Defined in: [src/engine/ui/components.ts:388](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L388)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`backdropDropShadowOffsetY`](API-Class-UIInputField#backdropdropshadowoffsety)

***

### backdropGrayscale

```ts
backdropGrayscale: number = 0;
```

Defined in: [src/engine/ui/components.ts:380](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L380)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`backdropGrayscale`](API-Class-UIInputField#backdropgrayscale)

***

### backdropHueRotate

```ts
backdropHueRotate: number = 0;
```

Defined in: [src/engine/ui/components.ts:381](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L381)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`backdropHueRotate`](API-Class-UIInputField#backdrophuerotate)

***

### backdropInvert

```ts
backdropInvert: number = 0;
```

Defined in: [src/engine/ui/components.ts:382](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L382)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`backdropInvert`](API-Class-UIInputField#backdropinvert)

***

### backdropOpacity

```ts
backdropOpacity: number = 1;
```

Defined in: [src/engine/ui/components.ts:383](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L383)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`backdropOpacity`](API-Class-UIInputField#backdropopacity)

***

### backdropSaturate

```ts
backdropSaturate: number = 1;
```

Defined in: [src/engine/ui/components.ts:384](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L384)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`backdropSaturate`](API-Class-UIInputField#backdropsaturate)

***

### backdropSepia

```ts
backdropSepia: number = 0;
```

Defined in: [src/engine/ui/components.ts:385](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L385)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`backdropSepia`](API-Class-UIInputField#backdropsepia)

***

### backgroundColor

```ts
backgroundColor: Color | null = null;
```

Defined in: [src/engine/ui/components.ts:396](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L396)

Null: transparent.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`backgroundColor`](API-Class-UIInputField#backgroundcolor)

***

### backgroundImage

```ts
backgroundImage: string = "";
```

Defined in: [src/engine/ui/components.ts:423](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L423)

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

Defined in: [src/engine/ui/components.ts:417](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L417)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`borderBottomLeftRadius`](API-Class-UIInputField#borderbottomleftradius)

***

### borderBottomRightRadius

```ts
borderBottomRightRadius: number = -1;
```

Defined in: [src/engine/ui/components.ts:416](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L416)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`borderBottomRightRadius`](API-Class-UIInputField#borderbottomrightradius)

***

### borderBottomWidth

```ts
borderBottomWidth: number | null = null;
```

Defined in: [src/engine/ui/components.ts:406](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L406)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`borderBottomWidth`](API-Class-UIInputField#borderbottomwidth)

***

### borderColor

```ts
borderColor: Color = Color.black;
```

Defined in: [src/engine/ui/components.ts:401](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L401)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`borderColor`](API-Class-UIInputField#bordercolor)

***

### borderLeftWidth

```ts
borderLeftWidth: number | null = null;
```

Defined in: [src/engine/ui/components.ts:407](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L407)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`borderLeftWidth`](API-Class-UIInputField#borderleftwidth)

***

### borderRadius

```ts
borderRadius: number = 0;
```

Defined in: [src/engine/ui/components.ts:398](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L398)

Every corner's radius, for the corners whose own radius below is -1.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`borderRadius`](API-Class-UIInputField#borderradius)

***

### borderRightWidth

```ts
borderRightWidth: number | null = null;
```

Defined in: [src/engine/ui/components.ts:405](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L405)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`borderRightWidth`](API-Class-UIInputField#borderrightwidth)

***

### borderTopLeftRadius

```ts
borderTopLeftRadius: number = -1;
```

Defined in: [src/engine/ui/components.ts:414](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L414)

One corner's radius in UI pixels; -1 (the default) takes `borderRadius`. A stylesheet's `border-radius` with two
to four values sets these, as CSS does (top-left, top-right, bottom-right, bottom-left).

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`borderTopLeftRadius`](API-Class-UIInputField#bordertopleftradius)

***

### borderTopRightRadius

```ts
borderTopRightRadius: number = -1;
```

Defined in: [src/engine/ui/components.ts:415](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L415)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`borderTopRightRadius`](API-Class-UIInputField#bordertoprightradius)

***

### borderTopWidth

```ts
borderTopWidth: number | null = null;
```

Defined in: [src/engine/ui/components.ts:404](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L404)

The border's width on one side (`border-top-width` …). Null (the default): `borderWidth`. Unequal sides draw each side as its own edge.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`borderTopWidth`](API-Class-UIInputField#bordertopwidth)

***

### borderWidth

```ts
borderWidth: number = 0;
```

Defined in: [src/engine/ui/components.ts:400](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L400)

The border's width on every side (`border-width` takes one to four values; `border` a width, `solid` or `none`, and a colour).

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`borderWidth`](API-Class-UIInputField#borderwidth)

***

### bottom

```ts
bottom: UILength = "auto";
```

Defined in: [src/engine/ui/components.ts:162](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L162)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`bottom`](API-Class-UIInputField#bottom)

***

### boxShadowBlur

```ts
boxShadowBlur: number = 0;
```

Defined in: [src/engine/ui/components.ts:434](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L434)

How far the shadow blurs, in UI pixels (CSS's blur radius).

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`boxShadowBlur`](API-Class-UIInputField#boxshadowblur)

***

### boxShadowColor

```ts
boxShadowColor: Color | null = null;
```

Defined in: [src/engine/ui/components.ts:428](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L428)

A shadow under the background, `box-shadow: offset-x offset-y blur colour` in a stylesheet (ADR 0422). It's
drawn by the background, so a panel without a `backgroundColor` or gradient casts none. Null: no shadow.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`boxShadowColor`](API-Class-UIInputField#boxshadowcolor)

***

### boxShadowOffsetX

```ts
boxShadowOffsetX: number = 0;
```

Defined in: [src/engine/ui/components.ts:430](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L430)

The shadow's offset to the right, in UI pixels.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`boxShadowOffsetX`](API-Class-UIInputField#boxshadowoffsetx)

***

### boxShadowOffsetY

```ts
boxShadowOffsetY: number = 0;
```

Defined in: [src/engine/ui/components.ts:432](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L432)

The shadow's offset down, in UI pixels.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`boxShadowOffsetY`](API-Class-UIInputField#boxshadowoffsety)

***

### color

```ts
color: Color = Color.white;
```

Defined in: [src/engine/ui/components.ts:846](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L846)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`color`](API-Class-UIInputField#color)

***

### direction

```ts
direction: UIDirection | null = null;
```

Defined in: [src/engine/ui/components.ts:306](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L306)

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

Defined in: [src/engine/ui/components.ts:175](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L175)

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

Defined in: [src/engine/ui/components.ts:312](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L312)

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

Defined in: [src/engine/ui/components.ts:350](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L350)

`blur()`: a Gaussian blur, its standard deviation in UI pixels. 0: none.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`filterBlur`](API-Class-UIInputField#filterblur)

***

### filterBrightness

```ts
filterBrightness: number = 1;
```

Defined in: [src/engine/ui/components.ts:352](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L352)

`brightness()`: 1 as it is, 0 black, above 1 brighter.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`filterBrightness`](API-Class-UIInputField#filterbrightness)

***

### filterContrast

```ts
filterContrast: number = 1;
```

Defined in: [src/engine/ui/components.ts:354](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L354)

`contrast()`: 1 as it is, 0 flat grey.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`filterContrast`](API-Class-UIInputField#filtercontrast)

***

### filterDropShadowBlur

```ts
filterDropShadowBlur: number = 0;
```

Defined in: [src/engine/ui/components.ts:372](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L372)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`filterDropShadowBlur`](API-Class-UIInputField#filterdropshadowblur)

***

### filterDropShadowColor

```ts
filterDropShadowColor: Color | null = null;
```

Defined in: [src/engine/ui/components.ts:368](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L368)

`drop-shadow()`'s colour: a shadow of what's drawn (its shape, not its box). Null: none.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`filterDropShadowColor`](API-Class-UIInputField#filterdropshadowcolor)

***

### filterDropShadowOffsetX

```ts
filterDropShadowOffsetX: number = 0;
```

Defined in: [src/engine/ui/components.ts:370](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L370)

The drop shadow's offset right and down, and its blur, in UI pixels.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`filterDropShadowOffsetX`](API-Class-UIInputField#filterdropshadowoffsetx)

***

### filterDropShadowOffsetY

```ts
filterDropShadowOffsetY: number = 0;
```

Defined in: [src/engine/ui/components.ts:371](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L371)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`filterDropShadowOffsetY`](API-Class-UIInputField#filterdropshadowoffsety)

***

### filterGrayscale

```ts
filterGrayscale: number = 0;
```

Defined in: [src/engine/ui/components.ts:356](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L356)

`grayscale()`: 0 as it is, 1 fully grey.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`filterGrayscale`](API-Class-UIInputField#filtergrayscale)

***

### filterHueRotate

```ts
filterHueRotate: number = 0;
```

Defined in: [src/engine/ui/components.ts:358](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L358)

`hue-rotate()`, in degrees.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`filterHueRotate`](API-Class-UIInputField#filterhuerotate)

***

### filterInvert

```ts
filterInvert: number = 0;
```

Defined in: [src/engine/ui/components.ts:360](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L360)

`invert()`: 0 as it is, 1 inverted.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`filterInvert`](API-Class-UIInputField#filterinvert)

***

### filterOpacity

```ts
filterOpacity: number = 1;
```

Defined in: [src/engine/ui/components.ts:362](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L362)

`opacity()`: like `opacity`, applied as a filter step (after the ones before it). 1 as it is.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`filterOpacity`](API-Class-UIInputField#filteropacity)

***

### filterSaturate

```ts
filterSaturate: number = 1;
```

Defined in: [src/engine/ui/components.ts:364](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L364)

`saturate()`: 1 as it is, 0 grey, above 1 more saturated.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`filterSaturate`](API-Class-UIInputField#filtersaturate)

***

### filterSepia

```ts
filterSepia: number = 0;
```

Defined in: [src/engine/ui/components.ts:366](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L366)

`sepia()`: 0 as it is, 1 fully sepia.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`filterSepia`](API-Class-UIInputField#filtersepia)

***

### flexBasis

```ts
flexBasis: UILength = "auto";
```

Defined in: [src/engine/ui/components.ts:237](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L237)

Its size along the parent's direction before growing and shrinking: pixels, a percentage, or `"auto"` (its `width`/`height`).

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`flexBasis`](API-Class-UIInputField#flexbasis)

***

### flexDirection

```ts
flexDirection: UIFlexDirection = "row";
```

Defined in: [src/engine/ui/components.ts:146](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L146)

How this element lays out its children.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`flexDirection`](API-Class-UIInputField#flexdirection)

***

### flexGrow

```ts
flexGrow: number = 0;
```

Defined in: [src/engine/ui/components.ts:165](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L165)

How much of the parent's free space this element takes, relative to its siblings.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`flexGrow`](API-Class-UIInputField#flexgrow)

***

### flexShrink

```ts
flexShrink: number | null = null;
```

Defined in: [src/engine/ui/components.ts:235](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L235)

How much this element shrinks, relative to its siblings, when they don't fit. Null (the default): its kind's,
as before: text shrinks (and wraps to what's left), other elements keep their size.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`flexShrink`](API-Class-UIInputField#flexshrink)

***

### flexWrap

```ts
flexWrap: UIFlexWrap = "nowrap";
```

Defined in: [src/engine/ui/components.ts:226](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L226)

Whether children that don't fit on one line wrap onto more (`wrap-reverse`: new lines go before the first).

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`flexWrap`](API-Class-UIInputField#flexwrap)

***

### focusable

```ts
focusable: boolean = true;
```

Defined in: [src/engine/ui/components.ts:738](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L738)

False takes it out of focus: navigation skips it and a click doesn't focus it.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`focusable`](API-Class-UIInputField#focusable)

***

### focusColor

```ts
focusColor: Color;
```

Defined in: [src/engine/ui/components.ts:745](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L745)

Drawn while it has focus and the last UI input was navigation, not the pointer.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`focusColor`](API-Class-UIInputField#focuscolor)

***

### font

```ts
font: string = "";
```

Defined in: [src/engine/ui/components.ts:844](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L844)

A font file in the project, as `UIText.font`; empty is the bundled Inter. The text is drawn at weight 400.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`font`](API-Class-UIInputField#font)

***

### fontSize

```ts
fontSize: number = 16;
```

Defined in: [src/engine/ui/components.ts:845](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L845)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`fontSize`](API-Class-UIInputField#fontsize)

***

### gap

```ts
gap: number = 0;
```

Defined in: [src/engine/ui/components.ts:150](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L150)

Space between children.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`gap`](API-Class-UIInputField#gap)

***

### height

```ts
height: UILength = "auto";
```

Defined in: [src/engine/ui/components.ts:157](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L157)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`height`](API-Class-UIInputField#height)

***

### inert

```ts
inert: boolean = false;
```

Defined in: [src/engine/ui/components.ts:203](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L203)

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

Defined in: [src/engine/ui/components.ts:743](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L743)

False: it ignores the pointer (it still blocks it from the game), can't take focus, and matches `:disabled` (HTML's
`disabled` attribute sets it false). ADR 0428: every control has it (buttons, fields, checkboxes, sliders, selects…).

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`interactable`](API-Class-UIInputField#interactable)

***

### justifyContent

```ts
justifyContent: UIJustify = "flex-start";
```

Defined in: [src/engine/ui/components.ts:147](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L147)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`justifyContent`](API-Class-UIInputField#justifycontent)

***

### left

```ts
left: UILength = "auto";
```

Defined in: [src/engine/ui/components.ts:163](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L163)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`left`](API-Class-UIInputField#left)

***

### margin

```ts
margin: number = 0;
```

Defined in: [src/engine/ui/components.ts:154](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L154)

Space around the element, on every side.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`margin`](API-Class-UIInputField#margin)

***

### marginBottom

```ts
marginBottom: number | null = null;
```

Defined in: [src/engine/ui/components.ts:217](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L217)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`marginBottom`](API-Class-UIInputField#marginbottom)

***

### marginLeft

```ts
marginLeft: number | null = null;
```

Defined in: [src/engine/ui/components.ts:218](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L218)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`marginLeft`](API-Class-UIInputField#marginleft)

***

### marginRight

```ts
marginRight: number | null = null;
```

Defined in: [src/engine/ui/components.ts:216](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L216)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`marginRight`](API-Class-UIInputField#marginright)

***

### marginTop

```ts
marginTop: number | null = null;
```

Defined in: [src/engine/ui/components.ts:215](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L215)

Space around the element on one side (`margin-top` …; the `margin` shorthand takes one to four values). Null: `margin`.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`marginTop`](API-Class-UIInputField#margintop)

***

### max

```ts
max: number | null = null;
```

Defined in: [src/engine/ui/components.ts:862](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L862)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`max`](API-Class-UIInputField#max)

***

### maxHeight

```ts
maxHeight: UILength = "none";
```

Defined in: [src/engine/ui/components.ts:224](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L224)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`maxHeight`](API-Class-UIInputField#maxheight)

***

### maxLength

```ts
maxLength: number = 0;
```

Defined in: [src/engine/ui/components.ts:842](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L842)

0: no limit.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`maxLength`](API-Class-UIInputField#maxlength)

***

### maxWidth

```ts
maxWidth: UILength = "none";
```

Defined in: [src/engine/ui/components.ts:223](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L223)

The largest size layout gives it: pixels, a percentage of the parent, or `"none"` (no maximum).

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`maxWidth`](API-Class-UIInputField#maxwidth)

***

### min

```ts
min: number | null = null;
```

Defined in: [src/engine/ui/components.ts:861](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L861)

ADR 0428, `number` fields: the lowest and highest values the arrow keys step to (null: no limit), and the step.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`min`](API-Class-UIInputField#min)

***

### minHeight

```ts
minHeight: UILength = "auto";
```

Defined in: [src/engine/ui/components.ts:221](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L221)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`minHeight`](API-Class-UIInputField#minheight)

***

### minWidth

```ts
minWidth: UILength = "auto";
```

Defined in: [src/engine/ui/components.ts:220](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L220)

The smallest size layout gives it: pixels, a percentage of the parent, or `"auto"` (no minimum).

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`minWidth`](API-Class-UIInputField#minwidth)

***

### navDown

```ts
navDown: GameObject | null = null;
```

Defined in: [src/engine/ui/components.ts:750](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L750)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`navDown`](API-Class-UIInputField#navdown)

***

### navigation

```ts
navigation: UINavigationMode = "auto";
```

Defined in: [src/engine/ui/components.ts:747](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L747)

`auto`: explicit neighbours, else the nearest element that way; `explicit`: neighbours only; `none`: `navigate` doesn't leave it.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`navigation`](API-Class-UIInputField#navigation)

***

### navLeft

```ts
navLeft: GameObject | null = null;
```

Defined in: [src/engine/ui/components.ts:751](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L751)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`navLeft`](API-Class-UIInputField#navleft)

***

### navRight

```ts
navRight: GameObject | null = null;
```

Defined in: [src/engine/ui/components.ts:752](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L752)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`navRight`](API-Class-UIInputField#navright)

***

### navUp

```ts
navUp: GameObject | null = null;
```

Defined in: [src/engine/ui/components.ts:749](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L749)

Explicit neighbours: where `navigate` up, down, left and right goes from here (null: the search, in `auto`).

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`navUp`](API-Class-UIInputField#navup)

***

### opacity

```ts
opacity: number = 1;
```

Defined in: [src/engine/ui/components.ts:167](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L167)

0..1, multiplied into its children's.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`opacity`](API-Class-UIInputField#opacity)

***

### overflow

```ts
overflow: UIOverflow = "visible";
```

Defined in: [src/engine/ui/components.ts:247](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L247)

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

Defined in: [src/engine/ui/components.ts:249](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L249)

ADR 0427: the horizontal axis's overflow (`overflow-x`); null (the default) takes `overflow`.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`overflowX`](API-Class-UIInputField#overflowx)

***

### overflowY

```ts
overflowY: UIOverflow | null = null;
```

Defined in: [src/engine/ui/components.ts:251](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L251)

ADR 0427: the vertical axis's overflow (`overflow-y`); null takes `overflow`.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`overflowY`](API-Class-UIInputField#overflowy)

***

### overscrollBehavior

```ts
overscrollBehavior: UIOverscrollBehavior = "auto";
```

Defined in: [src/engine/ui/components.ts:264](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L264)

ADR 0427: `contain` or `none`: once it can't scroll further, the wheel and drags don't go on to scroll its ancestors.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`overscrollBehavior`](API-Class-UIInputField#overscrollbehavior)

***

### padding

```ts
padding: number = 0;
```

Defined in: [src/engine/ui/components.ts:152](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L152)

Space inside the element, on every side.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`padding`](API-Class-UIInputField#padding)

***

### paddingBottom

```ts
paddingBottom: number | null = null;
```

Defined in: [src/engine/ui/components.ts:212](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L212)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`paddingBottom`](API-Class-UIInputField#paddingbottom)

***

### paddingLeft

```ts
paddingLeft: number | null = null;
```

Defined in: [src/engine/ui/components.ts:213](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L213)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`paddingLeft`](API-Class-UIInputField#paddingleft)

***

### paddingRight

```ts
paddingRight: number | null = null;
```

Defined in: [src/engine/ui/components.ts:211](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L211)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`paddingRight`](API-Class-UIInputField#paddingright)

***

### paddingTop

```ts
paddingTop: number | null = null;
```

Defined in: [src/engine/ui/components.ts:210](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L210)

Space inside the element on one side (`padding-top` …; the `padding` shorthand takes one to four values, as in
CSS). Null (the default): `padding`, the all-sides value.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`paddingTop`](API-Class-UIInputField#paddingtop)

***

### placeholder

```ts
placeholder: string = "";
```

Defined in: [src/engine/ui/components.ts:840](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L840)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`placeholder`](API-Class-UIInputField#placeholder)

***

### placeholderColor

```ts
placeholderColor: Color;
```

Defined in: [src/engine/ui/components.ts:848](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L848)

The placeholder's colour: browsers' default, `darkgray` (#a9a9a9, Chromium's user-agent stylesheet), legible on light and dark fields.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`placeholderColor`](API-Class-UIInputField#placeholdercolor)

***

### placeholderFontStyle

```ts
placeholderFontStyle: UIFontStyle = "normal";
```

Defined in: [src/engine/ui/components.ts:850](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L850)

ADR 0432: the placeholder's slant (`::placeholder`'s `font-style`): `italic` or `oblique` draw it italic.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`placeholderFontStyle`](API-Class-UIInputField#placeholderfontstyle)

***

### positionType

```ts
positionType: UIPositionType = "relative";
```

Defined in: [src/engine/ui/components.ts:159](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L159)

`absolute` takes the element out of its parent's flow, placed by `top/right/bottom/left`.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`positionType`](API-Class-UIInputField#positiontype)

***

### raycastTarget

```ts
raycastTarget: boolean = true;
```

Defined in: [src/engine/ui/components.ts:190](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L190)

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

Defined in: [src/engine/ui/components.ts:161](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L161)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`right`](API-Class-UIInputField#right)

***

### rotate

```ts
rotate: number = 0;
```

Defined in: [src/engine/ui/components.ts:333](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L333)

How far it's drawn turned clockwise about its transform origin, in degrees (`rotate: 45deg`, `0.25turn`, `1rad`).

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`rotate`](API-Class-UIInputField#rotate)

***

### rows

```ts
rows: number = 2;
```

Defined in: [src/engine/ui/components.ts:914](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L914)

Its height in lines when `height` is `auto`.

***

### scaleX

```ts
scaleX: number = 1;
```

Defined in: [src/engine/ui/components.ts:330](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L330)

How much it's drawn stretched across (`scale: 2` sets both; `scale: 2 1` each), about its transform origin. 1: as laid out.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`scaleX`](API-Class-UIInputField#scalex)

***

### scaleY

```ts
scaleY: number = 1;
```

Defined in: [src/engine/ui/components.ts:331](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L331)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`scaleY`](API-Class-UIInputField#scaley)

***

### scrollbarGutter

```ts
scrollbarGutter: UIScrollbarGutter = "auto";
```

Defined in: [src/engine/ui/components.ts:276](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L276)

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

Defined in: [src/engine/ui/components.ts:268](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L268)

ADR 0427: its scrollbars' thumb colour (`scrollbar-color: thumb track`); null: the default, a light grey.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`scrollbarThumbColor`](API-Class-UIInputField#scrollbarthumbcolor)

***

### scrollbarTrackColor

```ts
scrollbarTrackColor: Color | null = null;
```

Defined in: [src/engine/ui/components.ts:270](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L270)

ADR 0427: its scrollbars' track colour; null: the default, a faint dark strip.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`scrollbarTrackColor`](API-Class-UIInputField#scrollbartrackcolor)

***

### scrollbarWidth

```ts
scrollbarWidth: UIScrollbarWidth = "auto";
```

Defined in: [src/engine/ui/components.ts:266](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L266)

ADR 0427: its scrollbars' thickness (`scrollbar-width`): `auto`, `thin` or `none`.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`scrollbarWidth`](API-Class-UIInputField#scrollbarwidth)

***

### scrollBehavior

```ts
scrollBehavior: UIScrollBehavior = "auto";
```

Defined in: [src/engine/ui/components.ts:262](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L262)

ADR 0427: `smooth` animates scripted scrolling (`scrollTo`, `scrollBy`, `scrollIntoView` and navigation's); `auto` jumps.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`scrollBehavior`](API-Class-UIInputField#scrollbehavior)

***

### scrollMarginBottom

```ts
scrollMarginBottom: number = 0;
```

Defined in: [src/engine/ui/components.ts:299](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L299)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`scrollMarginBottom`](API-Class-UIInputField#scrollmarginbottom)

***

### scrollMarginLeft

```ts
scrollMarginLeft: number = 0;
```

Defined in: [src/engine/ui/components.ts:300](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L300)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`scrollMarginLeft`](API-Class-UIInputField#scrollmarginleft)

***

### scrollMarginRight

```ts
scrollMarginRight: number = 0;
```

Defined in: [src/engine/ui/components.ts:298](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L298)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`scrollMarginRight`](API-Class-UIInputField#scrollmarginright)

***

### scrollMarginTop

```ts
scrollMarginTop: number = 0;
```

Defined in: [src/engine/ui/components.ts:297](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L297)

ADR 0432: this element's snap area outset from its border box (`scroll-margin`), UI pixels per side.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`scrollMarginTop`](API-Class-UIInputField#scrollmargintop)

***

### scrollPaddingBottom

```ts
scrollPaddingBottom: number = 0;
```

Defined in: [src/engine/ui/components.ts:294](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L294)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`scrollPaddingBottom`](API-Class-UIInputField#scrollpaddingbottom)

***

### scrollPaddingLeft

```ts
scrollPaddingLeft: number = 0;
```

Defined in: [src/engine/ui/components.ts:295](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L295)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`scrollPaddingLeft`](API-Class-UIInputField#scrollpaddingleft)

***

### scrollPaddingRight

```ts
scrollPaddingRight: number = 0;
```

Defined in: [src/engine/ui/components.ts:293](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L293)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`scrollPaddingRight`](API-Class-UIInputField#scrollpaddingright)

***

### scrollPaddingTop

```ts
scrollPaddingTop: number = 0;
```

Defined in: [src/engine/ui/components.ts:292](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L292)

ADR 0432: a scroller's snapport inset from its padding box (`scroll-padding`), UI pixels per side.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`scrollPaddingTop`](API-Class-UIInputField#scrollpaddingtop)

***

### scrollSnapAlignBlock

```ts
scrollSnapAlignBlock: UIScrollSnapAlign = "none";
```

Defined in: [src/engine/ui/components.ts:286](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L286)

ADR 0432: how this element lines up in its scroller when snapped, vertically (`scroll-snap-align`'s first value).

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`scrollSnapAlignBlock`](API-Class-UIInputField#scrollsnapalignblock)

***

### scrollSnapAlignInline

```ts
scrollSnapAlignInline: UIScrollSnapAlign = "none";
```

Defined in: [src/engine/ui/components.ts:288](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L288)

ADR 0432: …and horizontally (`scroll-snap-align`'s second value; one value sets both).

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`scrollSnapAlignInline`](API-Class-UIInputField#scrollsnapaligninline)

***

### scrollSnapAxis

```ts
scrollSnapAxis: UIScrollSnapAxis = "none";
```

Defined in: [src/engine/ui/components.ts:282](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L282)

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

Defined in: [src/engine/ui/components.ts:290](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L290)

ADR 0432: `always`: a scroll gesture stops at this element's snap position rather than passing over it.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`scrollSnapStop`](API-Class-UIInputField#scrollsnapstop)

***

### scrollSnapStrictness

```ts
scrollSnapStrictness: UIScrollSnapStrictness = "proximity";
```

Defined in: [src/engine/ui/components.ts:284](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L284)

ADR 0432: `mandatory` always rests on a snap position; `proximity` (the default) only near one.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`scrollSnapStrictness`](API-Class-UIInputField#scrollsnapstrictness)

***

### scrollX

```ts
scrollX: number = 0;
```

Defined in: [src/engine/ui/components.ts:259](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L259)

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

Defined in: [src/engine/ui/components.ts:260](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L260)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`scrollY`](API-Class-UIInputField#scrolly)

***

### selectionBackgroundColor

```ts
selectionBackgroundColor: Color | null = null;
```

Defined in: [src/engine/ui/components.ts:854](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L854)

ADR 0432: painted behind selected text while typing (`::selection`'s `background-color`); null: the default highlight.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`selectionBackgroundColor`](API-Class-UIInputField#selectionbackgroundcolor)

***

### selectionColor

```ts
selectionColor: Color | null = null;
```

Defined in: [src/engine/ui/components.ts:852](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L852)

ADR 0432: selected text's colour while typing (`::selection`'s `color`); null keeps the text's.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`selectionColor`](API-Class-UIInputField#selectioncolor)

***

### step

```ts
step: number = 1;
```

Defined in: [src/engine/ui/components.ts:863](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L863)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`step`](API-Class-UIInputField#step)

***

### top

```ts
top: UILength = "auto";
```

Defined in: [src/engine/ui/components.ts:160](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L160)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`top`](API-Class-UIInputField#top)

***

### transformMatrix

```ts
transformMatrix: string = "";
```

Defined in: [src/engine/ui/components.ts:345](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L345)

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

Defined in: [src/engine/ui/components.ts:338](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L338)

The point it turns and scales about, across its own box: pixels from its left edge, or a percentage of its width
(`transform-origin: left top`, `25% 75%`, `10px 4px`). Default: the middle.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`transformOriginX`](API-Class-UIInputField#transformoriginx)

***

### transformOriginY

```ts
transformOriginY: UILength = "50%";
```

Defined in: [src/engine/ui/components.ts:339](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L339)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`transformOriginY`](API-Class-UIInputField#transformoriginy)

***

### translateX

```ts
translateX: UILength = "0";
```

Defined in: [src/engine/ui/components.ts:326](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L326)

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

Defined in: [src/engine/ui/components.ts:328](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L328)

How far it's drawn moved down: pixels, or a percentage of its own height.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`translateY`](API-Class-UIInputField#translatey)

***

### type

```ts
type: UIInputType = "text";
```

Defined in: [src/engine/ui/components.ts:859](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L859)

ADR 0428: `text`; `password`, drawn as dots; or `number`, whose arrow keys (while typing) step `value` by `step`
between `min` and `max`. The value stays text, as on the web.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`type`](API-Class-UIInputField#type)

***

### value

```ts
value: string = "";
```

Defined in: [src/engine/ui/components.ts:839](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L839)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`value`](API-Class-UIInputField#value)

***

### verticalAlign

```ts
verticalAlign: UIVerticalAlign = "baseline";
```

Defined in: [src/engine/ui/components.ts:181](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L181)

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

Defined in: [src/engine/ui/components.ts:169](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L169)

False hides the element and its children but keeps its space (a disabled component or inactive node takes none).

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`visible`](API-Class-UIInputField#visible)

***

### width

```ts
width: UILength = "auto";
```

Defined in: [src/engine/ui/components.ts:156](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L156)

Pixels (`120`), a percentage of the parent (`"50%"`) or `"auto"` (sized by its content).

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`width`](API-Class-UIInputField#width)

***

### willChange

```ts
willChange: string = "auto";
```

Defined in: [src/engine/ui/components.ts:197](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L197)

CSS `will-change` (ADR 0666): anything but `auto` draws the element and its descendants in their own layer, a texture
drawn as a quad, so a change inside it redraws only that texture and moving it redraws nothing. For what moves or
changes often (a marker, a minimap, a clock); everything else is cheapest left in the canvas's base texture. Values
as in CSS (`transform`, `contents`, `opacity`, a comma list); not inherited.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`willChange`](API-Class-UIInputField#willchange)

***

### wrap

```ts
wrap: UITextAreaWrap = "soft";
```

Defined in: [src/engine/ui/components.ts:916](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L916)

`soft`: lines wrap at its width; `off`: only at line breaks.

***

### zIndex

```ts
zIndex: number = 0;
```

Defined in: [src/engine/ui/components.ts:317](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L317)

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

Defined in: [src/engine/ui/components.ts:775](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L775)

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

Defined in: [src/engine/core/Component.ts:63](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L63)

##### Returns

`boolean`

#### Set Signature

```ts
set enabled(value): void;
```

Defined in: [src/engine/core/Component.ts:67](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L67)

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

Defined in: [src/engine/ui/components.ts:880](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L880)

True while it has focus. Set it to focus the field and start typing in it (as a click does), or to
unfocus it; one element in a World has focus, so focusing one unfocuses the others.

##### Returns

`boolean`

#### Set Signature

```ts
set focused(value): void;
```

Defined in: [src/engine/ui/components.ts:884](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L884)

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

Defined in: [src/engine/ui/components.ts:768](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L768)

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

Defined in: [src/engine/core/Component.ts:43](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L43)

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

Defined in: [src/engine/core/Component.ts:74](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L74)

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

Defined in: [src/engine/core/Component.ts:38](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L38)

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

Defined in: [src/engine/core/Component.ts:51](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L51)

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

Defined in: [src/engine/ui/components.ts:897](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L897)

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

Defined in: [src/engine/core/Component.ts:99](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L99)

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

Defined in: [src/engine/core/Component.ts:57](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L57)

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

Defined in: [src/engine/ui/components.ts:892](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L892)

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

Defined in: [src/engine/core/Component.ts:88](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L88)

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

Defined in: [src/engine/core/Component.ts:109](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L109)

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
