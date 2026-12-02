# Class: UIAudio

Defined in: [src/engine/ui/components.ts:672](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L672)

ADR 0430: a sound (`<audio>` in Svelte UI). Not drawn (`display: none`, as an `<audio>` without controls). It plays
through the audio plugin: an `AudioSource` on its node, made the first time it plays, its mixer bus Master. The media
API is `UIVideo`'s; a script may hand `media` any media element instead (an `HTMLAudioElement`).

## Extends

- [`UIPanel`](API-Class-UIPanel)

## Implements

- `UIMediaElement`
- `UIMediaFields`

## Constructors

### Constructor

```ts
new UIAudio(): UIAudio;
```

Defined in: [src/engine/ui/components.ts:685](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L685)

#### Returns

`UIAudio`

#### Overrides

[`UIPanel`](API-Class-UIPanel).[`constructor`](API-Class-UIPanel#constructor)

## Accessors

### alignContent

Defined in: [src/engine/ui/components.ts:250](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L250)

How wrapped lines share the space across the direction (only with `flexWrap`).

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`alignContent`](API-Class-UIPanel#aligncontent)

***

### alignItems

Defined in: [src/engine/ui/components.ts:168](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L168)

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`alignItems`](API-Class-UIPanel#alignitems)

***

### alignSelf

Defined in: [src/engine/ui/components.ts:248](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L248)

This element's alignment across its parent's direction; `auto` takes the parent's `alignItems`.

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`alignSelf`](API-Class-UIPanel#alignself)

***

### aspectRatio

Defined in: [src/engine/ui/components.ts:259](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L259)

Width divided by height, kept when only one of them is set (`aspect-ratio: 16 / 9`); 0: none.

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`aspectRatio`](API-Class-UIPanel#aspectratio)

***

### autoplay

Defined in: [src/engine/ui/components.ts:675](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L675)

#### Implementation of

`UIMediaFields.autoplay`

***

### backdropBlur

Defined in: [src/engine/ui/components.ts:397](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L397)

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`backdropBlur`](API-Class-UIPanel#backdropblur)

***

### backdropBrightness

Defined in: [src/engine/ui/components.ts:398](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L398)

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`backdropBrightness`](API-Class-UIPanel#backdropbrightness)

***

### backdropContrast

Defined in: [src/engine/ui/components.ts:399](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L399)

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`backdropContrast`](API-Class-UIPanel#backdropcontrast)

***

### backdropDropShadowBlur

Defined in: [src/engine/ui/components.ts:409](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L409)

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`backdropDropShadowBlur`](API-Class-UIPanel#backdropdropshadowblur)

***

### backdropDropShadowColor

Defined in: [src/engine/ui/components.ts:406](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L406)

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`backdropDropShadowColor`](API-Class-UIPanel#backdropdropshadowcolor)

***

### backdropDropShadowOffsetX

Defined in: [src/engine/ui/components.ts:407](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L407)

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`backdropDropShadowOffsetX`](API-Class-UIPanel#backdropdropshadowoffsetx)

***

### backdropDropShadowOffsetY

Defined in: [src/engine/ui/components.ts:408](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L408)

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`backdropDropShadowOffsetY`](API-Class-UIPanel#backdropdropshadowoffsety)

***

### backdropGrayscale

Defined in: [src/engine/ui/components.ts:400](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L400)

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`backdropGrayscale`](API-Class-UIPanel#backdropgrayscale)

***

### backdropHueRotate

Defined in: [src/engine/ui/components.ts:401](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L401)

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`backdropHueRotate`](API-Class-UIPanel#backdrophuerotate)

***

### backdropInvert

Defined in: [src/engine/ui/components.ts:402](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L402)

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`backdropInvert`](API-Class-UIPanel#backdropinvert)

***

### backdropOpacity

Defined in: [src/engine/ui/components.ts:403](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L403)

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`backdropOpacity`](API-Class-UIPanel#backdropopacity)

***

### backdropSaturate

Defined in: [src/engine/ui/components.ts:404](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L404)

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`backdropSaturate`](API-Class-UIPanel#backdropsaturate)

***

### backdropSepia

Defined in: [src/engine/ui/components.ts:405](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L405)

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`backdropSepia`](API-Class-UIPanel#backdropsepia)

***

### backgroundColor

Defined in: [src/engine/ui/components.ts:416](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L416)

Null: transparent.

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`backgroundColor`](API-Class-UIPanel#backgroundcolor)

***

### backgroundImage

Defined in: [src/engine/ui/components.ts:443](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L443)

Drawn over the background: `url(asset:images/wood.png)` (stretched to the box), `linear-gradient(angle, stops…)`
or `radial-gradient(stops…)` (a circle at the centre), stops being a colour and an optional position in `%`.
A gradient replaces `backgroundColor`. Empty: none.

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`backgroundImage`](API-Class-UIPanel#backgroundimage)

***

### borderBottomLeftRadius

Defined in: [src/engine/ui/components.ts:437](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L437)

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`borderBottomLeftRadius`](API-Class-UIPanel#borderbottomleftradius)

***

### borderBottomRightRadius

Defined in: [src/engine/ui/components.ts:436](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L436)

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`borderBottomRightRadius`](API-Class-UIPanel#borderbottomrightradius)

***

### borderBottomWidth

Defined in: [src/engine/ui/components.ts:426](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L426)

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`borderBottomWidth`](API-Class-UIPanel#borderbottomwidth)

***

### borderColor

Defined in: [src/engine/ui/components.ts:421](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L421)

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`borderColor`](API-Class-UIPanel#bordercolor)

***

### borderLeftWidth

Defined in: [src/engine/ui/components.ts:427](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L427)

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`borderLeftWidth`](API-Class-UIPanel#borderleftwidth)

***

### borderRadius

Defined in: [src/engine/ui/components.ts:418](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L418)

Every corner's radius, for the corners whose own radius below is -1.

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`borderRadius`](API-Class-UIPanel#borderradius)

***

### borderRightWidth

Defined in: [src/engine/ui/components.ts:425](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L425)

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`borderRightWidth`](API-Class-UIPanel#borderrightwidth)

***

### borderTopLeftRadius

Defined in: [src/engine/ui/components.ts:434](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L434)

One corner's radius in UI pixels; -1 (the default) takes `borderRadius`. A stylesheet's `border-radius` with two
to four values sets these, as CSS does (top-left, top-right, bottom-right, bottom-left).

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`borderTopLeftRadius`](API-Class-UIPanel#bordertopleftradius)

***

### borderTopRightRadius

Defined in: [src/engine/ui/components.ts:435](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L435)

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`borderTopRightRadius`](API-Class-UIPanel#bordertoprightradius)

***

### borderTopWidth

Defined in: [src/engine/ui/components.ts:424](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L424)

The border's width on one side (`border-top-width` …). Null (the default): `borderWidth`. Unequal sides draw each side as its own edge.

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`borderTopWidth`](API-Class-UIPanel#bordertopwidth)

***

### borderWidth

Defined in: [src/engine/ui/components.ts:420](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L420)

The border's width on every side (`border-width` takes one to four values; `border` a width, `solid` or `none`, and a colour).

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`borderWidth`](API-Class-UIPanel#borderwidth)

***

### bottom

Defined in: [src/engine/ui/components.ts:182](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L182)

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`bottom`](API-Class-UIPanel#bottom)

***

### boxShadowBlur

Defined in: [src/engine/ui/components.ts:454](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L454)

How far the shadow blurs, in UI pixels (CSS's blur radius).

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`boxShadowBlur`](API-Class-UIPanel#boxshadowblur)

***

### boxShadowColor

Defined in: [src/engine/ui/components.ts:448](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L448)

A shadow under the background, `box-shadow: offset-x offset-y blur colour` in a stylesheet (ADR 0422). It's
drawn by the background, so a panel without a `backgroundColor` or gradient casts none. Null: no shadow.

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`boxShadowColor`](API-Class-UIPanel#boxshadowcolor)

***

### boxShadowOffsetX

Defined in: [src/engine/ui/components.ts:450](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L450)

The shadow's offset to the right, in UI pixels.

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`boxShadowOffsetX`](API-Class-UIPanel#boxshadowoffsetx)

***

### boxShadowOffsetY

Defined in: [src/engine/ui/components.ts:452](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L452)

The shadow's offset down, in UI pixels.

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`boxShadowOffsetY`](API-Class-UIPanel#boxshadowoffsety)

***

### currentTime

#### Get Signature

```ts
get currentTime(): number;
```

Defined in: [src/engine/ui/components.ts:715](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L715)

##### Returns

`number`

#### Set Signature

```ts
set currentTime(seconds): void;
```

Defined in: [src/engine/ui/components.ts:719](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L719)

##### Parameters

###### seconds

`number`

##### Returns

`void`

***

### direction

Defined in: [src/engine/ui/components.ts:326](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L326)

ADR 0432: its direction (CSS `direction`, HTML `dir`); null (the default) takes its parent's, and a canvas is `ltr`.
In `rtl` a row lays out from the right and a scroller's horizontal scrolling starts at the right: `scrollX` is 0
there and negative toward the left, as browsers' `scrollLeft`. A text's base direction (its runs' order, `start`/`end` alignment) is its own or an ancestor's `direction` when one is set, else the language's.

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`direction`](API-Class-UIPanel#direction)

***

### display

Defined in: [src/engine/ui/components.ts:195](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L195)

`none` removes the element and its children from layout, drawing and the pointer, like CSS
`display: none`, while its node stays active (its scripts run, and its state reads as before).
`flex` (the default) lays it out.

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`display`](API-Class-UIPanel#display)

***

### draggable

Defined in: [src/engine/ui/components.ts:332](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L332)

ADR 0426: a pointer press on it (or inside it) that moves starts a UI drag: `dragstart` on it, `drag` while it
moves, `dragenter`/`dragover`/`dragleave` on the elements under the pointer, `drop` where it's released (if a
`dragover` there was prevented), then `dragend`. HTML's `draggable` attribute.

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`draggable`](API-Class-UIPanel#draggable)

***

### duration

#### Get Signature

```ts
get duration(): number;
```

Defined in: [src/engine/ui/components.ts:723](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L723)

##### Returns

`number`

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

[`UIPanel`](API-Class-UIPanel).[`enabled`](API-Class-UIPanel#enabled)

***

### ended

#### Get Signature

```ts
get ended(): boolean;
```

Defined in: [src/engine/ui/components.ts:711](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L711)

##### Returns

`boolean`

***

### filterBlur

Defined in: [src/engine/ui/components.ts:370](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L370)

`blur()`: a Gaussian blur, its standard deviation in UI pixels. 0: none.

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`filterBlur`](API-Class-UIPanel#filterblur)

***

### filterBrightness

Defined in: [src/engine/ui/components.ts:372](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L372)

`brightness()`: 1 as it is, 0 black, above 1 brighter.

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`filterBrightness`](API-Class-UIPanel#filterbrightness)

***

### filterContrast

Defined in: [src/engine/ui/components.ts:374](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L374)

`contrast()`: 1 as it is, 0 flat grey.

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`filterContrast`](API-Class-UIPanel#filtercontrast)

***

### filterDropShadowBlur

Defined in: [src/engine/ui/components.ts:392](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L392)

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`filterDropShadowBlur`](API-Class-UIPanel#filterdropshadowblur)

***

### filterDropShadowColor

Defined in: [src/engine/ui/components.ts:388](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L388)

`drop-shadow()`'s colour: a shadow of what's drawn (its shape, not its box). Null: none.

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`filterDropShadowColor`](API-Class-UIPanel#filterdropshadowcolor)

***

### filterDropShadowOffsetX

Defined in: [src/engine/ui/components.ts:390](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L390)

The drop shadow's offset right and down, and its blur, in UI pixels.

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`filterDropShadowOffsetX`](API-Class-UIPanel#filterdropshadowoffsetx)

***

### filterDropShadowOffsetY

Defined in: [src/engine/ui/components.ts:391](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L391)

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`filterDropShadowOffsetY`](API-Class-UIPanel#filterdropshadowoffsety)

***

### filterGrayscale

Defined in: [src/engine/ui/components.ts:376](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L376)

`grayscale()`: 0 as it is, 1 fully grey.

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`filterGrayscale`](API-Class-UIPanel#filtergrayscale)

***

### filterHueRotate

Defined in: [src/engine/ui/components.ts:378](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L378)

`hue-rotate()`, in degrees.

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`filterHueRotate`](API-Class-UIPanel#filterhuerotate)

***

### filterInvert

Defined in: [src/engine/ui/components.ts:380](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L380)

`invert()`: 0 as it is, 1 inverted.

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`filterInvert`](API-Class-UIPanel#filterinvert)

***

### filterOpacity

Defined in: [src/engine/ui/components.ts:382](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L382)

`opacity()`: like `opacity`, applied as a filter step (after the ones before it). 1 as it is.

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`filterOpacity`](API-Class-UIPanel#filteropacity)

***

### filterSaturate

Defined in: [src/engine/ui/components.ts:384](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L384)

`saturate()`: 1 as it is, 0 grey, above 1 more saturated.

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`filterSaturate`](API-Class-UIPanel#filtersaturate)

***

### filterSepia

Defined in: [src/engine/ui/components.ts:386](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L386)

`sepia()`: 0 as it is, 1 fully sepia.

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`filterSepia`](API-Class-UIPanel#filtersepia)

***

### flexBasis

Defined in: [src/engine/ui/components.ts:257](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L257)

Its size along the parent's direction before growing and shrinking: pixels, a percentage, or `"auto"` (its `width`/`height`).

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`flexBasis`](API-Class-UIPanel#flexbasis)

***

### flexDirection

Defined in: [src/engine/ui/components.ts:166](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L166)

How this element lays out its children.

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`flexDirection`](API-Class-UIPanel#flexdirection)

***

### flexGrow

Defined in: [src/engine/ui/components.ts:185](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L185)

How much of the parent's free space this element takes, relative to its siblings.

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`flexGrow`](API-Class-UIPanel#flexgrow)

***

### flexShrink

Defined in: [src/engine/ui/components.ts:255](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L255)

How much this element shrinks, relative to its siblings, when they don't fit. Null (the default): its kind's,
as before: text shrinks (and wraps to what's left), other elements keep their size.

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`flexShrink`](API-Class-UIPanel#flexshrink)

***

### flexWrap

Defined in: [src/engine/ui/components.ts:246](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L246)

Whether children that don't fit on one line wrap onto more (`wrap-reverse`: new lines go before the first).

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`flexWrap`](API-Class-UIPanel#flexwrap)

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

[`UIPanel`](API-Class-UIPanel).[`gameObject`](API-Class-UIPanel#gameobject)

***

### gap

Defined in: [src/engine/ui/components.ts:170](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L170)

Space between children.

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`gap`](API-Class-UIPanel#gap)

***

### height

Defined in: [src/engine/ui/components.ts:177](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L177)

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`height`](API-Class-UIPanel#height)

***

### inert

Defined in: [src/engine/ui/components.ts:223](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L223)

HTML's `inert`: the element and everything inside it are drawn as before but take no part in interaction: the
pointer passes through them (to what's behind), and they can't take focus or be navigated to (focus inside leaves).
Svelte's outros set it on outroing elements.

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`inert`](API-Class-UIPanel#inert)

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

[`UIPanel`](API-Class-UIPanel).[`isActiveAndEnabled`](API-Class-UIPanel#isactiveandenabled)

***

### justifyContent

Defined in: [src/engine/ui/components.ts:167](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L167)

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`justifyContent`](API-Class-UIPanel#justifycontent)

***

### left

Defined in: [src/engine/ui/components.ts:183](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L183)

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`left`](API-Class-UIPanel#left)

***

### loop

Defined in: [src/engine/ui/components.ts:676](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L676)

#### Implementation of

`UIMediaFields.loop`

***

### margin

Defined in: [src/engine/ui/components.ts:174](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L174)

Space around the element, on every side.

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`margin`](API-Class-UIPanel#margin)

***

### marginBottom

Defined in: [src/engine/ui/components.ts:237](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L237)

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`marginBottom`](API-Class-UIPanel#marginbottom)

***

### marginLeft

Defined in: [src/engine/ui/components.ts:238](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L238)

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`marginLeft`](API-Class-UIPanel#marginleft)

***

### marginRight

Defined in: [src/engine/ui/components.ts:236](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L236)

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`marginRight`](API-Class-UIPanel#marginright)

***

### marginTop

Defined in: [src/engine/ui/components.ts:235](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L235)

Space around the element on one side (`margin-top` …; the `margin` shorthand takes one to four values). Null: `margin`.

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`marginTop`](API-Class-UIPanel#margintop)

***

### maxHeight

Defined in: [src/engine/ui/components.ts:244](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L244)

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`maxHeight`](API-Class-UIPanel#maxheight)

***

### maxWidth

Defined in: [src/engine/ui/components.ts:243](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L243)

The largest size layout gives it: pixels, a percentage of the parent, or `"none"` (no maximum).

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`maxWidth`](API-Class-UIPanel#maxwidth)

***

### media

#### Get Signature

```ts
get media(): UIMediaSource | null;
```

Defined in: [src/engine/ui/components.ts:691](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L691)

##### Returns

[`UIMediaSource`](API-Interface-UIMediaSource) \| `null`

#### Set Signature

```ts
set media(source): void;
```

Defined in: [src/engine/ui/components.ts:695](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L695)

##### Parameters

###### source

[`UIMediaSource`](API-Interface-UIMediaSource) \| `null`

##### Returns

`void`

***

### minHeight

Defined in: [src/engine/ui/components.ts:241](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L241)

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`minHeight`](API-Class-UIPanel#minheight)

***

### minWidth

Defined in: [src/engine/ui/components.ts:240](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L240)

The smallest size layout gives it: pixels, a percentage of the parent, or `"auto"` (no minimum).

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`minWidth`](API-Class-UIPanel#minwidth)

***

### muted

Defined in: [src/engine/ui/components.ts:677](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L677)

#### Implementation of

`UIMediaFields.muted`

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

[`UIPanel`](API-Class-UIPanel).[`node`](API-Class-UIPanel#node)

***

### opacity

Defined in: [src/engine/ui/components.ts:187](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L187)

0..1, multiplied into its children's.

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`opacity`](API-Class-UIPanel#opacity)

***

### overflow

Defined in: [src/engine/ui/components.ts:267](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L267)

`hidden` clips its children to its padding box (inside its border): they are drawn and take the pointer only
there. It also draws them together, at its own place in the order (as an element with a `zIndex` does).
`auto` and `scroll` clip them the same way and scroll them (ADR 0427): by the wheel, a touch or pen drag, the
keyboard, a draggable scrollbar, navigation and `scrollX`/`scrollY`. The stylesheet's `overflow: x y` sets the
two axes (`overflowX`, `overflowY`).

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`overflow`](API-Class-UIPanel#overflow)

***

### overflowX

Defined in: [src/engine/ui/components.ts:269](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L269)

ADR 0427: the horizontal axis's overflow (`overflow-x`); null (the default) takes `overflow`.

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`overflowX`](API-Class-UIPanel#overflowx)

***

### overflowY

Defined in: [src/engine/ui/components.ts:271](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L271)

ADR 0427: the vertical axis's overflow (`overflow-y`); null takes `overflow`.

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`overflowY`](API-Class-UIPanel#overflowy)

***

### overscrollBehavior

Defined in: [src/engine/ui/components.ts:284](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L284)

ADR 0427: `contain` or `none`: once it can't scroll further, the wheel and drags don't go on to scroll its ancestors.

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`overscrollBehavior`](API-Class-UIPanel#overscrollbehavior)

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

[`UIPanel`](API-Class-UIPanel).[`owner`](API-Class-UIPanel#owner)

***

### padding

Defined in: [src/engine/ui/components.ts:172](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L172)

Space inside the element, on every side.

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`padding`](API-Class-UIPanel#padding)

***

### paddingBottom

Defined in: [src/engine/ui/components.ts:232](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L232)

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`paddingBottom`](API-Class-UIPanel#paddingbottom)

***

### paddingLeft

Defined in: [src/engine/ui/components.ts:233](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L233)

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`paddingLeft`](API-Class-UIPanel#paddingleft)

***

### paddingRight

Defined in: [src/engine/ui/components.ts:231](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L231)

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`paddingRight`](API-Class-UIPanel#paddingright)

***

### paddingTop

Defined in: [src/engine/ui/components.ts:230](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L230)

Space inside the element on one side (`padding-top` …; the `padding` shorthand takes one to four values, as in
CSS). Null (the default): `padding`, the all-sides value.

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`paddingTop`](API-Class-UIPanel#paddingtop)

***

### paused

#### Get Signature

```ts
get paused(): boolean;
```

Defined in: [src/engine/ui/components.ts:707](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L707)

##### Returns

`boolean`

***

### playbackRate

Defined in: [src/engine/ui/components.ts:680](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L680)

1: normal speed. Through the engine's audio it changes the pitch too.

#### Implementation of

`UIMediaFields.playbackRate`

***

### positionType

Defined in: [src/engine/ui/components.ts:179](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L179)

`absolute` takes the element out of its parent's flow, placed by `top/right/bottom/left`.

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`positionType`](API-Class-UIPanel#positiontype)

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

[`UIPanel`](API-Class-UIPanel).[`raycastTarget`](API-Class-UIPanel#raycasttarget)

***

### right

Defined in: [src/engine/ui/components.ts:181](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L181)

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`right`](API-Class-UIPanel#right)

***

### rotate

Defined in: [src/engine/ui/components.ts:353](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L353)

How far it's drawn turned clockwise about its transform origin, in degrees (`rotate: 45deg`, `0.25turn`, `1rad`).

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`rotate`](API-Class-UIPanel#rotate)

***

### scaleX

Defined in: [src/engine/ui/components.ts:350](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L350)

How much it's drawn stretched across (`scale: 2` sets both; `scale: 2 1` each), about its transform origin. 1: as laid out.

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`scaleX`](API-Class-UIPanel#scalex)

***

### scaleY

Defined in: [src/engine/ui/components.ts:351](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L351)

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`scaleY`](API-Class-UIPanel#scaley)

***

### scrollbarGutter

Defined in: [src/engine/ui/components.ts:296](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L296)

ADR 0432: whether the vertical scrollbar's space is kept (`scrollbar-gutter`): `auto` draws the bar over the content;
`stable` (on an element that clips) reserves it beside the padding box, on the bar's side, whether or not the bar
shows, so `clientWidth` is smaller and the content doesn't move when it appears; `stable both-edges` on both sides.

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`scrollbarGutter`](API-Class-UIPanel#scrollbargutter)

***

### scrollbarThumbColor

Defined in: [src/engine/ui/components.ts:288](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L288)

ADR 0427: its scrollbars' thumb colour (`scrollbar-color: thumb track`); null: the default, a light grey.

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`scrollbarThumbColor`](API-Class-UIPanel#scrollbarthumbcolor)

***

### scrollbarTrackColor

Defined in: [src/engine/ui/components.ts:290](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L290)

ADR 0427: its scrollbars' track colour; null: the default, a faint dark strip.

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`scrollbarTrackColor`](API-Class-UIPanel#scrollbartrackcolor)

***

### scrollbarWidth

Defined in: [src/engine/ui/components.ts:286](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L286)

ADR 0427: its scrollbars' thickness (`scrollbar-width`): `auto`, `thin` or `none`.

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`scrollbarWidth`](API-Class-UIPanel#scrollbarwidth)

***

### scrollBehavior

Defined in: [src/engine/ui/components.ts:282](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L282)

ADR 0427: `smooth` animates scripted scrolling (`scrollTo`, `scrollBy`, `scrollIntoView` and navigation's); `auto` jumps.

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`scrollBehavior`](API-Class-UIPanel#scrollbehavior)

***

### scrollMarginBottom

Defined in: [src/engine/ui/components.ts:319](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L319)

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`scrollMarginBottom`](API-Class-UIPanel#scrollmarginbottom)

***

### scrollMarginLeft

Defined in: [src/engine/ui/components.ts:320](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L320)

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`scrollMarginLeft`](API-Class-UIPanel#scrollmarginleft)

***

### scrollMarginRight

Defined in: [src/engine/ui/components.ts:318](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L318)

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`scrollMarginRight`](API-Class-UIPanel#scrollmarginright)

***

### scrollMarginTop

Defined in: [src/engine/ui/components.ts:317](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L317)

ADR 0432: this element's snap area outset from its border box (`scroll-margin`), UI pixels per side.

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`scrollMarginTop`](API-Class-UIPanel#scrollmargintop)

***

### scrollPaddingBottom

Defined in: [src/engine/ui/components.ts:314](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L314)

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`scrollPaddingBottom`](API-Class-UIPanel#scrollpaddingbottom)

***

### scrollPaddingLeft

Defined in: [src/engine/ui/components.ts:315](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L315)

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`scrollPaddingLeft`](API-Class-UIPanel#scrollpaddingleft)

***

### scrollPaddingRight

Defined in: [src/engine/ui/components.ts:313](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L313)

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`scrollPaddingRight`](API-Class-UIPanel#scrollpaddingright)

***

### scrollPaddingTop

Defined in: [src/engine/ui/components.ts:312](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L312)

ADR 0432: a scroller's snapport inset from its padding box (`scroll-padding`), UI pixels per side.

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`scrollPaddingTop`](API-Class-UIPanel#scrollpaddingtop)

***

### scrollSnapAlignBlock

Defined in: [src/engine/ui/components.ts:306](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L306)

ADR 0432: how this element lines up in its scroller when snapped, vertically (`scroll-snap-align`'s first value).

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`scrollSnapAlignBlock`](API-Class-UIPanel#scrollsnapalignblock)

***

### scrollSnapAlignInline

Defined in: [src/engine/ui/components.ts:308](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L308)

ADR 0432: …and horizontally (`scroll-snap-align`'s second value; one value sets both).

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`scrollSnapAlignInline`](API-Class-UIPanel#scrollsnapaligninline)

***

### scrollSnapAxis

Defined in: [src/engine/ui/components.ts:302](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L302)

ADR 0432: CSS Scroll Snap on a scroller (`scroll-snap-type: <axis> [mandatory | proximity]`): the axes it snaps
on. After the wheel settles, a touch drag's momentum, keys, `scrollTo`/`scrollBy`, `scrollIntoView` and
navigation, it rests where a descendant's `scroll-snap-align` says; after a layout change it snaps again.

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`scrollSnapAxis`](API-Class-UIPanel#scrollsnapaxis)

***

### scrollSnapStop

Defined in: [src/engine/ui/components.ts:310](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L310)

ADR 0432: `always`: a scroll gesture stops at this element's snap position rather than passing over it.

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`scrollSnapStop`](API-Class-UIPanel#scrollsnapstop)

***

### scrollSnapStrictness

Defined in: [src/engine/ui/components.ts:304](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L304)

ADR 0432: `mandatory` always rests on a snap position; `proximity` (the default) only near one.

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`scrollSnapStrictness`](API-Class-UIPanel#scrollsnapstrictness)

***

### scrollX

Defined in: [src/engine/ui/components.ts:279](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L279)

ADR 0427: how far its content is scrolled right and down, in UI pixels (`scrollLeft`/`scrollTop` on the web).
Scripts write them; the UI core keeps them between 0 and how far the content reaches past its padding box, at
each layout. Only an element that clips (`overflow` other than `visible`) scrolls. ADR 0432: an axis whose content
starts at its far end (`row-reverse`, `column-reverse`, `direction: rtl`) is 0 showing that end and negative
toward the other, as CSSOM's offsets are.

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`scrollX`](API-Class-UIPanel#scrollx)

***

### scrollY

Defined in: [src/engine/ui/components.ts:280](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L280)

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`scrollY`](API-Class-UIPanel#scrolly)

***

### src

Defined in: [src/engine/ui/components.ts:674](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L674)

The sound: a clip in the project (`asset:sounds/theme.ogg`).

#### Implementation of

`UIMediaFields.src`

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

[`UIPanel`](API-Class-UIPanel).[`time`](API-Class-UIPanel#time)

***

### top

Defined in: [src/engine/ui/components.ts:180](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L180)

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`top`](API-Class-UIPanel#top)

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

[`UIPanel`](API-Class-UIPanel).[`transform`](API-Class-UIPanel#transform)

***

### transformMatrix

Defined in: [src/engine/ui/components.ts:365](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L365)

ADR 0430: a full 2D matrix applied after translate, rotate and scale, as `matrix(a, b, c, d, e, f)` (pixels); "" (the
default) for none. A stylesheet's `transform` list that doesn't fold into the three (one with `skew()`, `skewX()`,
`skewY()` or `matrix()`, or a rotation after an unequal scale) sets it. It animates as CSS interpolates matrices.

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`transformMatrix`](API-Class-UIPanel#transformmatrix)

***

### transformOriginX

Defined in: [src/engine/ui/components.ts:358](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L358)

The point it turns and scales about, across its own box: pixels from its left edge, or a percentage of its width
(`transform-origin: left top`, `25% 75%`, `10px 4px`). Default: the middle.

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`transformOriginX`](API-Class-UIPanel#transformoriginx)

***

### transformOriginY

Defined in: [src/engine/ui/components.ts:359](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L359)

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`transformOriginY`](API-Class-UIPanel#transformoriginy)

***

### translateX

Defined in: [src/engine/ui/components.ts:346](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L346)

How far the element is drawn moved right: pixels, or a percentage of its own width (`"50%"`). A stylesheet's
`translate: x y` or `transform: translate(x, y)` sets it with `translateY`. (The `translate` attribute stays
HTML's localisation marker: in markup write `transform="translate(…)"` or `translate-x`.)

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`translateX`](API-Class-UIPanel#translatex)

***

### translateY

Defined in: [src/engine/ui/components.ts:348](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L348)

How far it's drawn moved down: pixels, or a percentage of its own height.

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`translateY`](API-Class-UIPanel#translatey)

***

### verticalAlign

Defined in: [src/engine/ui/components.ts:201](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L201)

Its place on a text's line (`vertical-align`), as an inline run or (ADR 0432) an atomic inline box: `sub` and `super`
lower and raise its baseline; `middle`, `top`, `bottom`, `text-top`, `text-bottom` align its box. Outside a text it
does nothing.

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`verticalAlign`](API-Class-UIPanel#verticalalign)

***

### visible

Defined in: [src/engine/ui/components.ts:189](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L189)

False hides the element and its children but keeps its space (a disabled component or inactive node takes none).

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`visible`](API-Class-UIPanel#visible)

***

### volume

Defined in: [src/engine/ui/components.ts:678](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L678)

#### Implementation of

`UIMediaFields.volume`

***

### width

Defined in: [src/engine/ui/components.ts:176](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L176)

Pixels (`120`), a percentage of the parent (`"50%"`) or `"auto"` (sized by its content).

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`width`](API-Class-UIPanel#width)

***

### willChange

Defined in: [src/engine/ui/components.ts:217](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L217)

CSS `will-change` (ADR 0666): anything but `auto` draws the element and its descendants in their own layer, a texture
drawn as a quad, so a change inside it redraws only that texture and moving it redraws nothing. For what moves or
changes often (a marker, a minimap, a clock); everything else is cheapest left in the canvas's base texture. Values
as in CSS (`transform`, `contents`, `opacity`, a comma list); not inherited.

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`willChange`](API-Class-UIPanel#willchange)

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

[`UIPanel`](API-Class-UIPanel).[`world`](API-Class-UIPanel#world)

***

### zIndex

Defined in: [src/engine/ui/components.ts:337](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L337)

Draw and pointer order among its siblings (higher on top, then document order), as in CSS. A non-zero value
draws the element and its children together, ordered within it.

#### Inherited from

[`UIPanel`](API-Class-UIPanel).[`zIndex`](API-Class-UIPanel#zindex)

## Methods

### \_onDetach()

```ts
_onDetach(): void;
```

Defined in: [src/engine/ui/components.ts:745](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L745)

#### Returns

`void`

#### Overrides

`UIPanel._onDetach`

***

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

[`UIPanel`](API-Class-UIPanel).[`instantiate`](API-Class-UIPanel#instantiate)

***

### off()

```ts
off(type, listener): void;
```

Defined in: [src/engine/ui/components.ts:731](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L731)

#### Parameters

##### type

  \| `"playing"`
  \| `"waiting"`
  \| `"error"`
  \| `"play"`
  \| `"pause"`
  \| `"ended"`
  \| `"timeupdate"`
  \| `"durationchange"`
  \| `"loadedmetadata"`
  \| `"loadeddata"`
  \| `"canplay"`
  \| `"canplaythrough"`
  \| `"volumechange"`
  \| `"ratechange"`
  \| `"seeking"`
  \| `"seeked"`
  \| `"progress"`
  \| `"emptied"`

##### listener

(`e`) => `void`

#### Returns

`void`

***

### on()

```ts
on(type, listener): void;
```

Defined in: [src/engine/ui/components.ts:727](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L727)

#### Parameters

##### type

  \| `"playing"`
  \| `"waiting"`
  \| `"error"`
  \| `"play"`
  \| `"pause"`
  \| `"ended"`
  \| `"timeupdate"`
  \| `"durationchange"`
  \| `"loadedmetadata"`
  \| `"loadeddata"`
  \| `"canplay"`
  \| `"canplaythrough"`
  \| `"volumechange"`
  \| `"ratechange"`
  \| `"seeking"`
  \| `"seeked"`
  \| `"progress"`
  \| `"emptied"`

##### listener

(`e`) => `void`

#### Returns

`void`

***

### pause()

```ts
pause(): void;
```

Defined in: [src/engine/ui/components.ts:703](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L703)

#### Returns

`void`

***

### play()

```ts
play(): Promise<void>;
```

Defined in: [src/engine/ui/components.ts:699](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L699)

#### Returns

`Promise`\<`void`\>
