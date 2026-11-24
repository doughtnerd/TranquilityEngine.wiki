# Class: UIText

Defined in: [src/engine/ui/components.ts:148](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L148)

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

### alignItems

```ts
alignItems: UIAlign = "stretch";
```

Defined in: [src/engine/ui/components.ts:93](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L93)

#### Inherited from

`UIElement.alignItems`

***

### bottom

```ts
bottom: UILength = "auto";
```

Defined in: [src/engine/ui/components.ts:107](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L107)

#### Inherited from

`UIElement.bottom`

***

### color

```ts
color: Color = Color.white;
```

Defined in: [src/engine/ui/components.ts:156](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L156)

***

### display

```ts
display: UIDisplay = "flex";
```

Defined in: [src/engine/ui/components.ts:120](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L120)

`none` removes the element and its children from layout, drawing and the pointer, like CSS
`display: none`, while its node stays active (its scripts run, and its state reads as before).
`flex` (the default) lays it out.

#### Inherited from

`UIElement.display`

***

### flexDirection

```ts
flexDirection: UIFlexDirection = "row";
```

Defined in: [src/engine/ui/components.ts:91](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L91)

How this element lays out its children.

#### Inherited from

`UIElement.flexDirection`

***

### flexGrow

```ts
flexGrow: number = 0;
```

Defined in: [src/engine/ui/components.ts:110](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L110)

How much of the parent's free space this element takes, relative to its siblings.

#### Inherited from

`UIElement.flexGrow`

***

### font

```ts
font: string = "";
```

Defined in: [src/engine/ui/components.ts:154](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L154)

A font file in the project (`asset:fonts/Pirata.ttf`; `.ttf`, `.otf`, `.woff` or `.woff2`), loaded
the first time it's used; empty is the bundled Inter. Characters the font lacks use Inter.

***

### fontSize

```ts
fontSize: number = 16;
```

Defined in: [src/engine/ui/components.ts:155](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L155)

***

### fontWeight

```ts
fontWeight: string = "normal";
```

Defined in: [src/engine/ui/components.ts:158](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L158)

`"light"` (300), `"normal"` (400), `"medium"` (500), `"semi-bold"` (600), `"bold"` (700), or a whole number 1–1000 (anything else is 400).

***

### gap

```ts
gap: number = 0;
```

Defined in: [src/engine/ui/components.ts:95](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L95)

Space between children.

#### Inherited from

`UIElement.gap`

***

### height

```ts
height: UILength = "auto";
```

Defined in: [src/engine/ui/components.ts:102](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L102)

#### Inherited from

`UIElement.height`

***

### justifyContent

```ts
justifyContent: UIJustify = "flex-start";
```

Defined in: [src/engine/ui/components.ts:92](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L92)

#### Inherited from

`UIElement.justifyContent`

***

### left

```ts
left: UILength = "auto";
```

Defined in: [src/engine/ui/components.ts:108](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L108)

#### Inherited from

`UIElement.left`

***

### margin

```ts
margin: number = 0;
```

Defined in: [src/engine/ui/components.ts:99](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L99)

Space around the element, on every side.

#### Inherited from

`UIElement.margin`

***

### opacity

```ts
opacity: number = 1;
```

Defined in: [src/engine/ui/components.ts:112](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L112)

0..1, multiplied into its children's.

#### Inherited from

`UIElement.opacity`

***

### padding

```ts
padding: number = 0;
```

Defined in: [src/engine/ui/components.ts:97](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L97)

Space inside the element, on every side.

#### Inherited from

`UIElement.padding`

***

### positionType

```ts
positionType: UIPositionType = "relative";
```

Defined in: [src/engine/ui/components.ts:104](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L104)

`absolute` takes the element out of its parent's flow, placed by `top/right/bottom/left`.

#### Inherited from

`UIElement.positionType`

***

### raycastTarget

```ts
raycastTarget: boolean = true;
```

Defined in: [src/engine/ui/components.ts:129](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L129)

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

Defined in: [src/engine/ui/components.ts:106](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L106)

#### Inherited from

`UIElement.right`

***

### text

```ts
text: string = "";
```

Defined in: [src/engine/ui/components.ts:149](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L149)

***

### textAlign

```ts
textAlign: UITextAlign = "start";
```

Defined in: [src/engine/ui/components.ts:160](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L160)

`start` (the default) and `end` follow the language's direction: `start` is left in English, right in Arabic.

***

### top

```ts
top: UILength = "auto";
```

Defined in: [src/engine/ui/components.ts:105](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L105)

#### Inherited from

`UIElement.top`

***

### visible

```ts
visible: boolean = true;
```

Defined in: [src/engine/ui/components.ts:114](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L114)

False hides the element and its children but keeps its space (a disabled component or inactive node takes none).

#### Inherited from

`UIElement.visible`

***

### width

```ts
width: UILength = "auto";
```

Defined in: [src/engine/ui/components.ts:101](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L101)

Pixels (`120`), a percentage of the parent (`"50%"`) or `"auto"` (sized by its content).

#### Inherited from

`UIElement.width`

***

### wordBreak

```ts
wordBreak: UIWordBreak = "break-word";
```

Defined in: [src/engine/ui/components.ts:162](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L162)

How lines wrap: at word boundaries, anywhere, or never.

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
