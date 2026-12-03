# Class: UIControlMapper

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:173](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L173)

A rebinding screen for one player: put it on any node (it draws on a screen canvas of its own, or
just above a game's canvas it's under). Rows list the actions (`actions`, or every defined action), one per
part for a composite binding (Move Up, Move Down…), with a keyboard and a gamepad cell. Clicking
a cell (with the mouse, or `submit` on it after focus navigation brought focus there) waits for
the player's next press (`PlayerInput.rebind`, adding a binding when the cell is empty; Escape
cancels, as does hiding or removing the screen, or changing `player`, while it waits) and shows
any conflict. Delete or Backspace on the focused cell, or **Unbind** (for the cell last
focused), removes its binding (`PlayerInput.unbind`). **Reset to defaults** drops the
player's changes; **Save** writes them with `saveBindings`.

## Extends

- [`Component`](API-Class-Component)

## Constructors

### Constructor

```ts
new UIControlMapper(): UIControlMapper;
```

#### Returns

`UIControlMapper`

#### Inherited from

[`Component`](API-Class-Component).[`constructor`](API-Class-Component#constructor)

## Properties

### accentColor

```ts
accentColor: Color;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:214](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L214)

The focused button's border (shown after mouse use too), and the cell waiting for a press.

***

### actionLabels

```ts
actionLabels: Record<string, string> = {};
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:223](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L223)

Display names by action name (`{ jump: "Jump", "game.Vehicle:honk": "Horn" }`); others are title-cased.

***

### actions

```ts
actions: string = "";
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:177](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L177)

The actions to list, comma-separated (`"jump, move, game.Vehicle:honk"`); empty lists every action of every action set but the engine's UI actions (`engine.UIActions`, listed only when named here).

***

### backgroundColor

```ts
backgroundColor: Color;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:209](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L209)

***

### cancelControls

```ts
cancelControls: string = "";
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:192](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L192)

The controls that cancel a rebind, comma-separated (`"<Keyboard>/escape, <Gamepad>/start"`). Empty: the engine's
default, Escape and the gamepad's back button (`<Gamepad>/select`, ADR 0656).

***

### cellColor

```ts
cellColor: Color;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:210](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L210)

***

### fontSize

```ts
fontSize: number = 18;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:206](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L206)

***

### gamepad

```ts
gamepad: boolean = true;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:183](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L183)

Show the gamepad column.

***

### glyphSize

```ts
glyphSize: number = 30;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:208](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L208)

Glyph height in UI pixels.

***

### holdToToggleActions

```ts
holdToToggleActions: string = "";
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:200](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L200)

Button actions with a press-to-toggle switch (hold-to-toggle), comma-separated.

***

### hoverColor

```ts
hoverColor: Color;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:211](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L211)

***

### invertYActions

```ts
invertYActions: string = "";
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:196](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L196)

Vector or axis actions with an Invert Y toggle, comma-separated (`"look"`).

***

### keyboard

```ts
keyboard: boolean = true;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:181](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L181)

Show the keyboard (and mouse) column.

***

### modal

```ts
modal: boolean = false;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:179](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L179)

Keep focus in the screen (its canvas's `modal`) while it's shown. Only for the canvas it makes; under a game's canvas, set that canvas's `modal`.

***

### mutedColor

```ts
mutedColor: Color;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:216](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L216)

***

### player

```ts
player: number = 0;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:175](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L175)

The player's index.

***

### pressedColor

```ts
pressedColor: Color;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:212](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L212)

***

### profile

```ts
profile: string = "";
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:185](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L185)

Profile name for `saveBindings` (empty: `player<index>`).

***

### repeatActions

```ts
repeatActions: string = "";
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:202](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L202)

The button actions that repeat when repeat is on, comma-separated (empty: every button action).

***

### sensitivityActions

```ts
sensitivityActions: string = "";
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:198](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L198)

Actions with a sensitivity stepper, comma-separated.

***

### showAccessibility

```ts
showAccessibility: boolean = false;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:194](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L194)

Show the accessibility section below the bindings: the rows the next four fields ask for, then repeat and the stick dead zone.

***

### text

```ts
text: UIControlMapperText;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:221](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L221)

Words it shows (change them to translate). Display names for actions go in `actionLabels`.

***

### textColor

```ts
textColor: Color = Color.white;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:215](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L215)

***

### timeout

```ts
timeout: number = 10;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:187](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L187)

Seconds to wait for a press before giving up (0: wait until a press or a cancel control).

***

### title

```ts
title: string = "Controls";
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:203](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L203)

***

### warningColor

```ts
warningColor: Color;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:218](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L218)

Conflicting bindings and warnings.

***

### width

```ts
width: UILength = "720";
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:205](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L205)

The panel's width in UI pixels (`720`), a percentage, or `"auto"`.

## Accessors

### conflicts

#### Get Signature

```ts
get conflicts(): readonly string[];
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:260](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L260)

The conflicts the last rebind reported, as `"<context>: <action>"`.

##### Returns

readonly `string`[]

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

[`Component`](API-Class-Component).[`enabled`](API-Class-Component#enabled)

***

### focusedCell

#### Get Signature

```ts
get focusedCell(): UIControlMapperCell | null;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:269](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L269)

The binding cell that has focus (ADR 0340), or null when focus is elsewhere (an accessibility
row, a button, another screen). Delete and Backspace unbind it. To move focus, set a cell's
`button.focused`.

##### Returns

[`UIControlMapperCell`](API-Interface-UIControlMapperCell) \| `null`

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

[`Component`](API-Class-Component).[`gameObject`](API-Class-Component#gameobject)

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

[`Component`](API-Class-Component).[`isActiveAndEnabled`](API-Class-Component#isactiveandenabled)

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

[`Component`](API-Class-Component).[`node`](API-Class-Component#node)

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

[`Component`](API-Class-Component).[`owner`](API-Class-Component#owner)

***

### rebinding

#### Get Signature

```ts
get rebinding(): 
  | {
  action: string;
  device: UIControlMapperDevice;
}
  | null;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:250](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L250)

The rebind being waited for, or null.

##### Returns

  \| \{
  `action`: `string`;
  `device`: [`UIControlMapperDevice`](API-Type-UIControlMapperDevice);
\}
  \| `null`

***

### resetButton

#### Get Signature

```ts
get resetButton(): UIButton | null;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:279](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L279)

##### Returns

[`UIButton`](API-Class-UIButton) \| `null`

***

### rows

#### Get Signature

```ts
get rows(): readonly UIControlMapperRow[];
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:240](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L240)

The rows as last shown (empty before the first frame).

##### Returns

readonly [`UIControlMapperRow`](API-Interface-UIControlMapperRow)[]

***

### saveButton

#### Get Signature

```ts
get saveButton(): UIButton | null;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:283](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L283)

##### Returns

[`UIButton`](API-Class-UIButton) \| `null`

***

### settings

#### Get Signature

```ts
get settings(): readonly UIControlMapperSetting[];
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:245](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L245)

The accessibility rows as last shown (empty unless `showAccessibility`).

##### Returns

readonly [`UIControlMapperSetting`](API-Interface-UIControlMapperSetting)[]

***

### status

#### Get Signature

```ts
get status(): string;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:255](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L255)

The status line ("Press a key… (Esc to cancel)", a conflict, "Saved.").

##### Returns

`string`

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

[`Component`](API-Class-Component).[`time`](API-Class-Component#time)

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

[`Component`](API-Class-Component).[`transform`](API-Class-Component#transform)

***

### unbindButton

#### Get Signature

```ts
get unbindButton(): UIButton | null;
```

Defined in: [src/plugins/ui/runtime/UIControlMapper.ts:275](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/UIControlMapper.ts#L275)

The Unbind, Reset and Save buttons (null before the first frame). Unbind acts on the focused binding cell, or the one last focused.

##### Returns

[`UIButton`](API-Class-UIButton) \| `null`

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

[`Component`](API-Class-Component).[`world`](API-Class-Component#world)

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

[`Component`](API-Class-Component).[`instantiate`](API-Class-Component#instantiate)
