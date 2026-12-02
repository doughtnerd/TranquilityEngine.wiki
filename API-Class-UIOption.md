# Class: UIOption

Defined in: [src/engine/ui/components.ts:1056](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L1056)

ADR 0428: one choice of a `UISelect` (HTML's `<option>`): its text children are its label (or `label`, when set).
Shown in its select's list; a click on it chooses it. `interactable` false is HTML's `disabled`.

## Extends

- [`UIButton`](API-Class-UIButton)

## Constructors

### Constructor

```ts
new UIOption(): UIOption;
```

Defined in: [src/engine/ui/components.ts:1063](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L1063)

#### Returns

`UIOption`

#### Overrides

[`UIButton`](API-Class-UIButton).[`constructor`](API-Class-UIButton#constructor)

## Accessors

### alignContent

Defined in: [src/engine/ui/components.ts:250](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L250)

How wrapped lines share the space across the direction (only with `flexWrap`).

#### Inherited from

[`UIButton`](API-Class-UIButton).[`alignContent`](API-Class-UIButton#aligncontent)

***

### alignItems

Defined in: [src/engine/ui/components.ts:168](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L168)

#### Inherited from

[`UIButton`](API-Class-UIButton).[`alignItems`](API-Class-UIButton#alignitems)

***

### alignSelf

Defined in: [src/engine/ui/components.ts:248](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L248)

This element's alignment across its parent's direction; `auto` takes the parent's `alignItems`.

#### Inherited from

[`UIButton`](API-Class-UIButton).[`alignSelf`](API-Class-UIButton#alignself)

***

### aspectRatio

Defined in: [src/engine/ui/components.ts:259](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L259)

Width divided by height, kept when only one of them is set (`aspect-ratio: 16 / 9`); 0: none.

#### Inherited from

[`UIButton`](API-Class-UIButton).[`aspectRatio`](API-Class-UIButton#aspectratio)

***

### backdropBlur

Defined in: [src/engine/ui/components.ts:397](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L397)

#### Inherited from

[`UIButton`](API-Class-UIButton).[`backdropBlur`](API-Class-UIButton#backdropblur)

***

### backdropBrightness

Defined in: [src/engine/ui/components.ts:398](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L398)

#### Inherited from

[`UIButton`](API-Class-UIButton).[`backdropBrightness`](API-Class-UIButton#backdropbrightness)

***

### backdropContrast

Defined in: [src/engine/ui/components.ts:399](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L399)

#### Inherited from

[`UIButton`](API-Class-UIButton).[`backdropContrast`](API-Class-UIButton#backdropcontrast)

***

### backdropDropShadowBlur

Defined in: [src/engine/ui/components.ts:409](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L409)

#### Inherited from

[`UIButton`](API-Class-UIButton).[`backdropDropShadowBlur`](API-Class-UIButton#backdropdropshadowblur)

***

### backdropDropShadowColor

Defined in: [src/engine/ui/components.ts:406](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L406)

#### Inherited from

[`UIButton`](API-Class-UIButton).[`backdropDropShadowColor`](API-Class-UIButton#backdropdropshadowcolor)

***

### backdropDropShadowOffsetX

Defined in: [src/engine/ui/components.ts:407](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L407)

#### Inherited from

[`UIButton`](API-Class-UIButton).[`backdropDropShadowOffsetX`](API-Class-UIButton#backdropdropshadowoffsetx)

***

### backdropDropShadowOffsetY

Defined in: [src/engine/ui/components.ts:408](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L408)

#### Inherited from

[`UIButton`](API-Class-UIButton).[`backdropDropShadowOffsetY`](API-Class-UIButton#backdropdropshadowoffsety)

***

### backdropGrayscale

Defined in: [src/engine/ui/components.ts:400](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L400)

#### Inherited from

[`UIButton`](API-Class-UIButton).[`backdropGrayscale`](API-Class-UIButton#backdropgrayscale)

***

### backdropHueRotate

Defined in: [src/engine/ui/components.ts:401](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L401)

#### Inherited from

[`UIButton`](API-Class-UIButton).[`backdropHueRotate`](API-Class-UIButton#backdrophuerotate)

***

### backdropInvert

Defined in: [src/engine/ui/components.ts:402](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L402)

#### Inherited from

[`UIButton`](API-Class-UIButton).[`backdropInvert`](API-Class-UIButton#backdropinvert)

***

### backdropOpacity

Defined in: [src/engine/ui/components.ts:403](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L403)

#### Inherited from

[`UIButton`](API-Class-UIButton).[`backdropOpacity`](API-Class-UIButton#backdropopacity)

***

### backdropSaturate

Defined in: [src/engine/ui/components.ts:404](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L404)

#### Inherited from

[`UIButton`](API-Class-UIButton).[`backdropSaturate`](API-Class-UIButton#backdropsaturate)

***

### backdropSepia

Defined in: [src/engine/ui/components.ts:405](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L405)

#### Inherited from

[`UIButton`](API-Class-UIButton).[`backdropSepia`](API-Class-UIButton#backdropsepia)

***

### backgroundColor

Defined in: [src/engine/ui/components.ts:416](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L416)

Null: transparent.

#### Inherited from

[`UIButton`](API-Class-UIButton).[`backgroundColor`](API-Class-UIButton#backgroundcolor)

***

### backgroundImage

Defined in: [src/engine/ui/components.ts:443](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L443)

Drawn over the background: `url(asset:images/wood.png)` (stretched to the box), `linear-gradient(angle, stops…)`
or `radial-gradient(stops…)` (a circle at the centre), stops being a colour and an optional position in `%`.
A gradient replaces `backgroundColor`. Empty: none.

#### Inherited from

[`UIButton`](API-Class-UIButton).[`backgroundImage`](API-Class-UIButton#backgroundimage)

***

### borderBottomLeftRadius

Defined in: [src/engine/ui/components.ts:437](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L437)

#### Inherited from

[`UIButton`](API-Class-UIButton).[`borderBottomLeftRadius`](API-Class-UIButton#borderbottomleftradius)

***

### borderBottomRightRadius

Defined in: [src/engine/ui/components.ts:436](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L436)

#### Inherited from

[`UIButton`](API-Class-UIButton).[`borderBottomRightRadius`](API-Class-UIButton#borderbottomrightradius)

***

### borderBottomWidth

Defined in: [src/engine/ui/components.ts:426](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L426)

#### Inherited from

[`UIButton`](API-Class-UIButton).[`borderBottomWidth`](API-Class-UIButton#borderbottomwidth)

***

### borderColor

Defined in: [src/engine/ui/components.ts:421](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L421)

#### Inherited from

[`UIButton`](API-Class-UIButton).[`borderColor`](API-Class-UIButton#bordercolor)

***

### borderLeftWidth

Defined in: [src/engine/ui/components.ts:427](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L427)

#### Inherited from

[`UIButton`](API-Class-UIButton).[`borderLeftWidth`](API-Class-UIButton#borderleftwidth)

***

### borderRadius

Defined in: [src/engine/ui/components.ts:418](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L418)

Every corner's radius, for the corners whose own radius below is -1.

#### Inherited from

[`UIButton`](API-Class-UIButton).[`borderRadius`](API-Class-UIButton#borderradius)

***

### borderRightWidth

Defined in: [src/engine/ui/components.ts:425](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L425)

#### Inherited from

[`UIButton`](API-Class-UIButton).[`borderRightWidth`](API-Class-UIButton#borderrightwidth)

***

### borderTopLeftRadius

Defined in: [src/engine/ui/components.ts:434](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L434)

One corner's radius in UI pixels; -1 (the default) takes `borderRadius`. A stylesheet's `border-radius` with two
to four values sets these, as CSS does (top-left, top-right, bottom-right, bottom-left).

#### Inherited from

[`UIButton`](API-Class-UIButton).[`borderTopLeftRadius`](API-Class-UIButton#bordertopleftradius)

***

### borderTopRightRadius

Defined in: [src/engine/ui/components.ts:435](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L435)

#### Inherited from

[`UIButton`](API-Class-UIButton).[`borderTopRightRadius`](API-Class-UIButton#bordertoprightradius)

***

### borderTopWidth

Defined in: [src/engine/ui/components.ts:424](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L424)

The border's width on one side (`border-top-width` …). Null (the default): `borderWidth`. Unequal sides draw each side as its own edge.

#### Inherited from

[`UIButton`](API-Class-UIButton).[`borderTopWidth`](API-Class-UIButton#bordertopwidth)

***

### borderWidth

Defined in: [src/engine/ui/components.ts:420](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L420)

The border's width on every side (`border-width` takes one to four values; `border` a width, `solid` or `none`, and a colour).

#### Inherited from

[`UIButton`](API-Class-UIButton).[`borderWidth`](API-Class-UIButton#borderwidth)

***

### bottom

Defined in: [src/engine/ui/components.ts:182](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L182)

#### Inherited from

[`UIButton`](API-Class-UIButton).[`bottom`](API-Class-UIButton#bottom)

***

### boxShadowBlur

Defined in: [src/engine/ui/components.ts:454](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L454)

How far the shadow blurs, in UI pixels (CSS's blur radius).

#### Inherited from

[`UIButton`](API-Class-UIButton).[`boxShadowBlur`](API-Class-UIButton#boxshadowblur)

***

### boxShadowColor

Defined in: [src/engine/ui/components.ts:448](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L448)

A shadow under the background, `box-shadow: offset-x offset-y blur colour` in a stylesheet (ADR 0422). It's
drawn by the background, so a panel without a `backgroundColor` or gradient casts none. Null: no shadow.

#### Inherited from

[`UIButton`](API-Class-UIButton).[`boxShadowColor`](API-Class-UIButton#boxshadowcolor)

***

### boxShadowOffsetX

Defined in: [src/engine/ui/components.ts:450](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L450)

The shadow's offset to the right, in UI pixels.

#### Inherited from

[`UIButton`](API-Class-UIButton).[`boxShadowOffsetX`](API-Class-UIButton#boxshadowoffsetx)

***

### boxShadowOffsetY

Defined in: [src/engine/ui/components.ts:452](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L452)

The shadow's offset down, in UI pixels.

#### Inherited from

[`UIButton`](API-Class-UIButton).[`boxShadowOffsetY`](API-Class-UIButton#boxshadowoffsety)

***

### changed

#### Get Signature

```ts
get changed(): boolean;
```

Defined in: [src/engine/ui/components.ts:795](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L795)

ADR 0428: true for the one frame the player changed it (typed, toggled, dragged, chose), in every phase of that frame; a script's write never counts.

##### Returns

`boolean`

#### Inherited from

[`UIButton`](API-Class-UIButton).[`changed`](API-Class-UIButton#changed)

***

### clicked

#### Get Signature

```ts
get clicked(): boolean;
```

Defined in: [src/engine/ui/components.ts:843](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L843)

True for the one frame a click on the button finished (pressed and released over it, or `submit` while it had focus), in every phase of that frame.

##### Returns

`boolean`

#### Inherited from

[`UIButton`](API-Class-UIButton).[`clicked`](API-Class-UIButton#clicked)

***

### direction

Defined in: [src/engine/ui/components.ts:326](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L326)

ADR 0432: its direction (CSS `direction`, HTML `dir`); null (the default) takes its parent's, and a canvas is `ltr`.
In `rtl` a row lays out from the right and a scroller's horizontal scrolling starts at the right: `scrollX` is 0
there and negative toward the left, as browsers' `scrollLeft`. A text's base direction (its runs' order, `start`/`end` alignment) is its own or an ancestor's `direction` when one is set, else the language's.

#### Inherited from

[`UIButton`](API-Class-UIButton).[`direction`](API-Class-UIButton#direction)

***

### display

Defined in: [src/engine/ui/components.ts:195](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L195)

`none` removes the element and its children from layout, drawing and the pointer, like CSS
`display: none`, while its node stays active (its scripts run, and its state reads as before).
`flex` (the default) lays it out.

#### Inherited from

[`UIButton`](API-Class-UIButton).[`display`](API-Class-UIButton#display)

***

### draggable

Defined in: [src/engine/ui/components.ts:332](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L332)

ADR 0426: a pointer press on it (or inside it) that moves starts a UI drag: `dragstart` on it, `drag` while it
moves, `dragenter`/`dragover`/`dragleave` on the elements under the pointer, `drop` where it's released (if a
`dragover` there was prevented), then `dragend`. HTML's `draggable` attribute.

#### Inherited from

[`UIButton`](API-Class-UIButton).[`draggable`](API-Class-UIButton#draggable)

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

[`UIButton`](API-Class-UIButton).[`enabled`](API-Class-UIButton#enabled)

***

### filterBlur

Defined in: [src/engine/ui/components.ts:370](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L370)

`blur()`: a Gaussian blur, its standard deviation in UI pixels. 0: none.

#### Inherited from

[`UIButton`](API-Class-UIButton).[`filterBlur`](API-Class-UIButton#filterblur)

***

### filterBrightness

Defined in: [src/engine/ui/components.ts:372](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L372)

`brightness()`: 1 as it is, 0 black, above 1 brighter.

#### Inherited from

[`UIButton`](API-Class-UIButton).[`filterBrightness`](API-Class-UIButton#filterbrightness)

***

### filterContrast

Defined in: [src/engine/ui/components.ts:374](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L374)

`contrast()`: 1 as it is, 0 flat grey.

#### Inherited from

[`UIButton`](API-Class-UIButton).[`filterContrast`](API-Class-UIButton#filtercontrast)

***

### filterDropShadowBlur

Defined in: [src/engine/ui/components.ts:392](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L392)

#### Inherited from

[`UIButton`](API-Class-UIButton).[`filterDropShadowBlur`](API-Class-UIButton#filterdropshadowblur)

***

### filterDropShadowColor

Defined in: [src/engine/ui/components.ts:388](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L388)

`drop-shadow()`'s colour: a shadow of what's drawn (its shape, not its box). Null: none.

#### Inherited from

[`UIButton`](API-Class-UIButton).[`filterDropShadowColor`](API-Class-UIButton#filterdropshadowcolor)

***

### filterDropShadowOffsetX

Defined in: [src/engine/ui/components.ts:390](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L390)

The drop shadow's offset right and down, and its blur, in UI pixels.

#### Inherited from

[`UIButton`](API-Class-UIButton).[`filterDropShadowOffsetX`](API-Class-UIButton#filterdropshadowoffsetx)

***

### filterDropShadowOffsetY

Defined in: [src/engine/ui/components.ts:391](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L391)

#### Inherited from

[`UIButton`](API-Class-UIButton).[`filterDropShadowOffsetY`](API-Class-UIButton#filterdropshadowoffsety)

***

### filterGrayscale

Defined in: [src/engine/ui/components.ts:376](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L376)

`grayscale()`: 0 as it is, 1 fully grey.

#### Inherited from

[`UIButton`](API-Class-UIButton).[`filterGrayscale`](API-Class-UIButton#filtergrayscale)

***

### filterHueRotate

Defined in: [src/engine/ui/components.ts:378](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L378)

`hue-rotate()`, in degrees.

#### Inherited from

[`UIButton`](API-Class-UIButton).[`filterHueRotate`](API-Class-UIButton#filterhuerotate)

***

### filterInvert

Defined in: [src/engine/ui/components.ts:380](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L380)

`invert()`: 0 as it is, 1 inverted.

#### Inherited from

[`UIButton`](API-Class-UIButton).[`filterInvert`](API-Class-UIButton#filterinvert)

***

### filterOpacity

Defined in: [src/engine/ui/components.ts:382](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L382)

`opacity()`: like `opacity`, applied as a filter step (after the ones before it). 1 as it is.

#### Inherited from

[`UIButton`](API-Class-UIButton).[`filterOpacity`](API-Class-UIButton#filteropacity)

***

### filterSaturate

Defined in: [src/engine/ui/components.ts:384](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L384)

`saturate()`: 1 as it is, 0 grey, above 1 more saturated.

#### Inherited from

[`UIButton`](API-Class-UIButton).[`filterSaturate`](API-Class-UIButton#filtersaturate)

***

### filterSepia

Defined in: [src/engine/ui/components.ts:386](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L386)

`sepia()`: 0 as it is, 1 fully sepia.

#### Inherited from

[`UIButton`](API-Class-UIButton).[`filterSepia`](API-Class-UIButton#filtersepia)

***

### flexBasis

Defined in: [src/engine/ui/components.ts:257](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L257)

Its size along the parent's direction before growing and shrinking: pixels, a percentage, or `"auto"` (its `width`/`height`).

#### Inherited from

[`UIButton`](API-Class-UIButton).[`flexBasis`](API-Class-UIButton#flexbasis)

***

### flexDirection

Defined in: [src/engine/ui/components.ts:166](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L166)

How this element lays out its children.

#### Inherited from

[`UIButton`](API-Class-UIButton).[`flexDirection`](API-Class-UIButton#flexdirection)

***

### flexGrow

Defined in: [src/engine/ui/components.ts:185](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L185)

How much of the parent's free space this element takes, relative to its siblings.

#### Inherited from

[`UIButton`](API-Class-UIButton).[`flexGrow`](API-Class-UIButton#flexgrow)

***

### flexShrink

Defined in: [src/engine/ui/components.ts:255](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L255)

How much this element shrinks, relative to its siblings, when they don't fit. Null (the default): its kind's,
as before: text shrinks (and wraps to what's left), other elements keep their size.

#### Inherited from

[`UIButton`](API-Class-UIButton).[`flexShrink`](API-Class-UIButton#flexshrink)

***

### flexWrap

Defined in: [src/engine/ui/components.ts:246](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L246)

Whether children that don't fit on one line wrap onto more (`wrap-reverse`: new lines go before the first).

#### Inherited from

[`UIButton`](API-Class-UIButton).[`flexWrap`](API-Class-UIButton#flexwrap)

***

### focusable

Defined in: [src/engine/ui/components.ts:758](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L758)

False takes it out of focus: navigation skips it and a click doesn't focus it.

#### Inherited from

[`UIButton`](API-Class-UIButton).[`focusable`](API-Class-UIButton#focusable)

***

### focusColor

Defined in: [src/engine/ui/components.ts:765](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L765)

Drawn while it has focus and the last UI input was navigation, not the pointer.

#### Inherited from

[`UIButton`](API-Class-UIButton).[`focusColor`](API-Class-UIButton#focuscolor)

***

### focused

#### Get Signature

```ts
get focused(): boolean;
```

Defined in: [src/engine/ui/components.ts:775](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L775)

True while it has focus (a click, a script or navigation gave it). Set it to focus or unfocus it.

##### Returns

`boolean`

#### Set Signature

```ts
set focused(value): void;
```

Defined in: [src/engine/ui/components.ts:779](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L779)

##### Parameters

###### value

`boolean`

##### Returns

`void`

#### Inherited from

[`UIButton`](API-Class-UIButton).[`focused`](API-Class-UIButton#focused)

***

### focusedChanged

#### Get Signature

```ts
get focusedChanged(): boolean;
```

Defined in: [src/engine/ui/components.ts:788](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L788)

True for the one frame the player (the pointer or navigation) gave it focus or took it away, in every phase of that frame.

##### Returns

`boolean`

#### Inherited from

[`UIButton`](API-Class-UIButton).[`focusedChanged`](API-Class-UIButton#focusedchanged)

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

[`UIButton`](API-Class-UIButton).[`gameObject`](API-Class-UIButton#gameobject)

***

### gap

Defined in: [src/engine/ui/components.ts:170](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L170)

Space between children.

#### Inherited from

[`UIButton`](API-Class-UIButton).[`gap`](API-Class-UIButton#gap)

***

### height

Defined in: [src/engine/ui/components.ts:177](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L177)

#### Inherited from

[`UIButton`](API-Class-UIButton).[`height`](API-Class-UIButton#height)

***

### hoverColor

Defined in: [src/engine/ui/components.ts:815](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L815)

#### Inherited from

[`UIButton`](API-Class-UIButton).[`hoverColor`](API-Class-UIButton#hovercolor)

***

### hovered

#### Get Signature

```ts
get hovered(): boolean;
```

Defined in: [src/engine/ui/components.ts:833](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L833)

True while the pointer is over the button (and it's interactable).

##### Returns

`boolean`

#### Inherited from

[`UIButton`](API-Class-UIButton).[`hovered`](API-Class-UIButton#hovered)

***

### inert

Defined in: [src/engine/ui/components.ts:223](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L223)

HTML's `inert`: the element and everything inside it are drawn as before but take no part in interaction: the
pointer passes through them (to what's behind), and they can't take focus or be navigated to (focus inside leaves).
Svelte's outros set it on outroing elements.

#### Inherited from

[`UIButton`](API-Class-UIButton).[`inert`](API-Class-UIButton#inert)

***

### interactable

Defined in: [src/engine/ui/components.ts:763](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L763)

False: it ignores the pointer (it still blocks it from the game), can't take focus, and matches `:disabled` (HTML's
`disabled` attribute sets it false). ADR 0428: every control has it (buttons, fields, checkboxes, sliders, selects…).

#### Inherited from

[`UIButton`](API-Class-UIButton).[`interactable`](API-Class-UIButton#interactable)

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

[`UIButton`](API-Class-UIButton).[`isActiveAndEnabled`](API-Class-UIButton#isactiveandenabled)

***

### justifyContent

Defined in: [src/engine/ui/components.ts:167](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L167)

#### Inherited from

[`UIButton`](API-Class-UIButton).[`justifyContent`](API-Class-UIButton#justifycontent)

***

### label

Defined in: [src/engine/ui/components.ts:1061](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L1061)

Its label in place of its text (HTML's `label` attribute); empty: its text.

***

### left

Defined in: [src/engine/ui/components.ts:183](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L183)

#### Inherited from

[`UIButton`](API-Class-UIButton).[`left`](API-Class-UIButton#left)

***

### margin

Defined in: [src/engine/ui/components.ts:174](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L174)

Space around the element, on every side.

#### Inherited from

[`UIButton`](API-Class-UIButton).[`margin`](API-Class-UIButton#margin)

***

### marginBottom

Defined in: [src/engine/ui/components.ts:237](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L237)

#### Inherited from

[`UIButton`](API-Class-UIButton).[`marginBottom`](API-Class-UIButton#marginbottom)

***

### marginLeft

Defined in: [src/engine/ui/components.ts:238](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L238)

#### Inherited from

[`UIButton`](API-Class-UIButton).[`marginLeft`](API-Class-UIButton#marginleft)

***

### marginRight

Defined in: [src/engine/ui/components.ts:236](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L236)

#### Inherited from

[`UIButton`](API-Class-UIButton).[`marginRight`](API-Class-UIButton#marginright)

***

### marginTop

Defined in: [src/engine/ui/components.ts:235](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L235)

Space around the element on one side (`margin-top` …; the `margin` shorthand takes one to four values). Null: `margin`.

#### Inherited from

[`UIButton`](API-Class-UIButton).[`marginTop`](API-Class-UIButton#margintop)

***

### maxHeight

Defined in: [src/engine/ui/components.ts:244](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L244)

#### Inherited from

[`UIButton`](API-Class-UIButton).[`maxHeight`](API-Class-UIButton#maxheight)

***

### maxWidth

Defined in: [src/engine/ui/components.ts:243](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L243)

The largest size layout gives it: pixels, a percentage of the parent, or `"none"` (no maximum).

#### Inherited from

[`UIButton`](API-Class-UIButton).[`maxWidth`](API-Class-UIButton#maxwidth)

***

### minHeight

Defined in: [src/engine/ui/components.ts:241](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L241)

#### Inherited from

[`UIButton`](API-Class-UIButton).[`minHeight`](API-Class-UIButton#minheight)

***

### minWidth

Defined in: [src/engine/ui/components.ts:240](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L240)

The smallest size layout gives it: pixels, a percentage of the parent, or `"auto"` (no minimum).

#### Inherited from

[`UIButton`](API-Class-UIButton).[`minWidth`](API-Class-UIButton#minwidth)

***

### navDown

Defined in: [src/engine/ui/components.ts:770](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L770)

#### Inherited from

[`UIButton`](API-Class-UIButton).[`navDown`](API-Class-UIButton#navdown)

***

### navigation

Defined in: [src/engine/ui/components.ts:767](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L767)

`auto`: explicit neighbours, else the nearest element that way; `explicit`: neighbours only; `none`: `navigate` doesn't leave it.

#### Inherited from

[`UIButton`](API-Class-UIButton).[`navigation`](API-Class-UIButton#navigation)

***

### navLeft

Defined in: [src/engine/ui/components.ts:771](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L771)

#### Inherited from

[`UIButton`](API-Class-UIButton).[`navLeft`](API-Class-UIButton#navleft)

***

### navRight

Defined in: [src/engine/ui/components.ts:772](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L772)

#### Inherited from

[`UIButton`](API-Class-UIButton).[`navRight`](API-Class-UIButton#navright)

***

### navUp

Defined in: [src/engine/ui/components.ts:769](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L769)

Explicit neighbours: where `navigate` up, down, left and right goes from here (null: the search, in `auto`).

#### Inherited from

[`UIButton`](API-Class-UIButton).[`navUp`](API-Class-UIButton#navup)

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

[`UIButton`](API-Class-UIButton).[`node`](API-Class-UIButton#node)

***

### opacity

Defined in: [src/engine/ui/components.ts:187](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L187)

0..1, multiplied into its children's.

#### Inherited from

[`UIButton`](API-Class-UIButton).[`opacity`](API-Class-UIButton#opacity)

***

### overflow

Defined in: [src/engine/ui/components.ts:267](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L267)

`hidden` clips its children to its padding box (inside its border): they are drawn and take the pointer only
there. It also draws them together, at its own place in the order (as an element with a `zIndex` does).
`auto` and `scroll` clip them the same way and scroll them (ADR 0427): by the wheel, a touch or pen drag, the
keyboard, a draggable scrollbar, navigation and `scrollX`/`scrollY`. The stylesheet's `overflow: x y` sets the
two axes (`overflowX`, `overflowY`).

#### Inherited from

[`UIButton`](API-Class-UIButton).[`overflow`](API-Class-UIButton#overflow)

***

### overflowX

Defined in: [src/engine/ui/components.ts:269](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L269)

ADR 0427: the horizontal axis's overflow (`overflow-x`); null (the default) takes `overflow`.

#### Inherited from

[`UIButton`](API-Class-UIButton).[`overflowX`](API-Class-UIButton#overflowx)

***

### overflowY

Defined in: [src/engine/ui/components.ts:271](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L271)

ADR 0427: the vertical axis's overflow (`overflow-y`); null takes `overflow`.

#### Inherited from

[`UIButton`](API-Class-UIButton).[`overflowY`](API-Class-UIButton#overflowy)

***

### overscrollBehavior

Defined in: [src/engine/ui/components.ts:284](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L284)

ADR 0427: `contain` or `none`: once it can't scroll further, the wheel and drags don't go on to scroll its ancestors.

#### Inherited from

[`UIButton`](API-Class-UIButton).[`overscrollBehavior`](API-Class-UIButton#overscrollbehavior)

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

[`UIButton`](API-Class-UIButton).[`owner`](API-Class-UIButton#owner)

***

### padding

Defined in: [src/engine/ui/components.ts:172](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L172)

Space inside the element, on every side.

#### Inherited from

[`UIButton`](API-Class-UIButton).[`padding`](API-Class-UIButton#padding)

***

### paddingBottom

Defined in: [src/engine/ui/components.ts:232](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L232)

#### Inherited from

[`UIButton`](API-Class-UIButton).[`paddingBottom`](API-Class-UIButton#paddingbottom)

***

### paddingLeft

Defined in: [src/engine/ui/components.ts:233](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L233)

#### Inherited from

[`UIButton`](API-Class-UIButton).[`paddingLeft`](API-Class-UIButton#paddingleft)

***

### paddingRight

Defined in: [src/engine/ui/components.ts:231](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L231)

#### Inherited from

[`UIButton`](API-Class-UIButton).[`paddingRight`](API-Class-UIButton#paddingright)

***

### paddingTop

Defined in: [src/engine/ui/components.ts:230](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L230)

Space inside the element on one side (`padding-top` …; the `padding` shorthand takes one to four values, as in
CSS). Null (the default): `padding`, the all-sides value.

#### Inherited from

[`UIButton`](API-Class-UIButton).[`paddingTop`](API-Class-UIButton#paddingtop)

***

### positionType

Defined in: [src/engine/ui/components.ts:179](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L179)

`absolute` takes the element out of its parent's flow, placed by `top/right/bottom/left`.

#### Inherited from

[`UIButton`](API-Class-UIButton).[`positionType`](API-Class-UIButton#positiontype)

***

### pressed

#### Get Signature

```ts
get pressed(): boolean;
```

Defined in: [src/engine/ui/components.ts:838](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L838)

True from the press on the button until the pointer button is released.

##### Returns

`boolean`

#### Inherited from

[`UIButton`](API-Class-UIButton).[`pressed`](API-Class-UIButton#pressed)

***

### pressedColor

Defined in: [src/engine/ui/components.ts:816](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L816)

#### Inherited from

[`UIButton`](API-Class-UIButton).[`pressedColor`](API-Class-UIButton#pressedcolor)

***

### raycastTarget

Defined in: [src/engine/ui/components.ts:210](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L210)

Whether the pointer stops at this element, like Unity's `Graphic.raycastTarget` (ADR 0385). True (the default):
a press over it goes to the UI, never to the game (`Input.pointerOverUI` is true), and reaches the button or
input field it's in, if any; over text, an image or a panel outside one, it does nothing. False: the pointer
passes through to whatever is behind it (other UI, or the game). Text, images, buttons and input fields stop
it; a panel only when it draws a background (even a transparent one) or a border, as a panel without either is
a layout box (Unity's empty RectTransform). Children aren't affected: each element has its own.

#### Inherited from

[`UIButton`](API-Class-UIButton).[`raycastTarget`](API-Class-UIButton#raycasttarget)

***

### right

Defined in: [src/engine/ui/components.ts:181](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L181)

#### Inherited from

[`UIButton`](API-Class-UIButton).[`right`](API-Class-UIButton#right)

***

### rotate

Defined in: [src/engine/ui/components.ts:353](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L353)

How far it's drawn turned clockwise about its transform origin, in degrees (`rotate: 45deg`, `0.25turn`, `1rad`).

#### Inherited from

[`UIButton`](API-Class-UIButton).[`rotate`](API-Class-UIButton#rotate)

***

### scaleX

Defined in: [src/engine/ui/components.ts:350](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L350)

How much it's drawn stretched across (`scale: 2` sets both; `scale: 2 1` each), about its transform origin. 1: as laid out.

#### Inherited from

[`UIButton`](API-Class-UIButton).[`scaleX`](API-Class-UIButton#scalex)

***

### scaleY

Defined in: [src/engine/ui/components.ts:351](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L351)

#### Inherited from

[`UIButton`](API-Class-UIButton).[`scaleY`](API-Class-UIButton#scaley)

***

### scrollbarGutter

Defined in: [src/engine/ui/components.ts:296](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L296)

ADR 0432: whether the vertical scrollbar's space is kept (`scrollbar-gutter`): `auto` draws the bar over the content;
`stable` (on an element that clips) reserves it beside the padding box, on the bar's side, whether or not the bar
shows, so `clientWidth` is smaller and the content doesn't move when it appears; `stable both-edges` on both sides.

#### Inherited from

[`UIButton`](API-Class-UIButton).[`scrollbarGutter`](API-Class-UIButton#scrollbargutter)

***

### scrollbarThumbColor

Defined in: [src/engine/ui/components.ts:288](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L288)

ADR 0427: its scrollbars' thumb colour (`scrollbar-color: thumb track`); null: the default, a light grey.

#### Inherited from

[`UIButton`](API-Class-UIButton).[`scrollbarThumbColor`](API-Class-UIButton#scrollbarthumbcolor)

***

### scrollbarTrackColor

Defined in: [src/engine/ui/components.ts:290](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L290)

ADR 0427: its scrollbars' track colour; null: the default, a faint dark strip.

#### Inherited from

[`UIButton`](API-Class-UIButton).[`scrollbarTrackColor`](API-Class-UIButton#scrollbartrackcolor)

***

### scrollbarWidth

Defined in: [src/engine/ui/components.ts:286](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L286)

ADR 0427: its scrollbars' thickness (`scrollbar-width`): `auto`, `thin` or `none`.

#### Inherited from

[`UIButton`](API-Class-UIButton).[`scrollbarWidth`](API-Class-UIButton#scrollbarwidth)

***

### scrollBehavior

Defined in: [src/engine/ui/components.ts:282](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L282)

ADR 0427: `smooth` animates scripted scrolling (`scrollTo`, `scrollBy`, `scrollIntoView` and navigation's); `auto` jumps.

#### Inherited from

[`UIButton`](API-Class-UIButton).[`scrollBehavior`](API-Class-UIButton#scrollbehavior)

***

### scrollMarginBottom

Defined in: [src/engine/ui/components.ts:319](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L319)

#### Inherited from

[`UIButton`](API-Class-UIButton).[`scrollMarginBottom`](API-Class-UIButton#scrollmarginbottom)

***

### scrollMarginLeft

Defined in: [src/engine/ui/components.ts:320](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L320)

#### Inherited from

[`UIButton`](API-Class-UIButton).[`scrollMarginLeft`](API-Class-UIButton#scrollmarginleft)

***

### scrollMarginRight

Defined in: [src/engine/ui/components.ts:318](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L318)

#### Inherited from

[`UIButton`](API-Class-UIButton).[`scrollMarginRight`](API-Class-UIButton#scrollmarginright)

***

### scrollMarginTop

Defined in: [src/engine/ui/components.ts:317](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L317)

ADR 0432: this element's snap area outset from its border box (`scroll-margin`), UI pixels per side.

#### Inherited from

[`UIButton`](API-Class-UIButton).[`scrollMarginTop`](API-Class-UIButton#scrollmargintop)

***

### scrollPaddingBottom

Defined in: [src/engine/ui/components.ts:314](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L314)

#### Inherited from

[`UIButton`](API-Class-UIButton).[`scrollPaddingBottom`](API-Class-UIButton#scrollpaddingbottom)

***

### scrollPaddingLeft

Defined in: [src/engine/ui/components.ts:315](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L315)

#### Inherited from

[`UIButton`](API-Class-UIButton).[`scrollPaddingLeft`](API-Class-UIButton#scrollpaddingleft)

***

### scrollPaddingRight

Defined in: [src/engine/ui/components.ts:313](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L313)

#### Inherited from

[`UIButton`](API-Class-UIButton).[`scrollPaddingRight`](API-Class-UIButton#scrollpaddingright)

***

### scrollPaddingTop

Defined in: [src/engine/ui/components.ts:312](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L312)

ADR 0432: a scroller's snapport inset from its padding box (`scroll-padding`), UI pixels per side.

#### Inherited from

[`UIButton`](API-Class-UIButton).[`scrollPaddingTop`](API-Class-UIButton#scrollpaddingtop)

***

### scrollSnapAlignBlock

Defined in: [src/engine/ui/components.ts:306](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L306)

ADR 0432: how this element lines up in its scroller when snapped, vertically (`scroll-snap-align`'s first value).

#### Inherited from

[`UIButton`](API-Class-UIButton).[`scrollSnapAlignBlock`](API-Class-UIButton#scrollsnapalignblock)

***

### scrollSnapAlignInline

Defined in: [src/engine/ui/components.ts:308](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L308)

ADR 0432: …and horizontally (`scroll-snap-align`'s second value; one value sets both).

#### Inherited from

[`UIButton`](API-Class-UIButton).[`scrollSnapAlignInline`](API-Class-UIButton#scrollsnapaligninline)

***

### scrollSnapAxis

Defined in: [src/engine/ui/components.ts:302](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L302)

ADR 0432: CSS Scroll Snap on a scroller (`scroll-snap-type: <axis> [mandatory | proximity]`): the axes it snaps
on. After the wheel settles, a touch drag's momentum, keys, `scrollTo`/`scrollBy`, `scrollIntoView` and
navigation, it rests where a descendant's `scroll-snap-align` says; after a layout change it snaps again.

#### Inherited from

[`UIButton`](API-Class-UIButton).[`scrollSnapAxis`](API-Class-UIButton#scrollsnapaxis)

***

### scrollSnapStop

Defined in: [src/engine/ui/components.ts:310](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L310)

ADR 0432: `always`: a scroll gesture stops at this element's snap position rather than passing over it.

#### Inherited from

[`UIButton`](API-Class-UIButton).[`scrollSnapStop`](API-Class-UIButton#scrollsnapstop)

***

### scrollSnapStrictness

Defined in: [src/engine/ui/components.ts:304](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L304)

ADR 0432: `mandatory` always rests on a snap position; `proximity` (the default) only near one.

#### Inherited from

[`UIButton`](API-Class-UIButton).[`scrollSnapStrictness`](API-Class-UIButton#scrollsnapstrictness)

***

### scrollX

Defined in: [src/engine/ui/components.ts:279](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L279)

ADR 0427: how far its content is scrolled right and down, in UI pixels (`scrollLeft`/`scrollTop` on the web).
Scripts write them; the UI core keeps them between 0 and how far the content reaches past its padding box, at
each layout. Only an element that clips (`overflow` other than `visible`) scrolls. ADR 0432: an axis whose content
starts at its far end (`row-reverse`, `column-reverse`, `direction: rtl`) is 0 showing that end and negative
toward the other, as CSSOM's offsets are.

#### Inherited from

[`UIButton`](API-Class-UIButton).[`scrollX`](API-Class-UIButton#scrollx)

***

### scrollY

Defined in: [src/engine/ui/components.ts:280](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L280)

#### Inherited from

[`UIButton`](API-Class-UIButton).[`scrollY`](API-Class-UIButton#scrolly)

***

### selected

Defined in: [src/engine/ui/components.ts:1059](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L1059)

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

[`UIButton`](API-Class-UIButton).[`time`](API-Class-UIButton#time)

***

### top

Defined in: [src/engine/ui/components.ts:180](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L180)

#### Inherited from

[`UIButton`](API-Class-UIButton).[`top`](API-Class-UIButton#top)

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

[`UIButton`](API-Class-UIButton).[`transform`](API-Class-UIButton#transform)

***

### transformMatrix

Defined in: [src/engine/ui/components.ts:365](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L365)

ADR 0430: a full 2D matrix applied after translate, rotate and scale, as `matrix(a, b, c, d, e, f)` (pixels); "" (the
default) for none. A stylesheet's `transform` list that doesn't fold into the three (one with `skew()`, `skewX()`,
`skewY()` or `matrix()`, or a rotation after an unequal scale) sets it. It animates as CSS interpolates matrices.

#### Inherited from

[`UIButton`](API-Class-UIButton).[`transformMatrix`](API-Class-UIButton#transformmatrix)

***

### transformOriginX

Defined in: [src/engine/ui/components.ts:358](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L358)

The point it turns and scales about, across its own box: pixels from its left edge, or a percentage of its width
(`transform-origin: left top`, `25% 75%`, `10px 4px`). Default: the middle.

#### Inherited from

[`UIButton`](API-Class-UIButton).[`transformOriginX`](API-Class-UIButton#transformoriginx)

***

### transformOriginY

Defined in: [src/engine/ui/components.ts:359](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L359)

#### Inherited from

[`UIButton`](API-Class-UIButton).[`transformOriginY`](API-Class-UIButton#transformoriginy)

***

### translateX

Defined in: [src/engine/ui/components.ts:346](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L346)

How far the element is drawn moved right: pixels, or a percentage of its own width (`"50%"`). A stylesheet's
`translate: x y` or `transform: translate(x, y)` sets it with `translateY`. (The `translate` attribute stays
HTML's localisation marker: in markup write `transform="translate(…)"` or `translate-x`.)

#### Inherited from

[`UIButton`](API-Class-UIButton).[`translateX`](API-Class-UIButton#translatex)

***

### translateY

Defined in: [src/engine/ui/components.ts:348](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L348)

How far it's drawn moved down: pixels, or a percentage of its own height.

#### Inherited from

[`UIButton`](API-Class-UIButton).[`translateY`](API-Class-UIButton#translatey)

***

### type

Defined in: [src/engine/ui/components.ts:821](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L821)

ADR 0428: what a click does inside a `UIForm`: `submit` (the default, as in HTML) sends the form's `submit` event,
`reset` puts its controls back as they were built, `button` nothing.

#### Inherited from

[`UIButton`](API-Class-UIButton).[`type`](API-Class-UIButton#type)

***

### value

Defined in: [src/engine/ui/components.ts:1058](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L1058)

What its select's `value` becomes when it's chosen; empty: its text.

***

### verticalAlign

Defined in: [src/engine/ui/components.ts:201](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L201)

Its place on a text's line (`vertical-align`), as an inline run or (ADR 0432) an atomic inline box: `sub` and `super`
lower and raise its baseline; `middle`, `top`, `bottom`, `text-top`, `text-bottom` align its box. Outside a text it
does nothing.

#### Inherited from

[`UIButton`](API-Class-UIButton).[`verticalAlign`](API-Class-UIButton#verticalalign)

***

### visible

Defined in: [src/engine/ui/components.ts:189](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L189)

False hides the element and its children but keeps its space (a disabled component or inactive node takes none).

#### Inherited from

[`UIButton`](API-Class-UIButton).[`visible`](API-Class-UIButton#visible)

***

### width

Defined in: [src/engine/ui/components.ts:176](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L176)

Pixels (`120`), a percentage of the parent (`"50%"`) or `"auto"` (sized by its content).

#### Inherited from

[`UIButton`](API-Class-UIButton).[`width`](API-Class-UIButton#width)

***

### willChange

Defined in: [src/engine/ui/components.ts:217](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L217)

CSS `will-change` (ADR 0666): anything but `auto` draws the element and its descendants in their own layer, a texture
drawn as a quad, so a change inside it redraws only that texture and moving it redraws nothing. For what moves or
changes often (a marker, a minimap, a clock); everything else is cheapest left in the canvas's base texture. Values
as in CSS (`transform`, `contents`, `opacity`, a comma list); not inherited.

#### Inherited from

[`UIButton`](API-Class-UIButton).[`willChange`](API-Class-UIButton#willchange)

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

[`UIButton`](API-Class-UIButton).[`world`](API-Class-UIButton#world)

***

### zIndex

Defined in: [src/engine/ui/components.ts:337](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L337)

Draw and pointer order among its siblings (higher on top, then document order), as in CSS. A non-zero value
draws the element and its children together, ordered within it.

#### Inherited from

[`UIButton`](API-Class-UIButton).[`zIndex`](API-Class-UIButton#zindex)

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

[`UIButton`](API-Class-UIButton).[`instantiate`](API-Class-UIButton#instantiate)
