# Class: UIButton

Defined in: [src/engine/ui/components.ts:214](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L214)

A panel that takes the pointer. Its children (usually a `UIText`, which has the font) are its label. Read its state
from scripts: `hovered`, `pressed`, and `clicked`, true for the frame a click finished, like
`Input.getMouseButtonUp`. A pointer press on a button goes to the UI, not to `Input`. The state is the
UI core's (its interaction log, ADR 0309).

## Extends

- `UIFocusable`

## Constructors

### Constructor

```ts
new UIButton(): UIButton;
```

Defined in: [src/engine/ui/components.ts:220](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L220)

#### Returns

`UIButton`

#### Overrides

`UIFocusable.constructor`

## Properties

### alignItems

```ts
alignItems: UIAlign = "stretch";
```

Defined in: [src/engine/ui/components.ts:93](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L93)

#### Inherited from

`UIFocusable.alignItems`

***

### backgroundColor

```ts
backgroundColor: Color | null = null;
```

Defined in: [src/engine/ui/components.ts:136](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L136)

Null: transparent.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`backgroundColor`](API-Class-UIInputField#backgroundcolor)

***

### borderColor

```ts
borderColor: Color = Color.black;
```

Defined in: [src/engine/ui/components.ts:139](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L139)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`borderColor`](API-Class-UIInputField#bordercolor)

***

### borderRadius

```ts
borderRadius: number = 0;
```

Defined in: [src/engine/ui/components.ts:137](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L137)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`borderRadius`](API-Class-UIInputField#borderradius)

***

### borderWidth

```ts
borderWidth: number = 0;
```

Defined in: [src/engine/ui/components.ts:138](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L138)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`borderWidth`](API-Class-UIInputField#borderwidth)

***

### bottom

```ts
bottom: UILength = "auto";
```

Defined in: [src/engine/ui/components.ts:107](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L107)

#### Inherited from

`UIFocusable.bottom`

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

`UIFocusable.display`

***

### flexDirection

```ts
flexDirection: UIFlexDirection = "row";
```

Defined in: [src/engine/ui/components.ts:91](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L91)

How this element lays out its children.

#### Inherited from

`UIFocusable.flexDirection`

***

### flexGrow

```ts
flexGrow: number = 0;
```

Defined in: [src/engine/ui/components.ts:110](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L110)

How much of the parent's free space this element takes, relative to its siblings.

#### Inherited from

[`UIImage`](API-Class-UIImage).[`flexGrow`](API-Class-UIImage#flexgrow)

***

### focusable

```ts
focusable: boolean = true;
```

Defined in: [src/engine/ui/components.ts:184](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L184)

False takes it out of focus: navigation skips it and a click doesn't focus it.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`focusable`](API-Class-UIInputField#focusable)

***

### focusColor

```ts
focusColor: Color;
```

Defined in: [src/engine/ui/components.ts:186](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L186)

Drawn while it has focus and the last UI input was navigation, not the pointer.

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`focusColor`](API-Class-UIInputField#focuscolor)

***

### gap

```ts
gap: number = 0;
```

Defined in: [src/engine/ui/components.ts:95](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L95)

Space between children.

#### Inherited from

[`UIImage`](API-Class-UIImage).[`gap`](API-Class-UIImage#gap)

***

### height

```ts
height: UILength = "auto";
```

Defined in: [src/engine/ui/components.ts:102](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L102)

#### Inherited from

`UIFocusable.height`

***

### hoverColor

```ts
hoverColor: Color;
```

Defined in: [src/engine/ui/components.ts:215](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L215)

***

### interactable

```ts
interactable: boolean = true;
```

Defined in: [src/engine/ui/components.ts:218](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L218)

False: the button ignores the pointer (it still blocks it from the game) and stays unhovered.

***

### justifyContent

```ts
justifyContent: UIJustify = "flex-start";
```

Defined in: [src/engine/ui/components.ts:92](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L92)

#### Inherited from

`UIFocusable.justifyContent`

***

### left

```ts
left: UILength = "auto";
```

Defined in: [src/engine/ui/components.ts:108](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L108)

#### Inherited from

`UIFocusable.left`

***

### margin

```ts
margin: number = 0;
```

Defined in: [src/engine/ui/components.ts:99](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L99)

Space around the element, on every side.

#### Inherited from

[`UIImage`](API-Class-UIImage).[`margin`](API-Class-UIImage#margin)

***

### navDown

```ts
navDown: GameObject | null = null;
```

Defined in: [src/engine/ui/components.ts:191](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L191)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`navDown`](API-Class-UIInputField#navdown)

***

### navigation

```ts
navigation: UINavigationMode = "auto";
```

Defined in: [src/engine/ui/components.ts:188](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L188)

`auto`: explicit neighbours, else the nearest element that way; `explicit`: neighbours only; `none`: `navigate` doesn't leave it.

#### Inherited from

`UIFocusable.navigation`

***

### navLeft

```ts
navLeft: GameObject | null = null;
```

Defined in: [src/engine/ui/components.ts:192](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L192)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`navLeft`](API-Class-UIInputField#navleft)

***

### navRight

```ts
navRight: GameObject | null = null;
```

Defined in: [src/engine/ui/components.ts:193](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L193)

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`navRight`](API-Class-UIInputField#navright)

***

### navUp

```ts
navUp: GameObject | null = null;
```

Defined in: [src/engine/ui/components.ts:190](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L190)

Explicit neighbours: where `navigate` up, down, left and right goes from here (null: the search, in `auto`).

#### Inherited from

[`UIInputField`](API-Class-UIInputField).[`navUp`](API-Class-UIInputField#navup)

***

### opacity

```ts
opacity: number = 1;
```

Defined in: [src/engine/ui/components.ts:112](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L112)

0..1, multiplied into its children's.

#### Inherited from

[`UIImage`](API-Class-UIImage).[`opacity`](API-Class-UIImage#opacity)

***

### padding

```ts
padding: number = 0;
```

Defined in: [src/engine/ui/components.ts:97](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L97)

Space inside the element, on every side.

#### Inherited from

[`UIImage`](API-Class-UIImage).[`padding`](API-Class-UIImage#padding)

***

### positionType

```ts
positionType: UIPositionType = "relative";
```

Defined in: [src/engine/ui/components.ts:104](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L104)

`absolute` takes the element out of its parent's flow, placed by `top/right/bottom/left`.

#### Inherited from

`UIFocusable.positionType`

***

### pressedColor

```ts
pressedColor: Color;
```

Defined in: [src/engine/ui/components.ts:216](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L216)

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

[`UIImage`](API-Class-UIImage).[`raycastTarget`](API-Class-UIImage#raycasttarget)

***

### right

```ts
right: UILength = "auto";
```

Defined in: [src/engine/ui/components.ts:106](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L106)

#### Inherited from

`UIFocusable.right`

***

### top

```ts
top: UILength = "auto";
```

Defined in: [src/engine/ui/components.ts:105](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L105)

#### Inherited from

`UIFocusable.top`

***

### visible

```ts
visible: boolean = true;
```

Defined in: [src/engine/ui/components.ts:114](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L114)

False hides the element and its children but keeps its space (a disabled component or inactive node takes none).

#### Inherited from

[`UIImage`](API-Class-UIImage).[`visible`](API-Class-UIImage#visible)

***

### width

```ts
width: UILength = "auto";
```

Defined in: [src/engine/ui/components.ts:101](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L101)

Pixels (`120`), a percentage of the parent (`"50%"`) or `"auto"` (sized by its content).

#### Inherited from

`UIFocusable.width`

## Accessors

### clicked

#### Get Signature

```ts
get clicked(): boolean;
```

Defined in: [src/engine/ui/components.ts:240](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L240)

True for the one frame a click on the button finished (pressed and released over it, or `submit` while it had focus), in every phase of that frame.

##### Returns

`boolean`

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

`UIFocusable.enabled`

***

### focused

#### Get Signature

```ts
get focused(): boolean;
```

Defined in: [src/engine/ui/components.ts:245](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L245)

True while it has focus (a click, a script or navigation gave it). Set it to focus or unfocus the button.

##### Returns

`boolean`

#### Set Signature

```ts
set focused(value): void;
```

Defined in: [src/engine/ui/components.ts:249](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L249)

True while it has focus.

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

Defined in: [src/engine/ui/components.ts:200](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L200)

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

Defined in: [src/engine/core/Component.ts:37](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L37)

Unity-style alias for `node`.

##### Returns

[`GameObject`](API-Class-GameObject)

#### Inherited from

`UIFocusable.gameObject`

***

### hovered

#### Get Signature

```ts
get hovered(): boolean;
```

Defined in: [src/engine/ui/components.ts:230](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L230)

True while the pointer is over the button (and it's interactable).

##### Returns

`boolean`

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

`UIFocusable.isActiveAndEnabled`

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

`UIFocusable.node`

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

`UIFocusable.owner`

***

### pressed

#### Get Signature

```ts
get pressed(): boolean;
```

Defined in: [src/engine/ui/components.ts:235](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/components.ts#L235)

True from the press on the button until the pointer button is released.

##### Returns

`boolean`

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

`UIFocusable.time`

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

`UIFocusable.transform`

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

`UIFocusable.world`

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

`UIFocusable.instantiate`
