# Class: UIVideo

Defined in: [src/engine/ui/components.ts:587](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L587)

ADR 0430: a video (`<video>` in Svelte UI): an image whose picture is a video's current frame, drawn each frame while
it plays. Its source is an `HTMLVideoElement` made from `src` in a browser, or any media element a script hands to
`media` (a stream, or one it made). `play()`, `pause()`, `currentTime`, `duration`, `paused` and `ended` are the
media element's; `loop`, `muted`, `volume` and `playbackRate` are fields kept on it each frame. `on("ended", …)` and
the other media events come from it.

## Extends

- [`UIImage`](API-Class-UIImage)

## Implements

- `UIMediaElement`
- `UIMediaFields`

## Constructors

### Constructor

```ts
new UIVideo(): UIVideo;
```

#### Returns

`UIVideo`

#### Inherited from

[`UIImage`](API-Class-UIImage).[`constructor`](API-Class-UIImage#constructor)

## Accessors

### alignContent

Defined in: [src/engine/ui/components.ts:250](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L250)

How wrapped lines share the space across the direction (only with `flexWrap`).

#### Inherited from

[`UIImage`](API-Class-UIImage).[`alignContent`](API-Class-UIImage#aligncontent)

***

### alignItems

Defined in: [src/engine/ui/components.ts:168](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L168)

#### Inherited from

[`UIImage`](API-Class-UIImage).[`alignItems`](API-Class-UIImage#alignitems)

***

### alignSelf

Defined in: [src/engine/ui/components.ts:248](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L248)

This element's alignment across its parent's direction; `auto` takes the parent's `alignItems`.

#### Inherited from

[`UIImage`](API-Class-UIImage).[`alignSelf`](API-Class-UIImage#alignself)

***

### aspectRatio

Defined in: [src/engine/ui/components.ts:259](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L259)

Width divided by height, kept when only one of them is set (`aspect-ratio: 16 / 9`); 0: none.

#### Inherited from

[`UIImage`](API-Class-UIImage).[`aspectRatio`](API-Class-UIImage#aspectratio)

***

### autoplay

Defined in: [src/engine/ui/components.ts:591](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L591)

Start playing once it's shown (browsers allow only muted video to start without a gesture).

#### Implementation of

`UIMediaFields.autoplay`

***

### backdropBlur

Defined in: [src/engine/ui/components.ts:397](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L397)

#### Inherited from

[`UIImage`](API-Class-UIImage).[`backdropBlur`](API-Class-UIImage#backdropblur)

***

### backdropBrightness

Defined in: [src/engine/ui/components.ts:398](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L398)

#### Inherited from

[`UIImage`](API-Class-UIImage).[`backdropBrightness`](API-Class-UIImage#backdropbrightness)

***

### backdropContrast

Defined in: [src/engine/ui/components.ts:399](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L399)

#### Inherited from

[`UIImage`](API-Class-UIImage).[`backdropContrast`](API-Class-UIImage#backdropcontrast)

***

### backdropDropShadowBlur

Defined in: [src/engine/ui/components.ts:409](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L409)

#### Inherited from

[`UIImage`](API-Class-UIImage).[`backdropDropShadowBlur`](API-Class-UIImage#backdropdropshadowblur)

***

### backdropDropShadowColor

Defined in: [src/engine/ui/components.ts:406](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L406)

#### Inherited from

[`UIImage`](API-Class-UIImage).[`backdropDropShadowColor`](API-Class-UIImage#backdropdropshadowcolor)

***

### backdropDropShadowOffsetX

Defined in: [src/engine/ui/components.ts:407](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L407)

#### Inherited from

[`UIImage`](API-Class-UIImage).[`backdropDropShadowOffsetX`](API-Class-UIImage#backdropdropshadowoffsetx)

***

### backdropDropShadowOffsetY

Defined in: [src/engine/ui/components.ts:408](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L408)

#### Inherited from

[`UIImage`](API-Class-UIImage).[`backdropDropShadowOffsetY`](API-Class-UIImage#backdropdropshadowoffsety)

***

### backdropGrayscale

Defined in: [src/engine/ui/components.ts:400](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L400)

#### Inherited from

[`UIImage`](API-Class-UIImage).[`backdropGrayscale`](API-Class-UIImage#backdropgrayscale)

***

### backdropHueRotate

Defined in: [src/engine/ui/components.ts:401](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L401)

#### Inherited from

[`UIImage`](API-Class-UIImage).[`backdropHueRotate`](API-Class-UIImage#backdrophuerotate)

***

### backdropInvert

Defined in: [src/engine/ui/components.ts:402](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L402)

#### Inherited from

[`UIImage`](API-Class-UIImage).[`backdropInvert`](API-Class-UIImage#backdropinvert)

***

### backdropOpacity

Defined in: [src/engine/ui/components.ts:403](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L403)

#### Inherited from

[`UIImage`](API-Class-UIImage).[`backdropOpacity`](API-Class-UIImage#backdropopacity)

***

### backdropSaturate

Defined in: [src/engine/ui/components.ts:404](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L404)

#### Inherited from

[`UIImage`](API-Class-UIImage).[`backdropSaturate`](API-Class-UIImage#backdropsaturate)

***

### backdropSepia

Defined in: [src/engine/ui/components.ts:405](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L405)

#### Inherited from

[`UIImage`](API-Class-UIImage).[`backdropSepia`](API-Class-UIImage#backdropsepia)

***

### bottom

Defined in: [src/engine/ui/components.ts:182](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L182)

#### Inherited from

[`UIImage`](API-Class-UIImage).[`bottom`](API-Class-UIImage#bottom)

***

### currentTime

#### Get Signature

```ts
get currentTime(): number;
```

Defined in: [src/engine/ui/components.ts:628](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L628)

Seconds; set it to seek.

##### Returns

`number`

#### Set Signature

```ts
set currentTime(seconds): void;
```

Defined in: [src/engine/ui/components.ts:632](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L632)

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

[`UIImage`](API-Class-UIImage).[`direction`](API-Class-UIImage#direction)

***

### display

Defined in: [src/engine/ui/components.ts:195](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L195)

`none` removes the element and its children from layout, drawing and the pointer, like CSS
`display: none`, while its node stays active (its scripts run, and its state reads as before).
`flex` (the default) lays it out.

#### Inherited from

[`UIImage`](API-Class-UIImage).[`display`](API-Class-UIImage#display)

***

### draggable

Defined in: [src/engine/ui/components.ts:332](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L332)

ADR 0426: a pointer press on it (or inside it) that moves starts a UI drag: `dragstart` on it, `drag` while it
moves, `dragenter`/`dragover`/`dragleave` on the elements under the pointer, `drop` where it's released (if a
`dragover` there was prevented), then `dragend`. HTML's `draggable` attribute.

#### Inherited from

[`UIImage`](API-Class-UIImage).[`draggable`](API-Class-UIImage#draggable)

***

### duration

#### Get Signature

```ts
get duration(): number;
```

Defined in: [src/engine/ui/components.ts:637](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L637)

Seconds; NaN until known.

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

[`UIImage`](API-Class-UIImage).[`enabled`](API-Class-UIImage#enabled)

***

### ended

#### Get Signature

```ts
get ended(): boolean;
```

Defined in: [src/engine/ui/components.ts:623](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L623)

##### Returns

`boolean`

***

### filterBlur

Defined in: [src/engine/ui/components.ts:370](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L370)

`blur()`: a Gaussian blur, its standard deviation in UI pixels. 0: none.

#### Inherited from

[`UIImage`](API-Class-UIImage).[`filterBlur`](API-Class-UIImage#filterblur)

***

### filterBrightness

Defined in: [src/engine/ui/components.ts:372](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L372)

`brightness()`: 1 as it is, 0 black, above 1 brighter.

#### Inherited from

[`UIImage`](API-Class-UIImage).[`filterBrightness`](API-Class-UIImage#filterbrightness)

***

### filterContrast

Defined in: [src/engine/ui/components.ts:374](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L374)

`contrast()`: 1 as it is, 0 flat grey.

#### Inherited from

[`UIImage`](API-Class-UIImage).[`filterContrast`](API-Class-UIImage#filtercontrast)

***

### filterDropShadowBlur

Defined in: [src/engine/ui/components.ts:392](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L392)

#### Inherited from

[`UIImage`](API-Class-UIImage).[`filterDropShadowBlur`](API-Class-UIImage#filterdropshadowblur)

***

### filterDropShadowColor

Defined in: [src/engine/ui/components.ts:388](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L388)

`drop-shadow()`'s colour: a shadow of what's drawn (its shape, not its box). Null: none.

#### Inherited from

[`UIImage`](API-Class-UIImage).[`filterDropShadowColor`](API-Class-UIImage#filterdropshadowcolor)

***

### filterDropShadowOffsetX

Defined in: [src/engine/ui/components.ts:390](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L390)

The drop shadow's offset right and down, and its blur, in UI pixels.

#### Inherited from

[`UIImage`](API-Class-UIImage).[`filterDropShadowOffsetX`](API-Class-UIImage#filterdropshadowoffsetx)

***

### filterDropShadowOffsetY

Defined in: [src/engine/ui/components.ts:391](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L391)

#### Inherited from

[`UIImage`](API-Class-UIImage).[`filterDropShadowOffsetY`](API-Class-UIImage#filterdropshadowoffsety)

***

### filterGrayscale

Defined in: [src/engine/ui/components.ts:376](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L376)

`grayscale()`: 0 as it is, 1 fully grey.

#### Inherited from

[`UIImage`](API-Class-UIImage).[`filterGrayscale`](API-Class-UIImage#filtergrayscale)

***

### filterHueRotate

Defined in: [src/engine/ui/components.ts:378](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L378)

`hue-rotate()`, in degrees.

#### Inherited from

[`UIImage`](API-Class-UIImage).[`filterHueRotate`](API-Class-UIImage#filterhuerotate)

***

### filterInvert

Defined in: [src/engine/ui/components.ts:380](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L380)

`invert()`: 0 as it is, 1 inverted.

#### Inherited from

[`UIImage`](API-Class-UIImage).[`filterInvert`](API-Class-UIImage#filterinvert)

***

### filterOpacity

Defined in: [src/engine/ui/components.ts:382](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L382)

`opacity()`: like `opacity`, applied as a filter step (after the ones before it). 1 as it is.

#### Inherited from

[`UIImage`](API-Class-UIImage).[`filterOpacity`](API-Class-UIImage#filteropacity)

***

### filterSaturate

Defined in: [src/engine/ui/components.ts:384](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L384)

`saturate()`: 1 as it is, 0 grey, above 1 more saturated.

#### Inherited from

[`UIImage`](API-Class-UIImage).[`filterSaturate`](API-Class-UIImage#filtersaturate)

***

### filterSepia

Defined in: [src/engine/ui/components.ts:386](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L386)

`sepia()`: 0 as it is, 1 fully sepia.

#### Inherited from

[`UIImage`](API-Class-UIImage).[`filterSepia`](API-Class-UIImage#filtersepia)

***

### fit

Defined in: [src/engine/ui/components.ts:547](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L547)

`fill` stretches it to the element; `cover` fills the element and crops; `contain` keeps the
texture's aspect ratio when the element's size comes from it (one side `auto`).

#### Inherited from

[`UIImage`](API-Class-UIImage).[`fit`](API-Class-UIImage#fit)

***

### flexBasis

Defined in: [src/engine/ui/components.ts:257](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L257)

Its size along the parent's direction before growing and shrinking: pixels, a percentage, or `"auto"` (its `width`/`height`).

#### Inherited from

[`UIImage`](API-Class-UIImage).[`flexBasis`](API-Class-UIImage#flexbasis)

***

### flexDirection

Defined in: [src/engine/ui/components.ts:166](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L166)

How this element lays out its children.

#### Inherited from

[`UIImage`](API-Class-UIImage).[`flexDirection`](API-Class-UIImage#flexdirection)

***

### flexGrow

Defined in: [src/engine/ui/components.ts:185](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L185)

How much of the parent's free space this element takes, relative to its siblings.

#### Inherited from

[`UIImage`](API-Class-UIImage).[`flexGrow`](API-Class-UIImage#flexgrow)

***

### flexShrink

Defined in: [src/engine/ui/components.ts:255](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L255)

How much this element shrinks, relative to its siblings, when they don't fit. Null (the default): its kind's,
as before: text shrinks (and wraps to what's left), other elements keep their size.

#### Inherited from

[`UIImage`](API-Class-UIImage).[`flexShrink`](API-Class-UIImage#flexshrink)

***

### flexWrap

Defined in: [src/engine/ui/components.ts:246](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L246)

Whether children that don't fit on one line wrap onto more (`wrap-reverse`: new lines go before the first).

#### Inherited from

[`UIImage`](API-Class-UIImage).[`flexWrap`](API-Class-UIImage#flexwrap)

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

[`UIImage`](API-Class-UIImage).[`gameObject`](API-Class-UIImage#gameobject)

***

### gap

Defined in: [src/engine/ui/components.ts:170](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L170)

Space between children.

#### Inherited from

[`UIImage`](API-Class-UIImage).[`gap`](API-Class-UIImage#gap)

***

### height

Defined in: [src/engine/ui/components.ts:177](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L177)

#### Inherited from

[`UIImage`](API-Class-UIImage).[`height`](API-Class-UIImage#height)

***

### image

Defined in: [src/engine/ui/components.ts:542](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L542)

Texture asset (`asset:images/logo.png`).

#### Inherited from

[`UIImage`](API-Class-UIImage).[`image`](API-Class-UIImage#image)

***

### inert

Defined in: [src/engine/ui/components.ts:223](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L223)

HTML's `inert`: the element and everything inside it are drawn as before but take no part in interaction: the
pointer passes through them (to what's behind), and they can't take focus or be navigated to (focus inside leaves).
Svelte's outros set it on outroing elements.

#### Inherited from

[`UIImage`](API-Class-UIImage).[`inert`](API-Class-UIImage#inert)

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

[`UIImage`](API-Class-UIImage).[`isActiveAndEnabled`](API-Class-UIImage#isactiveandenabled)

***

### justifyContent

Defined in: [src/engine/ui/components.ts:167](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L167)

#### Inherited from

[`UIImage`](API-Class-UIImage).[`justifyContent`](API-Class-UIImage#justifycontent)

***

### left

Defined in: [src/engine/ui/components.ts:183](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L183)

#### Inherited from

[`UIImage`](API-Class-UIImage).[`left`](API-Class-UIImage#left)

***

### loop

Defined in: [src/engine/ui/components.ts:592](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L592)

#### Implementation of

`UIMediaFields.loop`

***

### margin

Defined in: [src/engine/ui/components.ts:174](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L174)

Space around the element, on every side.

#### Inherited from

[`UIImage`](API-Class-UIImage).[`margin`](API-Class-UIImage#margin)

***

### marginBottom

Defined in: [src/engine/ui/components.ts:237](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L237)

#### Inherited from

[`UIImage`](API-Class-UIImage).[`marginBottom`](API-Class-UIImage#marginbottom)

***

### marginLeft

Defined in: [src/engine/ui/components.ts:238](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L238)

#### Inherited from

[`UIImage`](API-Class-UIImage).[`marginLeft`](API-Class-UIImage#marginleft)

***

### marginRight

Defined in: [src/engine/ui/components.ts:236](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L236)

#### Inherited from

[`UIImage`](API-Class-UIImage).[`marginRight`](API-Class-UIImage#marginright)

***

### marginTop

Defined in: [src/engine/ui/components.ts:235](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L235)

Space around the element on one side (`margin-top` …; the `margin` shorthand takes one to four values). Null: `margin`.

#### Inherited from

[`UIImage`](API-Class-UIImage).[`marginTop`](API-Class-UIImage#margintop)

***

### maxHeight

Defined in: [src/engine/ui/components.ts:244](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L244)

#### Inherited from

[`UIImage`](API-Class-UIImage).[`maxHeight`](API-Class-UIImage#maxheight)

***

### maxWidth

Defined in: [src/engine/ui/components.ts:243](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L243)

The largest size layout gives it: pixels, a percentage of the parent, or `"none"` (no maximum).

#### Inherited from

[`UIImage`](API-Class-UIImage).[`maxWidth`](API-Class-UIImage#maxwidth)

***

### media

#### Get Signature

```ts
get media(): UIMediaSource | null;
```

Defined in: [src/engine/ui/components.ts:603](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L603)

The media element it shows: one made from `src` in a browser (null headless until one is set), or one a script set.

##### Returns

[`UIMediaSource`](API-Interface-UIMediaSource) \| `null`

#### Set Signature

```ts
set media(source): void;
```

Defined in: [src/engine/ui/components.ts:607](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L607)

##### Parameters

###### source

[`UIMediaSource`](API-Interface-UIMediaSource) \| `null`

##### Returns

`void`

***

### minHeight

Defined in: [src/engine/ui/components.ts:241](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L241)

#### Inherited from

[`UIImage`](API-Class-UIImage).[`minHeight`](API-Class-UIImage#minheight)

***

### minWidth

Defined in: [src/engine/ui/components.ts:240](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L240)

The smallest size layout gives it: pixels, a percentage of the parent, or `"auto"` (no minimum).

#### Inherited from

[`UIImage`](API-Class-UIImage).[`minWidth`](API-Class-UIImage#minwidth)

***

### muted

Defined in: [src/engine/ui/components.ts:593](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L593)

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

[`UIImage`](API-Class-UIImage).[`node`](API-Class-UIImage#node)

***

### opacity

Defined in: [src/engine/ui/components.ts:187](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L187)

0..1, multiplied into its children's.

#### Inherited from

[`UIImage`](API-Class-UIImage).[`opacity`](API-Class-UIImage#opacity)

***

### overflow

Defined in: [src/engine/ui/components.ts:267](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L267)

`hidden` clips its children to its padding box (inside its border): they are drawn and take the pointer only
there. It also draws them together, at its own place in the order (as an element with a `zIndex` does).
`auto` and `scroll` clip them the same way and scroll them (ADR 0427): by the wheel, a touch or pen drag, the
keyboard, a draggable scrollbar, navigation and `scrollX`/`scrollY`. The stylesheet's `overflow: x y` sets the
two axes (`overflowX`, `overflowY`).

#### Inherited from

[`UIImage`](API-Class-UIImage).[`overflow`](API-Class-UIImage#overflow)

***

### overflowX

Defined in: [src/engine/ui/components.ts:269](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L269)

ADR 0427: the horizontal axis's overflow (`overflow-x`); null (the default) takes `overflow`.

#### Inherited from

[`UIImage`](API-Class-UIImage).[`overflowX`](API-Class-UIImage#overflowx)

***

### overflowY

Defined in: [src/engine/ui/components.ts:271](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L271)

ADR 0427: the vertical axis's overflow (`overflow-y`); null takes `overflow`.

#### Inherited from

[`UIImage`](API-Class-UIImage).[`overflowY`](API-Class-UIImage#overflowy)

***

### overscrollBehavior

Defined in: [src/engine/ui/components.ts:284](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L284)

ADR 0427: `contain` or `none`: once it can't scroll further, the wheel and drags don't go on to scroll its ancestors.

#### Inherited from

[`UIImage`](API-Class-UIImage).[`overscrollBehavior`](API-Class-UIImage#overscrollbehavior)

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

[`UIImage`](API-Class-UIImage).[`owner`](API-Class-UIImage#owner)

***

### padding

Defined in: [src/engine/ui/components.ts:172](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L172)

Space inside the element, on every side.

#### Inherited from

[`UIImage`](API-Class-UIImage).[`padding`](API-Class-UIImage#padding)

***

### paddingBottom

Defined in: [src/engine/ui/components.ts:232](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L232)

#### Inherited from

[`UIImage`](API-Class-UIImage).[`paddingBottom`](API-Class-UIImage#paddingbottom)

***

### paddingLeft

Defined in: [src/engine/ui/components.ts:233](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L233)

#### Inherited from

[`UIImage`](API-Class-UIImage).[`paddingLeft`](API-Class-UIImage#paddingleft)

***

### paddingRight

Defined in: [src/engine/ui/components.ts:231](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L231)

#### Inherited from

[`UIImage`](API-Class-UIImage).[`paddingRight`](API-Class-UIImage#paddingright)

***

### paddingTop

Defined in: [src/engine/ui/components.ts:230](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L230)

Space inside the element on one side (`padding-top` …; the `padding` shorthand takes one to four values, as in
CSS). Null (the default): `padding`, the all-sides value.

#### Inherited from

[`UIImage`](API-Class-UIImage).[`paddingTop`](API-Class-UIImage#paddingtop)

***

### paused

#### Get Signature

```ts
get paused(): boolean;
```

Defined in: [src/engine/ui/components.ts:619](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L619)

##### Returns

`boolean`

***

### playbackRate

Defined in: [src/engine/ui/components.ts:597](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L597)

1: normal speed.

#### Implementation of

`UIMediaFields.playbackRate`

***

### positionType

Defined in: [src/engine/ui/components.ts:179](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L179)

`absolute` takes the element out of its parent's flow, placed by `top/right/bottom/left`.

#### Inherited from

[`UIImage`](API-Class-UIImage).[`positionType`](API-Class-UIImage#positiontype)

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

[`UIImage`](API-Class-UIImage).[`raycastTarget`](API-Class-UIImage#raycasttarget)

***

### right

Defined in: [src/engine/ui/components.ts:181](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L181)

#### Inherited from

[`UIImage`](API-Class-UIImage).[`right`](API-Class-UIImage#right)

***

### rotate

Defined in: [src/engine/ui/components.ts:353](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L353)

How far it's drawn turned clockwise about its transform origin, in degrees (`rotate: 45deg`, `0.25turn`, `1rad`).

#### Inherited from

[`UIImage`](API-Class-UIImage).[`rotate`](API-Class-UIImage#rotate)

***

### scaleX

Defined in: [src/engine/ui/components.ts:350](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L350)

How much it's drawn stretched across (`scale: 2` sets both; `scale: 2 1` each), about its transform origin. 1: as laid out.

#### Inherited from

[`UIImage`](API-Class-UIImage).[`scaleX`](API-Class-UIImage#scalex)

***

### scaleY

Defined in: [src/engine/ui/components.ts:351](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L351)

#### Inherited from

[`UIImage`](API-Class-UIImage).[`scaleY`](API-Class-UIImage#scaley)

***

### scrollbarGutter

Defined in: [src/engine/ui/components.ts:296](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L296)

ADR 0432: whether the vertical scrollbar's space is kept (`scrollbar-gutter`): `auto` draws the bar over the content;
`stable` (on an element that clips) reserves it beside the padding box, on the bar's side, whether or not the bar
shows, so `clientWidth` is smaller and the content doesn't move when it appears; `stable both-edges` on both sides.

#### Inherited from

[`UIImage`](API-Class-UIImage).[`scrollbarGutter`](API-Class-UIImage#scrollbargutter)

***

### scrollbarThumbColor

Defined in: [src/engine/ui/components.ts:288](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L288)

ADR 0427: its scrollbars' thumb colour (`scrollbar-color: thumb track`); null: the default, a light grey.

#### Inherited from

[`UIImage`](API-Class-UIImage).[`scrollbarThumbColor`](API-Class-UIImage#scrollbarthumbcolor)

***

### scrollbarTrackColor

Defined in: [src/engine/ui/components.ts:290](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L290)

ADR 0427: its scrollbars' track colour; null: the default, a faint dark strip.

#### Inherited from

[`UIImage`](API-Class-UIImage).[`scrollbarTrackColor`](API-Class-UIImage#scrollbartrackcolor)

***

### scrollbarWidth

Defined in: [src/engine/ui/components.ts:286](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L286)

ADR 0427: its scrollbars' thickness (`scrollbar-width`): `auto`, `thin` or `none`.

#### Inherited from

[`UIImage`](API-Class-UIImage).[`scrollbarWidth`](API-Class-UIImage#scrollbarwidth)

***

### scrollBehavior

Defined in: [src/engine/ui/components.ts:282](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L282)

ADR 0427: `smooth` animates scripted scrolling (`scrollTo`, `scrollBy`, `scrollIntoView` and navigation's); `auto` jumps.

#### Inherited from

[`UIImage`](API-Class-UIImage).[`scrollBehavior`](API-Class-UIImage#scrollbehavior)

***

### scrollMarginBottom

Defined in: [src/engine/ui/components.ts:319](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L319)

#### Inherited from

[`UIImage`](API-Class-UIImage).[`scrollMarginBottom`](API-Class-UIImage#scrollmarginbottom)

***

### scrollMarginLeft

Defined in: [src/engine/ui/components.ts:320](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L320)

#### Inherited from

[`UIImage`](API-Class-UIImage).[`scrollMarginLeft`](API-Class-UIImage#scrollmarginleft)

***

### scrollMarginRight

Defined in: [src/engine/ui/components.ts:318](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L318)

#### Inherited from

[`UIImage`](API-Class-UIImage).[`scrollMarginRight`](API-Class-UIImage#scrollmarginright)

***

### scrollMarginTop

Defined in: [src/engine/ui/components.ts:317](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L317)

ADR 0432: this element's snap area outset from its border box (`scroll-margin`), UI pixels per side.

#### Inherited from

[`UIImage`](API-Class-UIImage).[`scrollMarginTop`](API-Class-UIImage#scrollmargintop)

***

### scrollPaddingBottom

Defined in: [src/engine/ui/components.ts:314](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L314)

#### Inherited from

[`UIImage`](API-Class-UIImage).[`scrollPaddingBottom`](API-Class-UIImage#scrollpaddingbottom)

***

### scrollPaddingLeft

Defined in: [src/engine/ui/components.ts:315](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L315)

#### Inherited from

[`UIImage`](API-Class-UIImage).[`scrollPaddingLeft`](API-Class-UIImage#scrollpaddingleft)

***

### scrollPaddingRight

Defined in: [src/engine/ui/components.ts:313](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L313)

#### Inherited from

[`UIImage`](API-Class-UIImage).[`scrollPaddingRight`](API-Class-UIImage#scrollpaddingright)

***

### scrollPaddingTop

Defined in: [src/engine/ui/components.ts:312](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L312)

ADR 0432: a scroller's snapport inset from its padding box (`scroll-padding`), UI pixels per side.

#### Inherited from

[`UIImage`](API-Class-UIImage).[`scrollPaddingTop`](API-Class-UIImage#scrollpaddingtop)

***

### scrollSnapAlignBlock

Defined in: [src/engine/ui/components.ts:306](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L306)

ADR 0432: how this element lines up in its scroller when snapped, vertically (`scroll-snap-align`'s first value).

#### Inherited from

[`UIImage`](API-Class-UIImage).[`scrollSnapAlignBlock`](API-Class-UIImage#scrollsnapalignblock)

***

### scrollSnapAlignInline

Defined in: [src/engine/ui/components.ts:308](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L308)

ADR 0432: …and horizontally (`scroll-snap-align`'s second value; one value sets both).

#### Inherited from

[`UIImage`](API-Class-UIImage).[`scrollSnapAlignInline`](API-Class-UIImage#scrollsnapaligninline)

***

### scrollSnapAxis

Defined in: [src/engine/ui/components.ts:302](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L302)

ADR 0432: CSS Scroll Snap on a scroller (`scroll-snap-type: <axis> [mandatory | proximity]`): the axes it snaps
on. After the wheel settles, a touch drag's momentum, keys, `scrollTo`/`scrollBy`, `scrollIntoView` and
navigation, it rests where a descendant's `scroll-snap-align` says; after a layout change it snaps again.

#### Inherited from

[`UIImage`](API-Class-UIImage).[`scrollSnapAxis`](API-Class-UIImage#scrollsnapaxis)

***

### scrollSnapStop

Defined in: [src/engine/ui/components.ts:310](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L310)

ADR 0432: `always`: a scroll gesture stops at this element's snap position rather than passing over it.

#### Inherited from

[`UIImage`](API-Class-UIImage).[`scrollSnapStop`](API-Class-UIImage#scrollsnapstop)

***

### scrollSnapStrictness

Defined in: [src/engine/ui/components.ts:304](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L304)

ADR 0432: `mandatory` always rests on a snap position; `proximity` (the default) only near one.

#### Inherited from

[`UIImage`](API-Class-UIImage).[`scrollSnapStrictness`](API-Class-UIImage#scrollsnapstrictness)

***

### scrollX

Defined in: [src/engine/ui/components.ts:279](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L279)

ADR 0427: how far its content is scrolled right and down, in UI pixels (`scrollLeft`/`scrollTop` on the web).
Scripts write them; the UI core keeps them between 0 and how far the content reaches past its padding box, at
each layout. Only an element that clips (`overflow` other than `visible`) scrolls. ADR 0432: an axis whose content
starts at its far end (`row-reverse`, `column-reverse`, `direction: rtl`) is 0 showing that end and negative
toward the other, as CSSOM's offsets are.

#### Inherited from

[`UIImage`](API-Class-UIImage).[`scrollX`](API-Class-UIImage#scrollx)

***

### scrollY

Defined in: [src/engine/ui/components.ts:280](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L280)

#### Inherited from

[`UIImage`](API-Class-UIImage).[`scrollY`](API-Class-UIImage#scrolly)

***

### src

Defined in: [src/engine/ui/components.ts:589](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L589)

The video: a file in the project (`asset:videos/intro.webm`) or a URL.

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

[`UIImage`](API-Class-UIImage).[`time`](API-Class-UIImage#time)

***

### top

Defined in: [src/engine/ui/components.ts:180](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L180)

#### Inherited from

[`UIImage`](API-Class-UIImage).[`top`](API-Class-UIImage#top)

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

[`UIImage`](API-Class-UIImage).[`transform`](API-Class-UIImage#transform)

***

### transformMatrix

Defined in: [src/engine/ui/components.ts:365](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L365)

ADR 0430: a full 2D matrix applied after translate, rotate and scale, as `matrix(a, b, c, d, e, f)` (pixels); "" (the
default) for none. A stylesheet's `transform` list that doesn't fold into the three (one with `skew()`, `skewX()`,
`skewY()` or `matrix()`, or a rotation after an unequal scale) sets it. It animates as CSS interpolates matrices.

#### Inherited from

[`UIImage`](API-Class-UIImage).[`transformMatrix`](API-Class-UIImage#transformmatrix)

***

### transformOriginX

Defined in: [src/engine/ui/components.ts:358](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L358)

The point it turns and scales about, across its own box: pixels from its left edge, or a percentage of its width
(`transform-origin: left top`, `25% 75%`, `10px 4px`). Default: the middle.

#### Inherited from

[`UIImage`](API-Class-UIImage).[`transformOriginX`](API-Class-UIImage#transformoriginx)

***

### transformOriginY

Defined in: [src/engine/ui/components.ts:359](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L359)

#### Inherited from

[`UIImage`](API-Class-UIImage).[`transformOriginY`](API-Class-UIImage#transformoriginy)

***

### translateX

Defined in: [src/engine/ui/components.ts:346](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L346)

How far the element is drawn moved right: pixels, or a percentage of its own width (`"50%"`). A stylesheet's
`translate: x y` or `transform: translate(x, y)` sets it with `translateY`. (The `translate` attribute stays
HTML's localisation marker: in markup write `transform="translate(…)"` or `translate-x`.)

#### Inherited from

[`UIImage`](API-Class-UIImage).[`translateX`](API-Class-UIImage#translatex)

***

### translateY

Defined in: [src/engine/ui/components.ts:348](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L348)

How far it's drawn moved down: pixels, or a percentage of its own height.

#### Inherited from

[`UIImage`](API-Class-UIImage).[`translateY`](API-Class-UIImage#translatey)

***

### verticalAlign

Defined in: [src/engine/ui/components.ts:201](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L201)

Its place on a text's line (`vertical-align`), as an inline run or (ADR 0432) an atomic inline box: `sub` and `super`
lower and raise its baseline; `middle`, `top`, `bottom`, `text-top`, `text-bottom` align its box. Outside a text it
does nothing.

#### Inherited from

[`UIImage`](API-Class-UIImage).[`verticalAlign`](API-Class-UIImage#verticalalign)

***

### visible

Defined in: [src/engine/ui/components.ts:189](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L189)

False hides the element and its children but keeps its space (a disabled component or inactive node takes none).

#### Inherited from

[`UIImage`](API-Class-UIImage).[`visible`](API-Class-UIImage#visible)

***

### volume

Defined in: [src/engine/ui/components.ts:595](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L595)

0..1.

#### Implementation of

`UIMediaFields.volume`

***

### width

Defined in: [src/engine/ui/components.ts:176](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L176)

Pixels (`120`), a percentage of the parent (`"50%"`) or `"auto"` (sized by its content).

#### Inherited from

[`UIImage`](API-Class-UIImage).[`width`](API-Class-UIImage#width)

***

### willChange

Defined in: [src/engine/ui/components.ts:217](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L217)

CSS `will-change` (ADR 0666): anything but `auto` draws the element and its descendants in their own layer, a texture
drawn as a quad, so a change inside it redraws only that texture and moving it redraws nothing. For what moves or
changes often (a marker, a minimap, a clock); everything else is cheapest left in the canvas's base texture. Values
as in CSS (`transform`, `contents`, `opacity`, a comma list); not inherited.

#### Inherited from

[`UIImage`](API-Class-UIImage).[`willChange`](API-Class-UIImage#willchange)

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

[`UIImage`](API-Class-UIImage).[`world`](API-Class-UIImage#world)

***

### zIndex

Defined in: [src/engine/ui/components.ts:337](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L337)

Draw and pointer order among its siblings (higher on top, then document order), as in CSS. A non-zero value
draws the element and its children together, ordered within it.

#### Inherited from

[`UIImage`](API-Class-UIImage).[`zIndex`](API-Class-UIImage#zindex)

## Methods

### \_onDetach()

```ts
_onDetach(): void;
```

Defined in: [src/engine/ui/components.ts:660](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L660)

#### Returns

`void`

#### Overrides

`UIImage._onDetach`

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

[`UIImage`](API-Class-UIImage).[`instantiate`](API-Class-UIImage#instantiate)

***

### off()

```ts
off(type, listener): void;
```

Defined in: [src/engine/ui/components.ts:646](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L646)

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

Defined in: [src/engine/ui/components.ts:642](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L642)

Listen to a media event (`play`, `pause`, `ended`, `timeupdate`, `volumechange`, `durationchange`…).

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

Defined in: [src/engine/ui/components.ts:615](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L615)

#### Returns

`void`

***

### play()

```ts
play(): Promise<void>;
```

Defined in: [src/engine/ui/components.ts:611](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L611)

#### Returns

`Promise`\<`void`\>
