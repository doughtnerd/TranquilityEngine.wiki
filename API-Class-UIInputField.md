# Class: UIInputField

Defined in: [src/engine/ui/components.ts:838](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L838)

A one-line text field. Clicking it focuses it and starts typing; typing goes through a hidden DOM
`<input>`, so IME and paste work. While it's `typing`, keys go to it and `Input.getKey*` report false.
Navigation (ADR 0340) focuses it without typing: `submit` starts typing, and Tab, Shift+Tab, Escape and
the gamepad leave it. `changed` is
true for the frame after the player changed `value`, `submitted` for the frame after Enter was
pressed in it (both seen by every phase of that frame, like `UIButton.clicked`); a script writing
`value` never counts as a change.

## Extends

- `UIFocusable`

## Extended by

- [`UITextArea`](API-Class-UITextArea)

## Constructors

### Constructor

```ts
new UIInputField(): UIInputField;
```

Defined in: [src/engine/ui/components.ts:865](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L865)

#### Returns

`UIInputField`

#### Overrides

`UIFocusable.constructor`

## Properties

### alignContent

```ts
alignContent: UIAlignContent = "stretch";
```

Defined in: [src/engine/ui/components.ts:230](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L230)

How wrapped lines share the space across the direction (only with `flexWrap`).

#### Inherited from

`UIFocusable.alignContent`

***

### alignItems

```ts
alignItems: UIAlign = "stretch";
```

Defined in: [src/engine/ui/components.ts:148](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L148)

#### Inherited from

`UIFocusable.alignItems`

***

### alignSelf

```ts
alignSelf: UIAlignSelf = "auto";
```

Defined in: [src/engine/ui/components.ts:228](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L228)

This element's alignment across its parent's direction; `auto` takes the parent's `alignItems`.

#### Inherited from

`UIFocusable.alignSelf`

***

### aspectRatio

```ts
aspectRatio: number = 0;
```

Defined in: [src/engine/ui/components.ts:239](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L239)

Width divided by height, kept when only one of them is set (`aspect-ratio: 16 / 9`); 0: none.

#### Inherited from

`UIFocusable.aspectRatio`

***

### backdropBlur

```ts
backdropBlur: number = 0;
```

Defined in: [src/engine/ui/components.ts:377](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L377)

#### Inherited from

`UIFocusable.backdropBlur`

***

### backdropBrightness

```ts
backdropBrightness: number = 1;
```

Defined in: [src/engine/ui/components.ts:378](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L378)

#### Inherited from

`UIFocusable.backdropBrightness`

***

### backdropContrast

```ts
backdropContrast: number = 1;
```

Defined in: [src/engine/ui/components.ts:379](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L379)

#### Inherited from

`UIFocusable.backdropContrast`

***

### backdropDropShadowBlur

```ts
backdropDropShadowBlur: number = 0;
```

Defined in: [src/engine/ui/components.ts:389](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L389)

#### Inherited from

`UIFocusable.backdropDropShadowBlur`

***

### backdropDropShadowColor

```ts
backdropDropShadowColor: Color | null = null;
```

Defined in: [src/engine/ui/components.ts:386](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L386)

#### Inherited from

`UIFocusable.backdropDropShadowColor`

***

### backdropDropShadowOffsetX

```ts
backdropDropShadowOffsetX: number = 0;
```

Defined in: [src/engine/ui/components.ts:387](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L387)

#### Inherited from

`UIFocusable.backdropDropShadowOffsetX`

***

### backdropDropShadowOffsetY

```ts
backdropDropShadowOffsetY: number = 0;
```

Defined in: [src/engine/ui/components.ts:388](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L388)

#### Inherited from

`UIFocusable.backdropDropShadowOffsetY`

***

### backdropGrayscale

```ts
backdropGrayscale: number = 0;
```

Defined in: [src/engine/ui/components.ts:380](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L380)

#### Inherited from

`UIFocusable.backdropGrayscale`

***

### backdropHueRotate

```ts
backdropHueRotate: number = 0;
```

Defined in: [src/engine/ui/components.ts:381](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L381)

#### Inherited from

`UIFocusable.backdropHueRotate`

***

### backdropInvert

```ts
backdropInvert: number = 0;
```

Defined in: [src/engine/ui/components.ts:382](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L382)

#### Inherited from

`UIFocusable.backdropInvert`

***

### backdropOpacity

```ts
backdropOpacity: number = 1;
```

Defined in: [src/engine/ui/components.ts:383](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L383)

#### Inherited from

`UIFocusable.backdropOpacity`

***

### backdropSaturate

```ts
backdropSaturate: number = 1;
```

Defined in: [src/engine/ui/components.ts:384](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L384)

#### Inherited from

`UIFocusable.backdropSaturate`

***

### backdropSepia

```ts
backdropSepia: number = 0;
```

Defined in: [src/engine/ui/components.ts:385](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L385)

#### Inherited from

`UIFocusable.backdropSepia`

***

### backgroundColor

```ts
backgroundColor: Color | null = null;
```

Defined in: [src/engine/ui/components.ts:396](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L396)

Null: transparent.

#### Inherited from

`UIFocusable.backgroundColor`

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

`UIFocusable.backgroundImage`

***

### borderBottomLeftRadius

```ts
borderBottomLeftRadius: number = -1;
```

Defined in: [src/engine/ui/components.ts:417](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L417)

#### Inherited from

`UIFocusable.borderBottomLeftRadius`

***

### borderBottomRightRadius

```ts
borderBottomRightRadius: number = -1;
```

Defined in: [src/engine/ui/components.ts:416](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L416)

#### Inherited from

`UIFocusable.borderBottomRightRadius`

***

### borderBottomWidth

```ts
borderBottomWidth: number | null = null;
```

Defined in: [src/engine/ui/components.ts:406](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L406)

#### Inherited from

`UIFocusable.borderBottomWidth`

***

### borderColor

```ts
borderColor: Color = Color.black;
```

Defined in: [src/engine/ui/components.ts:401](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L401)

#### Inherited from

`UIFocusable.borderColor`

***

### borderLeftWidth

```ts
borderLeftWidth: number | null = null;
```

Defined in: [src/engine/ui/components.ts:407](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L407)

#### Inherited from

`UIFocusable.borderLeftWidth`

***

### borderRadius

```ts
borderRadius: number = 0;
```

Defined in: [src/engine/ui/components.ts:398](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L398)

Every corner's radius, for the corners whose own radius below is -1.

#### Inherited from

`UIFocusable.borderRadius`

***

### borderRightWidth

```ts
borderRightWidth: number | null = null;
```

Defined in: [src/engine/ui/components.ts:405](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L405)

#### Inherited from

`UIFocusable.borderRightWidth`

***

### borderTopLeftRadius

```ts
borderTopLeftRadius: number = -1;
```

Defined in: [src/engine/ui/components.ts:414](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L414)

One corner's radius in UI pixels; -1 (the default) takes `borderRadius`. A stylesheet's `border-radius` with two
to four values sets these, as CSS does (top-left, top-right, bottom-right, bottom-left).

#### Inherited from

`UIFocusable.borderTopLeftRadius`

***

### borderTopRightRadius

```ts
borderTopRightRadius: number = -1;
```

Defined in: [src/engine/ui/components.ts:415](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L415)

#### Inherited from

`UIFocusable.borderTopRightRadius`

***

### borderTopWidth

```ts
borderTopWidth: number | null = null;
```

Defined in: [src/engine/ui/components.ts:404](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L404)

The border's width on one side (`border-top-width` …). Null (the default): `borderWidth`. Unequal sides draw each side as its own edge.

#### Inherited from

`UIFocusable.borderTopWidth`

***

### borderWidth

```ts
borderWidth: number = 0;
```

Defined in: [src/engine/ui/components.ts:400](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L400)

The border's width on every side (`border-width` takes one to four values; `border` a width, `solid` or `none`, and a colour).

#### Inherited from

`UIFocusable.borderWidth`

***

### bottom

```ts
bottom: UILength = "auto";
```

Defined in: [src/engine/ui/components.ts:162](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L162)

#### Inherited from

`UIFocusable.bottom`

***

### boxShadowBlur

```ts
boxShadowBlur: number = 0;
```

Defined in: [src/engine/ui/components.ts:434](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L434)

How far the shadow blurs, in UI pixels (CSS's blur radius).

#### Inherited from

`UIFocusable.boxShadowBlur`

***

### boxShadowColor

```ts
boxShadowColor: Color | null = null;
```

Defined in: [src/engine/ui/components.ts:428](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L428)

A shadow under the background, `box-shadow: offset-x offset-y blur colour` in a stylesheet (ADR 0422). It's
drawn by the background, so a panel without a `backgroundColor` or gradient casts none. Null: no shadow.

#### Inherited from

`UIFocusable.boxShadowColor`

***

### boxShadowOffsetX

```ts
boxShadowOffsetX: number = 0;
```

Defined in: [src/engine/ui/components.ts:430](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L430)

The shadow's offset to the right, in UI pixels.

#### Inherited from

`UIFocusable.boxShadowOffsetX`

***

### boxShadowOffsetY

```ts
boxShadowOffsetY: number = 0;
```

Defined in: [src/engine/ui/components.ts:432](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L432)

The shadow's offset down, in UI pixels.

#### Inherited from

`UIFocusable.boxShadowOffsetY`

***

### color

```ts
color: Color = Color.white;
```

Defined in: [src/engine/ui/components.ts:846](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L846)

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

`UIFocusable.direction`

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

`UIFocusable.display`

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

`UIFocusable.draggable`

***

### filterBlur

```ts
filterBlur: number = 0;
```

Defined in: [src/engine/ui/components.ts:350](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L350)

`blur()`: a Gaussian blur, its standard deviation in UI pixels. 0: none.

#### Inherited from

`UIFocusable.filterBlur`

***

### filterBrightness

```ts
filterBrightness: number = 1;
```

Defined in: [src/engine/ui/components.ts:352](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L352)

`brightness()`: 1 as it is, 0 black, above 1 brighter.

#### Inherited from

`UIFocusable.filterBrightness`

***

### filterContrast

```ts
filterContrast: number = 1;
```

Defined in: [src/engine/ui/components.ts:354](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L354)

`contrast()`: 1 as it is, 0 flat grey.

#### Inherited from

`UIFocusable.filterContrast`

***

### filterDropShadowBlur

```ts
filterDropShadowBlur: number = 0;
```

Defined in: [src/engine/ui/components.ts:372](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L372)

#### Inherited from

`UIFocusable.filterDropShadowBlur`

***

### filterDropShadowColor

```ts
filterDropShadowColor: Color | null = null;
```

Defined in: [src/engine/ui/components.ts:368](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L368)

`drop-shadow()`'s colour: a shadow of what's drawn (its shape, not its box). Null: none.

#### Inherited from

`UIFocusable.filterDropShadowColor`

***

### filterDropShadowOffsetX

```ts
filterDropShadowOffsetX: number = 0;
```

Defined in: [src/engine/ui/components.ts:370](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L370)

The drop shadow's offset right and down, and its blur, in UI pixels.

#### Inherited from

`UIFocusable.filterDropShadowOffsetX`

***

### filterDropShadowOffsetY

```ts
filterDropShadowOffsetY: number = 0;
```

Defined in: [src/engine/ui/components.ts:371](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L371)

#### Inherited from

`UIFocusable.filterDropShadowOffsetY`

***

### filterGrayscale

```ts
filterGrayscale: number = 0;
```

Defined in: [src/engine/ui/components.ts:356](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L356)

`grayscale()`: 0 as it is, 1 fully grey.

#### Inherited from

`UIFocusable.filterGrayscale`

***

### filterHueRotate

```ts
filterHueRotate: number = 0;
```

Defined in: [src/engine/ui/components.ts:358](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L358)

`hue-rotate()`, in degrees.

#### Inherited from

`UIFocusable.filterHueRotate`

***

### filterInvert

```ts
filterInvert: number = 0;
```

Defined in: [src/engine/ui/components.ts:360](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L360)

`invert()`: 0 as it is, 1 inverted.

#### Inherited from

`UIFocusable.filterInvert`

***

### filterOpacity

```ts
filterOpacity: number = 1;
```

Defined in: [src/engine/ui/components.ts:362](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L362)

`opacity()`: like `opacity`, applied as a filter step (after the ones before it). 1 as it is.

#### Inherited from

`UIFocusable.filterOpacity`

***

### filterSaturate

```ts
filterSaturate: number = 1;
```

Defined in: [src/engine/ui/components.ts:364](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L364)

`saturate()`: 1 as it is, 0 grey, above 1 more saturated.

#### Inherited from

`UIFocusable.filterSaturate`

***

### filterSepia

```ts
filterSepia: number = 0;
```

Defined in: [src/engine/ui/components.ts:366](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L366)

`sepia()`: 0 as it is, 1 fully sepia.

#### Inherited from

`UIFocusable.filterSepia`

***

### flexBasis

```ts
flexBasis: UILength = "auto";
```

Defined in: [src/engine/ui/components.ts:237](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L237)

Its size along the parent's direction before growing and shrinking: pixels, a percentage, or `"auto"` (its `width`/`height`).

#### Inherited from

`UIFocusable.flexBasis`

***

### flexDirection

```ts
flexDirection: UIFlexDirection = "row";
```

Defined in: [src/engine/ui/components.ts:146](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L146)

How this element lays out its children.

#### Inherited from

`UIFocusable.flexDirection`

***

### flexGrow

```ts
flexGrow: number = 0;
```

Defined in: [src/engine/ui/components.ts:165](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L165)

How much of the parent's free space this element takes, relative to its siblings.

#### Inherited from

`UIFocusable.flexGrow`

***

### flexShrink

```ts
flexShrink: number | null = null;
```

Defined in: [src/engine/ui/components.ts:235](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L235)

How much this element shrinks, relative to its siblings, when they don't fit. Null (the default): its kind's,
as before: text shrinks (and wraps to what's left), other elements keep their size.

#### Inherited from

`UIFocusable.flexShrink`

***

### flexWrap

```ts
flexWrap: UIFlexWrap = "nowrap";
```

Defined in: [src/engine/ui/components.ts:226](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L226)

Whether children that don't fit on one line wrap onto more (`wrap-reverse`: new lines go before the first).

#### Inherited from

`UIFocusable.flexWrap`

***

### focusable

```ts
focusable: boolean = true;
```

Defined in: [src/engine/ui/components.ts:738](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L738)

False takes it out of focus: navigation skips it and a click doesn't focus it.

#### Inherited from

`UIFocusable.focusable`

***

### focusColor

```ts
focusColor: Color;
```

Defined in: [src/engine/ui/components.ts:745](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L745)

Drawn while it has focus and the last UI input was navigation, not the pointer.

#### Inherited from

`UIFocusable.focusColor`

***

### font

```ts
font: string = "";
```

Defined in: [src/engine/ui/components.ts:844](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L844)

A font file in the project, as `UIText.font`; empty is the bundled Inter. The text is drawn at weight 400.

***

### fontSize

```ts
fontSize: number = 16;
```

Defined in: [src/engine/ui/components.ts:845](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L845)

***

### gap

```ts
gap: number = 0;
```

Defined in: [src/engine/ui/components.ts:150](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L150)

Space between children.

#### Inherited from

`UIFocusable.gap`

***

### height

```ts
height: UILength = "auto";
```

Defined in: [src/engine/ui/components.ts:157](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L157)

#### Inherited from

`UIFocusable.height`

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

`UIFocusable.inert`

***

### interactable

```ts
interactable: boolean = true;
```

Defined in: [src/engine/ui/components.ts:743](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L743)

False: it ignores the pointer (it still blocks it from the game), can't take focus, and matches `:disabled` (HTML's
`disabled` attribute sets it false). ADR 0428: every control has it (buttons, fields, checkboxes, sliders, selects…).

#### Inherited from

`UIFocusable.interactable`

***

### justifyContent

```ts
justifyContent: UIJustify = "flex-start";
```

Defined in: [src/engine/ui/components.ts:147](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L147)

#### Inherited from

`UIFocusable.justifyContent`

***

### left

```ts
left: UILength = "auto";
```

Defined in: [src/engine/ui/components.ts:163](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L163)

#### Inherited from

`UIFocusable.left`

***

### margin

```ts
margin: number = 0;
```

Defined in: [src/engine/ui/components.ts:154](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L154)

Space around the element, on every side.

#### Inherited from

`UIFocusable.margin`

***

### marginBottom

```ts
marginBottom: number | null = null;
```

Defined in: [src/engine/ui/components.ts:217](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L217)

#### Inherited from

`UIFocusable.marginBottom`

***

### marginLeft

```ts
marginLeft: number | null = null;
```

Defined in: [src/engine/ui/components.ts:218](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L218)

#### Inherited from

`UIFocusable.marginLeft`

***

### marginRight

```ts
marginRight: number | null = null;
```

Defined in: [src/engine/ui/components.ts:216](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L216)

#### Inherited from

`UIFocusable.marginRight`

***

### marginTop

```ts
marginTop: number | null = null;
```

Defined in: [src/engine/ui/components.ts:215](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L215)

Space around the element on one side (`margin-top` …; the `margin` shorthand takes one to four values). Null: `margin`.

#### Inherited from

`UIFocusable.marginTop`

***

### max

```ts
max: number | null = null;
```

Defined in: [src/engine/ui/components.ts:862](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L862)

***

### maxHeight

```ts
maxHeight: UILength = "none";
```

Defined in: [src/engine/ui/components.ts:224](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L224)

#### Inherited from

`UIFocusable.maxHeight`

***

### maxLength

```ts
maxLength: number = 0;
```

Defined in: [src/engine/ui/components.ts:842](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L842)

0: no limit.

***

### maxWidth

```ts
maxWidth: UILength = "none";
```

Defined in: [src/engine/ui/components.ts:223](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L223)

The largest size layout gives it: pixels, a percentage of the parent, or `"none"` (no maximum).

#### Inherited from

`UIFocusable.maxWidth`

***

### min

```ts
min: number | null = null;
```

Defined in: [src/engine/ui/components.ts:861](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L861)

ADR 0428, `number` fields: the lowest and highest values the arrow keys step to (null: no limit), and the step.

***

### minHeight

```ts
minHeight: UILength = "auto";
```

Defined in: [src/engine/ui/components.ts:221](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L221)

#### Inherited from

`UIFocusable.minHeight`

***

### minWidth

```ts
minWidth: UILength = "auto";
```

Defined in: [src/engine/ui/components.ts:220](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L220)

The smallest size layout gives it: pixels, a percentage of the parent, or `"auto"` (no minimum).

#### Inherited from

`UIFocusable.minWidth`

***

### navDown

```ts
navDown: GameObject | null = null;
```

Defined in: [src/engine/ui/components.ts:750](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L750)

#### Inherited from

`UIFocusable.navDown`

***

### navigation

```ts
navigation: UINavigationMode = "auto";
```

Defined in: [src/engine/ui/components.ts:747](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L747)

`auto`: explicit neighbours, else the nearest element that way; `explicit`: neighbours only; `none`: `navigate` doesn't leave it.

#### Inherited from

`UIFocusable.navigation`

***

### navLeft

```ts
navLeft: GameObject | null = null;
```

Defined in: [src/engine/ui/components.ts:751](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L751)

#### Inherited from

`UIFocusable.navLeft`

***

### navRight

```ts
navRight: GameObject | null = null;
```

Defined in: [src/engine/ui/components.ts:752](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L752)

#### Inherited from

`UIFocusable.navRight`

***

### navUp

```ts
navUp: GameObject | null = null;
```

Defined in: [src/engine/ui/components.ts:749](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L749)

Explicit neighbours: where `navigate` up, down, left and right goes from here (null: the search, in `auto`).

#### Inherited from

`UIFocusable.navUp`

***

### opacity

```ts
opacity: number = 1;
```

Defined in: [src/engine/ui/components.ts:167](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L167)

0..1, multiplied into its children's.

#### Inherited from

`UIFocusable.opacity`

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

`UIFocusable.overflow`

***

### overflowX

```ts
overflowX: UIOverflow | null = null;
```

Defined in: [src/engine/ui/components.ts:249](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L249)

ADR 0427: the horizontal axis's overflow (`overflow-x`); null (the default) takes `overflow`.

#### Inherited from

`UIFocusable.overflowX`

***

### overflowY

```ts
overflowY: UIOverflow | null = null;
```

Defined in: [src/engine/ui/components.ts:251](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L251)

ADR 0427: the vertical axis's overflow (`overflow-y`); null takes `overflow`.

#### Inherited from

`UIFocusable.overflowY`

***

### overscrollBehavior

```ts
overscrollBehavior: UIOverscrollBehavior = "auto";
```

Defined in: [src/engine/ui/components.ts:264](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L264)

ADR 0427: `contain` or `none`: once it can't scroll further, the wheel and drags don't go on to scroll its ancestors.

#### Inherited from

`UIFocusable.overscrollBehavior`

***

### padding

```ts
padding: number = 0;
```

Defined in: [src/engine/ui/components.ts:152](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L152)

Space inside the element, on every side.

#### Inherited from

`UIFocusable.padding`

***

### paddingBottom

```ts
paddingBottom: number | null = null;
```

Defined in: [src/engine/ui/components.ts:212](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L212)

#### Inherited from

`UIFocusable.paddingBottom`

***

### paddingLeft

```ts
paddingLeft: number | null = null;
```

Defined in: [src/engine/ui/components.ts:213](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L213)

#### Inherited from

`UIFocusable.paddingLeft`

***

### paddingRight

```ts
paddingRight: number | null = null;
```

Defined in: [src/engine/ui/components.ts:211](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L211)

#### Inherited from

`UIFocusable.paddingRight`

***

### paddingTop

```ts
paddingTop: number | null = null;
```

Defined in: [src/engine/ui/components.ts:210](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L210)

Space inside the element on one side (`padding-top` …; the `padding` shorthand takes one to four values, as in
CSS). Null (the default): `padding`, the all-sides value.

#### Inherited from

`UIFocusable.paddingTop`

***

### placeholder

```ts
placeholder: string = "";
```

Defined in: [src/engine/ui/components.ts:840](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L840)

***

### placeholderColor

```ts
placeholderColor: Color;
```

Defined in: [src/engine/ui/components.ts:848](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L848)

The placeholder's colour: browsers' default, `darkgray` (#a9a9a9, Chromium's user-agent stylesheet), legible on light and dark fields.

***

### placeholderFontStyle

```ts
placeholderFontStyle: UIFontStyle = "normal";
```

Defined in: [src/engine/ui/components.ts:850](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L850)

ADR 0432: the placeholder's slant (`::placeholder`'s `font-style`): `italic` or `oblique` draw it italic.

***

### positionType

```ts
positionType: UIPositionType = "relative";
```

Defined in: [src/engine/ui/components.ts:159](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L159)

`absolute` takes the element out of its parent's flow, placed by `top/right/bottom/left`.

#### Inherited from

`UIFocusable.positionType`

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

`UIFocusable.raycastTarget`

***

### right

```ts
right: UILength = "auto";
```

Defined in: [src/engine/ui/components.ts:161](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L161)

#### Inherited from

`UIFocusable.right`

***

### rotate

```ts
rotate: number = 0;
```

Defined in: [src/engine/ui/components.ts:333](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L333)

How far it's drawn turned clockwise about its transform origin, in degrees (`rotate: 45deg`, `0.25turn`, `1rad`).

#### Inherited from

`UIFocusable.rotate`

***

### scaleX

```ts
scaleX: number = 1;
```

Defined in: [src/engine/ui/components.ts:330](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L330)

How much it's drawn stretched across (`scale: 2` sets both; `scale: 2 1` each), about its transform origin. 1: as laid out.

#### Inherited from

`UIFocusable.scaleX`

***

### scaleY

```ts
scaleY: number = 1;
```

Defined in: [src/engine/ui/components.ts:331](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L331)

#### Inherited from

`UIFocusable.scaleY`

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

`UIFocusable.scrollbarGutter`

***

### scrollbarThumbColor

```ts
scrollbarThumbColor: Color | null = null;
```

Defined in: [src/engine/ui/components.ts:268](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L268)

ADR 0427: its scrollbars' thumb colour (`scrollbar-color: thumb track`); null: the default, a light grey.

#### Inherited from

`UIFocusable.scrollbarThumbColor`

***

### scrollbarTrackColor

```ts
scrollbarTrackColor: Color | null = null;
```

Defined in: [src/engine/ui/components.ts:270](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L270)

ADR 0427: its scrollbars' track colour; null: the default, a faint dark strip.

#### Inherited from

`UIFocusable.scrollbarTrackColor`

***

### scrollbarWidth

```ts
scrollbarWidth: UIScrollbarWidth = "auto";
```

Defined in: [src/engine/ui/components.ts:266](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L266)

ADR 0427: its scrollbars' thickness (`scrollbar-width`): `auto`, `thin` or `none`.

#### Inherited from

`UIFocusable.scrollbarWidth`

***

### scrollBehavior

```ts
scrollBehavior: UIScrollBehavior = "auto";
```

Defined in: [src/engine/ui/components.ts:262](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L262)

ADR 0427: `smooth` animates scripted scrolling (`scrollTo`, `scrollBy`, `scrollIntoView` and navigation's); `auto` jumps.

#### Inherited from

`UIFocusable.scrollBehavior`

***

### scrollMarginBottom

```ts
scrollMarginBottom: number = 0;
```

Defined in: [src/engine/ui/components.ts:299](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L299)

#### Inherited from

`UIFocusable.scrollMarginBottom`

***

### scrollMarginLeft

```ts
scrollMarginLeft: number = 0;
```

Defined in: [src/engine/ui/components.ts:300](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L300)

#### Inherited from

`UIFocusable.scrollMarginLeft`

***

### scrollMarginRight

```ts
scrollMarginRight: number = 0;
```

Defined in: [src/engine/ui/components.ts:298](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L298)

#### Inherited from

`UIFocusable.scrollMarginRight`

***

### scrollMarginTop

```ts
scrollMarginTop: number = 0;
```

Defined in: [src/engine/ui/components.ts:297](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L297)

ADR 0432: this element's snap area outset from its border box (`scroll-margin`), UI pixels per side.

#### Inherited from

`UIFocusable.scrollMarginTop`

***

### scrollPaddingBottom

```ts
scrollPaddingBottom: number = 0;
```

Defined in: [src/engine/ui/components.ts:294](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L294)

#### Inherited from

`UIFocusable.scrollPaddingBottom`

***

### scrollPaddingLeft

```ts
scrollPaddingLeft: number = 0;
```

Defined in: [src/engine/ui/components.ts:295](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L295)

#### Inherited from

`UIFocusable.scrollPaddingLeft`

***

### scrollPaddingRight

```ts
scrollPaddingRight: number = 0;
```

Defined in: [src/engine/ui/components.ts:293](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L293)

#### Inherited from

`UIFocusable.scrollPaddingRight`

***

### scrollPaddingTop

```ts
scrollPaddingTop: number = 0;
```

Defined in: [src/engine/ui/components.ts:292](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L292)

ADR 0432: a scroller's snapport inset from its padding box (`scroll-padding`), UI pixels per side.

#### Inherited from

`UIFocusable.scrollPaddingTop`

***

### scrollSnapAlignBlock

```ts
scrollSnapAlignBlock: UIScrollSnapAlign = "none";
```

Defined in: [src/engine/ui/components.ts:286](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L286)

ADR 0432: how this element lines up in its scroller when snapped, vertically (`scroll-snap-align`'s first value).

#### Inherited from

`UIFocusable.scrollSnapAlignBlock`

***

### scrollSnapAlignInline

```ts
scrollSnapAlignInline: UIScrollSnapAlign = "none";
```

Defined in: [src/engine/ui/components.ts:288](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L288)

ADR 0432: …and horizontally (`scroll-snap-align`'s second value; one value sets both).

#### Inherited from

`UIFocusable.scrollSnapAlignInline`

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

`UIFocusable.scrollSnapAxis`

***

### scrollSnapStop

```ts
scrollSnapStop: UIScrollSnapStop = "normal";
```

Defined in: [src/engine/ui/components.ts:290](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L290)

ADR 0432: `always`: a scroll gesture stops at this element's snap position rather than passing over it.

#### Inherited from

`UIFocusable.scrollSnapStop`

***

### scrollSnapStrictness

```ts
scrollSnapStrictness: UIScrollSnapStrictness = "proximity";
```

Defined in: [src/engine/ui/components.ts:284](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L284)

ADR 0432: `mandatory` always rests on a snap position; `proximity` (the default) only near one.

#### Inherited from

`UIFocusable.scrollSnapStrictness`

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

`UIFocusable.scrollX`

***

### scrollY

```ts
scrollY: number = 0;
```

Defined in: [src/engine/ui/components.ts:260](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L260)

#### Inherited from

`UIFocusable.scrollY`

***

### selectionBackgroundColor

```ts
selectionBackgroundColor: Color | null = null;
```

Defined in: [src/engine/ui/components.ts:854](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L854)

ADR 0432: painted behind selected text while typing (`::selection`'s `background-color`); null: the default highlight.

***

### selectionColor

```ts
selectionColor: Color | null = null;
```

Defined in: [src/engine/ui/components.ts:852](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L852)

ADR 0432: selected text's colour while typing (`::selection`'s `color`); null keeps the text's.

***

### step

```ts
step: number = 1;
```

Defined in: [src/engine/ui/components.ts:863](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L863)

***

### top

```ts
top: UILength = "auto";
```

Defined in: [src/engine/ui/components.ts:160](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L160)

#### Inherited from

`UIFocusable.top`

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

`UIFocusable.transformMatrix`

***

### transformOriginX

```ts
transformOriginX: UILength = "50%";
```

Defined in: [src/engine/ui/components.ts:338](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L338)

The point it turns and scales about, across its own box: pixels from its left edge, or a percentage of its width
(`transform-origin: left top`, `25% 75%`, `10px 4px`). Default: the middle.

#### Inherited from

`UIFocusable.transformOriginX`

***

### transformOriginY

```ts
transformOriginY: UILength = "50%";
```

Defined in: [src/engine/ui/components.ts:339](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L339)

#### Inherited from

`UIFocusable.transformOriginY`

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

`UIFocusable.translateX`

***

### translateY

```ts
translateY: UILength = "0";
```

Defined in: [src/engine/ui/components.ts:328](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L328)

How far it's drawn moved down: pixels, or a percentage of its own height.

#### Inherited from

`UIFocusable.translateY`

***

### type

```ts
type: UIInputType = "text";
```

Defined in: [src/engine/ui/components.ts:859](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L859)

ADR 0428: `text`; `password`, drawn as dots; or `number`, whose arrow keys (while typing) step `value` by `step`
between `min` and `max`. The value stays text, as on the web.

***

### value

```ts
value: string = "";
```

Defined in: [src/engine/ui/components.ts:839](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L839)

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

`UIFocusable.verticalAlign`

***

### visible

```ts
visible: boolean = true;
```

Defined in: [src/engine/ui/components.ts:169](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L169)

False hides the element and its children but keeps its space (a disabled component or inactive node takes none).

#### Inherited from

`UIFocusable.visible`

***

### width

```ts
width: UILength = "auto";
```

Defined in: [src/engine/ui/components.ts:156](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L156)

Pixels (`120`), a percentage of the parent (`"50%"`) or `"auto"` (sized by its content).

#### Inherited from

`UIFocusable.width`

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

`UIFocusable.willChange`

***

### zIndex

```ts
zIndex: number = 0;
```

Defined in: [src/engine/ui/components.ts:317](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L317)

Draw and pointer order among its siblings (higher on top, then document order), as in CSS. A non-zero value
draws the element and its children together, ordered within it.

#### Inherited from

`UIFocusable.zIndex`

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

`UIFocusable.changed`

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

`UIFocusable.enabled`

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

#### Overrides

`UIFocusable.focused`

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

`UIFocusable.focusedChanged`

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

`UIFocusable.gameObject`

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

`UIFocusable.isActiveAndEnabled`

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

`UIFocusable.node`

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

`UIFocusable.owner`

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

`UIFocusable.time`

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

`UIFocusable.transform`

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

`UIFocusable.world`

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

`UIFocusable.instantiate`
