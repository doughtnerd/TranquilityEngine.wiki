# Class: UIInputField

Defined in: [src/engine/ui/components.ts:858](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L858)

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

Defined in: [src/engine/ui/components.ts:885](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L885)

#### Returns

`UIInputField`

#### Overrides

`UIFocusable.constructor`

## Accessors

### alignContent

Defined in: [src/engine/ui/components.ts:250](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L250)

How wrapped lines share the space across the direction (only with `flexWrap`).

#### Inherited from

`UIFocusable.alignContent`

***

### alignItems

Defined in: [src/engine/ui/components.ts:168](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L168)

#### Inherited from

`UIFocusable.alignItems`

***

### alignSelf

Defined in: [src/engine/ui/components.ts:248](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L248)

This element's alignment across its parent's direction; `auto` takes the parent's `alignItems`.

#### Inherited from

`UIFocusable.alignSelf`

***

### aspectRatio

Defined in: [src/engine/ui/components.ts:259](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L259)

Width divided by height, kept when only one of them is set (`aspect-ratio: 16 / 9`); 0: none.

#### Inherited from

`UIFocusable.aspectRatio`

***

### backdropBlur

Defined in: [src/engine/ui/components.ts:397](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L397)

#### Inherited from

`UIFocusable.backdropBlur`

***

### backdropBrightness

Defined in: [src/engine/ui/components.ts:398](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L398)

#### Inherited from

`UIFocusable.backdropBrightness`

***

### backdropContrast

Defined in: [src/engine/ui/components.ts:399](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L399)

#### Inherited from

`UIFocusable.backdropContrast`

***

### backdropDropShadowBlur

Defined in: [src/engine/ui/components.ts:409](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L409)

#### Inherited from

`UIFocusable.backdropDropShadowBlur`

***

### backdropDropShadowColor

Defined in: [src/engine/ui/components.ts:406](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L406)

#### Inherited from

`UIFocusable.backdropDropShadowColor`

***

### backdropDropShadowOffsetX

Defined in: [src/engine/ui/components.ts:407](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L407)

#### Inherited from

`UIFocusable.backdropDropShadowOffsetX`

***

### backdropDropShadowOffsetY

Defined in: [src/engine/ui/components.ts:408](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L408)

#### Inherited from

`UIFocusable.backdropDropShadowOffsetY`

***

### backdropGrayscale

Defined in: [src/engine/ui/components.ts:400](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L400)

#### Inherited from

`UIFocusable.backdropGrayscale`

***

### backdropHueRotate

Defined in: [src/engine/ui/components.ts:401](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L401)

#### Inherited from

`UIFocusable.backdropHueRotate`

***

### backdropInvert

Defined in: [src/engine/ui/components.ts:402](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L402)

#### Inherited from

`UIFocusable.backdropInvert`

***

### backdropOpacity

Defined in: [src/engine/ui/components.ts:403](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L403)

#### Inherited from

`UIFocusable.backdropOpacity`

***

### backdropSaturate

Defined in: [src/engine/ui/components.ts:404](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L404)

#### Inherited from

`UIFocusable.backdropSaturate`

***

### backdropSepia

Defined in: [src/engine/ui/components.ts:405](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L405)

#### Inherited from

`UIFocusable.backdropSepia`

***

### backgroundColor

Defined in: [src/engine/ui/components.ts:416](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L416)

Null: transparent.

#### Inherited from

`UIFocusable.backgroundColor`

***

### backgroundImage

Defined in: [src/engine/ui/components.ts:443](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L443)

Drawn over the background: `url(asset:images/wood.png)` (stretched to the box), `linear-gradient(angle, stops…)`
or `radial-gradient(stops…)` (a circle at the centre), stops being a colour and an optional position in `%`.
A gradient replaces `backgroundColor`. Empty: none.

#### Inherited from

`UIFocusable.backgroundImage`

***

### borderBottomLeftRadius

Defined in: [src/engine/ui/components.ts:437](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L437)

#### Inherited from

`UIFocusable.borderBottomLeftRadius`

***

### borderBottomRightRadius

Defined in: [src/engine/ui/components.ts:436](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L436)

#### Inherited from

`UIFocusable.borderBottomRightRadius`

***

### borderBottomWidth

Defined in: [src/engine/ui/components.ts:426](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L426)

#### Inherited from

`UIFocusable.borderBottomWidth`

***

### borderColor

Defined in: [src/engine/ui/components.ts:421](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L421)

#### Inherited from

`UIFocusable.borderColor`

***

### borderLeftWidth

Defined in: [src/engine/ui/components.ts:427](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L427)

#### Inherited from

`UIFocusable.borderLeftWidth`

***

### borderRadius

Defined in: [src/engine/ui/components.ts:418](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L418)

Every corner's radius, for the corners whose own radius below is -1.

#### Inherited from

`UIFocusable.borderRadius`

***

### borderRightWidth

Defined in: [src/engine/ui/components.ts:425](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L425)

#### Inherited from

`UIFocusable.borderRightWidth`

***

### borderTopLeftRadius

Defined in: [src/engine/ui/components.ts:434](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L434)

One corner's radius in UI pixels; -1 (the default) takes `borderRadius`. A stylesheet's `border-radius` with two
to four values sets these, as CSS does (top-left, top-right, bottom-right, bottom-left).

#### Inherited from

`UIFocusable.borderTopLeftRadius`

***

### borderTopRightRadius

Defined in: [src/engine/ui/components.ts:435](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L435)

#### Inherited from

`UIFocusable.borderTopRightRadius`

***

### borderTopWidth

Defined in: [src/engine/ui/components.ts:424](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L424)

The border's width on one side (`border-top-width` …). Null (the default): `borderWidth`. Unequal sides draw each side as its own edge.

#### Inherited from

`UIFocusable.borderTopWidth`

***

### borderWidth

Defined in: [src/engine/ui/components.ts:420](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L420)

The border's width on every side (`border-width` takes one to four values; `border` a width, `solid` or `none`, and a colour).

#### Inherited from

`UIFocusable.borderWidth`

***

### bottom

Defined in: [src/engine/ui/components.ts:182](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L182)

#### Inherited from

`UIFocusable.bottom`

***

### boxShadowBlur

Defined in: [src/engine/ui/components.ts:454](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L454)

How far the shadow blurs, in UI pixels (CSS's blur radius).

#### Inherited from

`UIFocusable.boxShadowBlur`

***

### boxShadowColor

Defined in: [src/engine/ui/components.ts:448](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L448)

A shadow under the background, `box-shadow: offset-x offset-y blur colour` in a stylesheet (ADR 0422). It's
drawn by the background, so a panel without a `backgroundColor` or gradient casts none. Null: no shadow.

#### Inherited from

`UIFocusable.boxShadowColor`

***

### boxShadowOffsetX

Defined in: [src/engine/ui/components.ts:450](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L450)

The shadow's offset to the right, in UI pixels.

#### Inherited from

`UIFocusable.boxShadowOffsetX`

***

### boxShadowOffsetY

Defined in: [src/engine/ui/components.ts:452](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L452)

The shadow's offset down, in UI pixels.

#### Inherited from

`UIFocusable.boxShadowOffsetY`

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

`UIFocusable.changed`

***

### color

Defined in: [src/engine/ui/components.ts:866](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L866)

***

### direction

Defined in: [src/engine/ui/components.ts:326](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L326)

ADR 0432: its direction (CSS `direction`, HTML `dir`); null (the default) takes its parent's, and a canvas is `ltr`.
In `rtl` a row lays out from the right and a scroller's horizontal scrolling starts at the right: `scrollX` is 0
there and negative toward the left, as browsers' `scrollLeft`. A text's base direction (its runs' order, `start`/`end` alignment) is its own or an ancestor's `direction` when one is set, else the language's.

#### Inherited from

`UIFocusable.direction`

***

### display

Defined in: [src/engine/ui/components.ts:195](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L195)

`none` removes the element and its children from layout, drawing and the pointer, like CSS
`display: none`, while its node stays active (its scripts run, and its state reads as before).
`flex` (the default) lays it out.

#### Inherited from

`UIFocusable.display`

***

### draggable

Defined in: [src/engine/ui/components.ts:332](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L332)

ADR 0426: a pointer press on it (or inside it) that moves starts a UI drag: `dragstart` on it, `drag` while it
moves, `dragenter`/`dragover`/`dragleave` on the elements under the pointer, `drop` where it's released (if a
`dragover` there was prevented), then `dragend`. HTML's `draggable` attribute.

#### Inherited from

`UIFocusable.draggable`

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

### filterBlur

Defined in: [src/engine/ui/components.ts:370](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L370)

`blur()`: a Gaussian blur, its standard deviation in UI pixels. 0: none.

#### Inherited from

`UIFocusable.filterBlur`

***

### filterBrightness

Defined in: [src/engine/ui/components.ts:372](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L372)

`brightness()`: 1 as it is, 0 black, above 1 brighter.

#### Inherited from

`UIFocusable.filterBrightness`

***

### filterContrast

Defined in: [src/engine/ui/components.ts:374](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L374)

`contrast()`: 1 as it is, 0 flat grey.

#### Inherited from

`UIFocusable.filterContrast`

***

### filterDropShadowBlur

Defined in: [src/engine/ui/components.ts:392](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L392)

#### Inherited from

`UIFocusable.filterDropShadowBlur`

***

### filterDropShadowColor

Defined in: [src/engine/ui/components.ts:388](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L388)

`drop-shadow()`'s colour: a shadow of what's drawn (its shape, not its box). Null: none.

#### Inherited from

`UIFocusable.filterDropShadowColor`

***

### filterDropShadowOffsetX

Defined in: [src/engine/ui/components.ts:390](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L390)

The drop shadow's offset right and down, and its blur, in UI pixels.

#### Inherited from

`UIFocusable.filterDropShadowOffsetX`

***

### filterDropShadowOffsetY

Defined in: [src/engine/ui/components.ts:391](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L391)

#### Inherited from

`UIFocusable.filterDropShadowOffsetY`

***

### filterGrayscale

Defined in: [src/engine/ui/components.ts:376](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L376)

`grayscale()`: 0 as it is, 1 fully grey.

#### Inherited from

`UIFocusable.filterGrayscale`

***

### filterHueRotate

Defined in: [src/engine/ui/components.ts:378](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L378)

`hue-rotate()`, in degrees.

#### Inherited from

`UIFocusable.filterHueRotate`

***

### filterInvert

Defined in: [src/engine/ui/components.ts:380](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L380)

`invert()`: 0 as it is, 1 inverted.

#### Inherited from

`UIFocusable.filterInvert`

***

### filterOpacity

Defined in: [src/engine/ui/components.ts:382](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L382)

`opacity()`: like `opacity`, applied as a filter step (after the ones before it). 1 as it is.

#### Inherited from

`UIFocusable.filterOpacity`

***

### filterSaturate

Defined in: [src/engine/ui/components.ts:384](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L384)

`saturate()`: 1 as it is, 0 grey, above 1 more saturated.

#### Inherited from

`UIFocusable.filterSaturate`

***

### filterSepia

Defined in: [src/engine/ui/components.ts:386](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L386)

`sepia()`: 0 as it is, 1 fully sepia.

#### Inherited from

`UIFocusable.filterSepia`

***

### flexBasis

Defined in: [src/engine/ui/components.ts:257](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L257)

Its size along the parent's direction before growing and shrinking: pixels, a percentage, or `"auto"` (its `width`/`height`).

#### Inherited from

`UIFocusable.flexBasis`

***

### flexDirection

Defined in: [src/engine/ui/components.ts:166](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L166)

How this element lays out its children.

#### Inherited from

`UIFocusable.flexDirection`

***

### flexGrow

Defined in: [src/engine/ui/components.ts:185](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L185)

How much of the parent's free space this element takes, relative to its siblings.

#### Inherited from

`UIFocusable.flexGrow`

***

### flexShrink

Defined in: [src/engine/ui/components.ts:255](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L255)

How much this element shrinks, relative to its siblings, when they don't fit. Null (the default): its kind's,
as before: text shrinks (and wraps to what's left), other elements keep their size.

#### Inherited from

`UIFocusable.flexShrink`

***

### flexWrap

Defined in: [src/engine/ui/components.ts:246](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L246)

Whether children that don't fit on one line wrap onto more (`wrap-reverse`: new lines go before the first).

#### Inherited from

`UIFocusable.flexWrap`

***

### focusable

Defined in: [src/engine/ui/components.ts:758](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L758)

False takes it out of focus: navigation skips it and a click doesn't focus it.

#### Inherited from

`UIFocusable.focusable`

***

### focusColor

Defined in: [src/engine/ui/components.ts:765](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L765)

Drawn while it has focus and the last UI input was navigation, not the pointer.

#### Inherited from

`UIFocusable.focusColor`

***

### focused

#### Get Signature

```ts
get focused(): boolean;
```

Defined in: [src/engine/ui/components.ts:900](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L900)

True while it has focus. Set it to focus the field and start typing in it (as a click does), or to
unfocus it; one element in a World has focus, so focusing one unfocuses the others.

##### Returns

`boolean`

#### Set Signature

```ts
set focused(value): void;
```

Defined in: [src/engine/ui/components.ts:904](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L904)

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

Defined in: [src/engine/ui/components.ts:788](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L788)

True for the one frame the player (the pointer or navigation) gave it focus or took it away, in every phase of that frame.

##### Returns

`boolean`

#### Inherited from

`UIFocusable.focusedChanged`

***

### font

Defined in: [src/engine/ui/components.ts:864](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L864)

A font file in the project, as `UIText.font`; empty is the bundled Inter. The text is drawn at weight 400.

***

### fontSize

Defined in: [src/engine/ui/components.ts:865](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L865)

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

### gap

Defined in: [src/engine/ui/components.ts:170](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L170)

Space between children.

#### Inherited from

`UIFocusable.gap`

***

### height

Defined in: [src/engine/ui/components.ts:177](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L177)

#### Inherited from

`UIFocusable.height`

***

### inert

Defined in: [src/engine/ui/components.ts:223](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L223)

HTML's `inert`: the element and everything inside it are drawn as before but take no part in interaction: the
pointer passes through them (to what's behind), and they can't take focus or be navigated to (focus inside leaves).
Svelte's outros set it on outroing elements.

#### Inherited from

`UIFocusable.inert`

***

### interactable

Defined in: [src/engine/ui/components.ts:763](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L763)

False: it ignores the pointer (it still blocks it from the game), can't take focus, and matches `:disabled` (HTML's
`disabled` attribute sets it false). ADR 0428: every control has it (buttons, fields, checkboxes, sliders, selects…).

#### Inherited from

`UIFocusable.interactable`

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

### justifyContent

Defined in: [src/engine/ui/components.ts:167](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L167)

#### Inherited from

`UIFocusable.justifyContent`

***

### left

Defined in: [src/engine/ui/components.ts:183](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L183)

#### Inherited from

`UIFocusable.left`

***

### margin

Defined in: [src/engine/ui/components.ts:174](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L174)

Space around the element, on every side.

#### Inherited from

`UIFocusable.margin`

***

### marginBottom

Defined in: [src/engine/ui/components.ts:237](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L237)

#### Inherited from

`UIFocusable.marginBottom`

***

### marginLeft

Defined in: [src/engine/ui/components.ts:238](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L238)

#### Inherited from

`UIFocusable.marginLeft`

***

### marginRight

Defined in: [src/engine/ui/components.ts:236](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L236)

#### Inherited from

`UIFocusable.marginRight`

***

### marginTop

Defined in: [src/engine/ui/components.ts:235](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L235)

Space around the element on one side (`margin-top` …; the `margin` shorthand takes one to four values). Null: `margin`.

#### Inherited from

`UIFocusable.marginTop`

***

### max

Defined in: [src/engine/ui/components.ts:882](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L882)

***

### maxHeight

Defined in: [src/engine/ui/components.ts:244](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L244)

#### Inherited from

`UIFocusable.maxHeight`

***

### maxLength

Defined in: [src/engine/ui/components.ts:862](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L862)

0: no limit.

***

### maxWidth

Defined in: [src/engine/ui/components.ts:243](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L243)

The largest size layout gives it: pixels, a percentage of the parent, or `"none"` (no maximum).

#### Inherited from

`UIFocusable.maxWidth`

***

### min

Defined in: [src/engine/ui/components.ts:881](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L881)

ADR 0428, `number` fields: the lowest and highest values the arrow keys step to (null: no limit), and the step.

***

### minHeight

Defined in: [src/engine/ui/components.ts:241](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L241)

#### Inherited from

`UIFocusable.minHeight`

***

### minWidth

Defined in: [src/engine/ui/components.ts:240](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L240)

The smallest size layout gives it: pixels, a percentage of the parent, or `"auto"` (no minimum).

#### Inherited from

`UIFocusable.minWidth`

***

### navDown

Defined in: [src/engine/ui/components.ts:770](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L770)

#### Inherited from

`UIFocusable.navDown`

***

### navigation

Defined in: [src/engine/ui/components.ts:767](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L767)

`auto`: explicit neighbours, else the nearest element that way; `explicit`: neighbours only; `none`: `navigate` doesn't leave it.

#### Inherited from

`UIFocusable.navigation`

***

### navLeft

Defined in: [src/engine/ui/components.ts:771](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L771)

#### Inherited from

`UIFocusable.navLeft`

***

### navRight

Defined in: [src/engine/ui/components.ts:772](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L772)

#### Inherited from

`UIFocusable.navRight`

***

### navUp

Defined in: [src/engine/ui/components.ts:769](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L769)

Explicit neighbours: where `navigate` up, down, left and right goes from here (null: the search, in `auto`).

#### Inherited from

`UIFocusable.navUp`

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

### opacity

Defined in: [src/engine/ui/components.ts:187](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L187)

0..1, multiplied into its children's.

#### Inherited from

`UIFocusable.opacity`

***

### overflow

Defined in: [src/engine/ui/components.ts:267](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L267)

`hidden` clips its children to its padding box (inside its border): they are drawn and take the pointer only
there. It also draws them together, at its own place in the order (as an element with a `zIndex` does).
`auto` and `scroll` clip them the same way and scroll them (ADR 0427): by the wheel, a touch or pen drag, the
keyboard, a draggable scrollbar, navigation and `scrollX`/`scrollY`. The stylesheet's `overflow: x y` sets the
two axes (`overflowX`, `overflowY`).

#### Inherited from

`UIFocusable.overflow`

***

### overflowX

Defined in: [src/engine/ui/components.ts:269](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L269)

ADR 0427: the horizontal axis's overflow (`overflow-x`); null (the default) takes `overflow`.

#### Inherited from

`UIFocusable.overflowX`

***

### overflowY

Defined in: [src/engine/ui/components.ts:271](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L271)

ADR 0427: the vertical axis's overflow (`overflow-y`); null takes `overflow`.

#### Inherited from

`UIFocusable.overflowY`

***

### overscrollBehavior

Defined in: [src/engine/ui/components.ts:284](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L284)

ADR 0427: `contain` or `none`: once it can't scroll further, the wheel and drags don't go on to scroll its ancestors.

#### Inherited from

`UIFocusable.overscrollBehavior`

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

### padding

Defined in: [src/engine/ui/components.ts:172](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L172)

Space inside the element, on every side.

#### Inherited from

`UIFocusable.padding`

***

### paddingBottom

Defined in: [src/engine/ui/components.ts:232](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L232)

#### Inherited from

`UIFocusable.paddingBottom`

***

### paddingLeft

Defined in: [src/engine/ui/components.ts:233](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L233)

#### Inherited from

`UIFocusable.paddingLeft`

***

### paddingRight

Defined in: [src/engine/ui/components.ts:231](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L231)

#### Inherited from

`UIFocusable.paddingRight`

***

### paddingTop

Defined in: [src/engine/ui/components.ts:230](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L230)

Space inside the element on one side (`padding-top` …; the `padding` shorthand takes one to four values, as in
CSS). Null (the default): `padding`, the all-sides value.

#### Inherited from

`UIFocusable.paddingTop`

***

### placeholder

Defined in: [src/engine/ui/components.ts:860](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L860)

***

### placeholderColor

Defined in: [src/engine/ui/components.ts:868](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L868)

The placeholder's colour: browsers' default, `darkgray` (#a9a9a9, Chromium's user-agent stylesheet), legible on light and dark fields.

***

### placeholderFontStyle

Defined in: [src/engine/ui/components.ts:870](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L870)

ADR 0432: the placeholder's slant (`::placeholder`'s `font-style`): `italic` or `oblique` draw it italic.

***

### positionType

Defined in: [src/engine/ui/components.ts:179](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L179)

`absolute` takes the element out of its parent's flow, placed by `top/right/bottom/left`.

#### Inherited from

`UIFocusable.positionType`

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

`UIFocusable.raycastTarget`

***

### right

Defined in: [src/engine/ui/components.ts:181](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L181)

#### Inherited from

`UIFocusable.right`

***

### rotate

Defined in: [src/engine/ui/components.ts:353](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L353)

How far it's drawn turned clockwise about its transform origin, in degrees (`rotate: 45deg`, `0.25turn`, `1rad`).

#### Inherited from

`UIFocusable.rotate`

***

### scaleX

Defined in: [src/engine/ui/components.ts:350](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L350)

How much it's drawn stretched across (`scale: 2` sets both; `scale: 2 1` each), about its transform origin. 1: as laid out.

#### Inherited from

`UIFocusable.scaleX`

***

### scaleY

Defined in: [src/engine/ui/components.ts:351](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L351)

#### Inherited from

`UIFocusable.scaleY`

***

### scrollbarGutter

Defined in: [src/engine/ui/components.ts:296](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L296)

ADR 0432: whether the vertical scrollbar's space is kept (`scrollbar-gutter`): `auto` draws the bar over the content;
`stable` (on an element that clips) reserves it beside the padding box, on the bar's side, whether or not the bar
shows, so `clientWidth` is smaller and the content doesn't move when it appears; `stable both-edges` on both sides.

#### Inherited from

`UIFocusable.scrollbarGutter`

***

### scrollbarThumbColor

Defined in: [src/engine/ui/components.ts:288](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L288)

ADR 0427: its scrollbars' thumb colour (`scrollbar-color: thumb track`); null: the default, a light grey.

#### Inherited from

`UIFocusable.scrollbarThumbColor`

***

### scrollbarTrackColor

Defined in: [src/engine/ui/components.ts:290](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L290)

ADR 0427: its scrollbars' track colour; null: the default, a faint dark strip.

#### Inherited from

`UIFocusable.scrollbarTrackColor`

***

### scrollbarWidth

Defined in: [src/engine/ui/components.ts:286](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L286)

ADR 0427: its scrollbars' thickness (`scrollbar-width`): `auto`, `thin` or `none`.

#### Inherited from

`UIFocusable.scrollbarWidth`

***

### scrollBehavior

Defined in: [src/engine/ui/components.ts:282](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L282)

ADR 0427: `smooth` animates scripted scrolling (`scrollTo`, `scrollBy`, `scrollIntoView` and navigation's); `auto` jumps.

#### Inherited from

`UIFocusable.scrollBehavior`

***

### scrollMarginBottom

Defined in: [src/engine/ui/components.ts:319](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L319)

#### Inherited from

`UIFocusable.scrollMarginBottom`

***

### scrollMarginLeft

Defined in: [src/engine/ui/components.ts:320](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L320)

#### Inherited from

`UIFocusable.scrollMarginLeft`

***

### scrollMarginRight

Defined in: [src/engine/ui/components.ts:318](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L318)

#### Inherited from

`UIFocusable.scrollMarginRight`

***

### scrollMarginTop

Defined in: [src/engine/ui/components.ts:317](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L317)

ADR 0432: this element's snap area outset from its border box (`scroll-margin`), UI pixels per side.

#### Inherited from

`UIFocusable.scrollMarginTop`

***

### scrollPaddingBottom

Defined in: [src/engine/ui/components.ts:314](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L314)

#### Inherited from

`UIFocusable.scrollPaddingBottom`

***

### scrollPaddingLeft

Defined in: [src/engine/ui/components.ts:315](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L315)

#### Inherited from

`UIFocusable.scrollPaddingLeft`

***

### scrollPaddingRight

Defined in: [src/engine/ui/components.ts:313](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L313)

#### Inherited from

`UIFocusable.scrollPaddingRight`

***

### scrollPaddingTop

Defined in: [src/engine/ui/components.ts:312](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L312)

ADR 0432: a scroller's snapport inset from its padding box (`scroll-padding`), UI pixels per side.

#### Inherited from

`UIFocusable.scrollPaddingTop`

***

### scrollSnapAlignBlock

Defined in: [src/engine/ui/components.ts:306](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L306)

ADR 0432: how this element lines up in its scroller when snapped, vertically (`scroll-snap-align`'s first value).

#### Inherited from

`UIFocusable.scrollSnapAlignBlock`

***

### scrollSnapAlignInline

Defined in: [src/engine/ui/components.ts:308](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L308)

ADR 0432: …and horizontally (`scroll-snap-align`'s second value; one value sets both).

#### Inherited from

`UIFocusable.scrollSnapAlignInline`

***

### scrollSnapAxis

Defined in: [src/engine/ui/components.ts:302](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L302)

ADR 0432: CSS Scroll Snap on a scroller (`scroll-snap-type: <axis> [mandatory | proximity]`): the axes it snaps
on. After the wheel settles, a touch drag's momentum, keys, `scrollTo`/`scrollBy`, `scrollIntoView` and
navigation, it rests where a descendant's `scroll-snap-align` says; after a layout change it snaps again.

#### Inherited from

`UIFocusable.scrollSnapAxis`

***

### scrollSnapStop

Defined in: [src/engine/ui/components.ts:310](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L310)

ADR 0432: `always`: a scroll gesture stops at this element's snap position rather than passing over it.

#### Inherited from

`UIFocusable.scrollSnapStop`

***

### scrollSnapStrictness

Defined in: [src/engine/ui/components.ts:304](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L304)

ADR 0432: `mandatory` always rests on a snap position; `proximity` (the default) only near one.

#### Inherited from

`UIFocusable.scrollSnapStrictness`

***

### scrollX

Defined in: [src/engine/ui/components.ts:279](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L279)

ADR 0427: how far its content is scrolled right and down, in UI pixels (`scrollLeft`/`scrollTop` on the web).
Scripts write them; the UI core keeps them between 0 and how far the content reaches past its padding box, at
each layout. Only an element that clips (`overflow` other than `visible`) scrolls. ADR 0432: an axis whose content
starts at its far end (`row-reverse`, `column-reverse`, `direction: rtl`) is 0 showing that end and negative
toward the other, as CSSOM's offsets are.

#### Inherited from

`UIFocusable.scrollX`

***

### scrollY

Defined in: [src/engine/ui/components.ts:280](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L280)

#### Inherited from

`UIFocusable.scrollY`

***

### selectionBackgroundColor

Defined in: [src/engine/ui/components.ts:874](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L874)

ADR 0432: painted behind selected text while typing (`::selection`'s `background-color`); null: the default highlight.

***

### selectionColor

Defined in: [src/engine/ui/components.ts:872](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L872)

ADR 0432: selected text's colour while typing (`::selection`'s `color`); null keeps the text's.

***

### step

Defined in: [src/engine/ui/components.ts:883](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L883)

***

### submitted

#### Get Signature

```ts
get submitted(): boolean;
```

Defined in: [src/engine/ui/components.ts:917](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L917)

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

### top

Defined in: [src/engine/ui/components.ts:180](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L180)

#### Inherited from

`UIFocusable.top`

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

### transformMatrix

Defined in: [src/engine/ui/components.ts:365](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L365)

ADR 0430: a full 2D matrix applied after translate, rotate and scale, as `matrix(a, b, c, d, e, f)` (pixels); "" (the
default) for none. A stylesheet's `transform` list that doesn't fold into the three (one with `skew()`, `skewX()`,
`skewY()` or `matrix()`, or a rotation after an unequal scale) sets it. It animates as CSS interpolates matrices.

#### Inherited from

`UIFocusable.transformMatrix`

***

### transformOriginX

Defined in: [src/engine/ui/components.ts:358](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L358)

The point it turns and scales about, across its own box: pixels from its left edge, or a percentage of its width
(`transform-origin: left top`, `25% 75%`, `10px 4px`). Default: the middle.

#### Inherited from

`UIFocusable.transformOriginX`

***

### transformOriginY

Defined in: [src/engine/ui/components.ts:359](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L359)

#### Inherited from

`UIFocusable.transformOriginY`

***

### translateX

Defined in: [src/engine/ui/components.ts:346](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L346)

How far the element is drawn moved right: pixels, or a percentage of its own width (`"50%"`). A stylesheet's
`translate: x y` or `transform: translate(x, y)` sets it with `translateY`. (The `translate` attribute stays
HTML's localisation marker: in markup write `transform="translate(…)"` or `translate-x`.)

#### Inherited from

`UIFocusable.translateX`

***

### translateY

Defined in: [src/engine/ui/components.ts:348](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L348)

How far it's drawn moved down: pixels, or a percentage of its own height.

#### Inherited from

`UIFocusable.translateY`

***

### type

Defined in: [src/engine/ui/components.ts:879](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L879)

ADR 0428: `text`; `password`, drawn as dots; or `number`, whose arrow keys (while typing) step `value` by `step`
between `min` and `max`. The value stays text, as on the web.

***

### typing

#### Get Signature

```ts
get typing(): boolean;
```

Defined in: [src/engine/ui/components.ts:912](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L912)

True while it takes the keyboard: from a click, a script's `focused = true` or `submit`, until Escape, Tab or navigation leaves it.

##### Returns

`boolean`

***

### value

Defined in: [src/engine/ui/components.ts:859](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L859)

***

### verticalAlign

Defined in: [src/engine/ui/components.ts:201](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L201)

Its place on a text's line (`vertical-align`), as an inline run or (ADR 0432) an atomic inline box: `sub` and `super`
lower and raise its baseline; `middle`, `top`, `bottom`, `text-top`, `text-bottom` align its box. Outside a text it
does nothing.

#### Inherited from

`UIFocusable.verticalAlign`

***

### visible

Defined in: [src/engine/ui/components.ts:189](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L189)

False hides the element and its children but keeps its space (a disabled component or inactive node takes none).

#### Inherited from

`UIFocusable.visible`

***

### width

Defined in: [src/engine/ui/components.ts:176](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L176)

Pixels (`120`), a percentage of the parent (`"50%"`) or `"auto"` (sized by its content).

#### Inherited from

`UIFocusable.width`

***

### willChange

Defined in: [src/engine/ui/components.ts:217](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L217)

CSS `will-change` (ADR 0666): anything but `auto` draws the element and its descendants in their own layer, a texture
drawn as a quad, so a change inside it redraws only that texture and moving it redraws nothing. For what moves or
changes often (a marker, a minimap, a clock); everything else is cheapest left in the canvas's base texture. Values
as in CSS (`transform`, `contents`, `opacity`, a comma list); not inherited.

#### Inherited from

`UIFocusable.willChange`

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

***

### zIndex

Defined in: [src/engine/ui/components.ts:337](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L337)

Draw and pointer order among its siblings (higher on top, then document order), as in CSS. A non-zero value
draws the element and its children together, ordered within it.

#### Inherited from

`UIFocusable.zIndex`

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
