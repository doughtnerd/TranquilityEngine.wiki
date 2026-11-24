# Class: UIControlMapper

Defined in: [src/engine/ui/controlMapper.ts:321](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/controlMapper.ts#L321)

A rebinding screen for one player: put it on a node under a `UICanvas` (or anywhere: it makes a
screen canvas of its own). Rows list the actions (`actions`, or every defined action), one per
part for a composite binding (Move Up, Move Down…), with a keyboard and a gamepad cell. Clicking
a cell (with the mouse, or `submit` on it after focus navigation brought focus there) waits for
the player's next press (`PlayerInput.rebind`, adding a binding when the cell is empty; Escape
cancels) and shows any conflict. Delete or Backspace on the focused cell, or **Unbind** (for the
cell last focused), removes its binding (`PlayerInput.unbind`). **Reset to defaults** drops the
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

Defined in: [src/engine/ui/controlMapper.ts:357](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/controlMapper.ts#L357)

The focused button's border (shown after mouse use too), and the cell waiting for a press.

***

### actionLabels

```ts
actionLabels: Record<string, string> = {};
```

Defined in: [src/engine/ui/controlMapper.ts:366](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/controlMapper.ts#L366)

Display names by action name (`{ jump: "Jump", "game.Vehicle:honk": "Horn" }`); others are title-cased.

***

### actions

```ts
actions: string = "";
```

Defined in: [src/engine/ui/controlMapper.ts:325](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/controlMapper.ts#L325)

The actions to list, comma-separated (`"jump, move, game.Vehicle:honk"`); empty lists every action of every action set but the engine's UI actions (`engine.UIActions`, listed only when named here).

***

### backgroundColor

```ts
backgroundColor: Color;
```

Defined in: [src/engine/ui/controlMapper.ts:352](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/controlMapper.ts#L352)

***

### cellColor

```ts
cellColor: Color;
```

Defined in: [src/engine/ui/controlMapper.ts:353](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/controlMapper.ts#L353)

***

### fontSize

```ts
fontSize: number = 18;
```

Defined in: [src/engine/ui/controlMapper.ts:349](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/controlMapper.ts#L349)

***

### gamepad

```ts
gamepad: boolean = true;
```

Defined in: [src/engine/ui/controlMapper.ts:331](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/controlMapper.ts#L331)

Show the gamepad column.

***

### glyphSize

```ts
glyphSize: number = 30;
```

Defined in: [src/engine/ui/controlMapper.ts:351](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/controlMapper.ts#L351)

Glyph height in UI pixels.

***

### holdToToggleActions

```ts
holdToToggleActions: string = "";
```

Defined in: [src/engine/ui/controlMapper.ts:343](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/controlMapper.ts#L343)

Button actions with a press-to-toggle switch (hold-to-toggle), comma-separated.

***

### hoverColor

```ts
hoverColor: Color;
```

Defined in: [src/engine/ui/controlMapper.ts:354](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/controlMapper.ts#L354)

***

### invertYActions

```ts
invertYActions: string = "";
```

Defined in: [src/engine/ui/controlMapper.ts:339](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/controlMapper.ts#L339)

Vector or axis actions with an Invert Y toggle, comma-separated (`"look"`).

***

### keyboard

```ts
keyboard: boolean = true;
```

Defined in: [src/engine/ui/controlMapper.ts:329](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/controlMapper.ts#L329)

Show the keyboard (and mouse) column.

***

### modal

```ts
modal: boolean = false;
```

Defined in: [src/engine/ui/controlMapper.ts:327](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/controlMapper.ts#L327)

Keep focus in the screen (its canvas's `modal`) while it's shown. Only for the canvas it makes; under a game's canvas, set that canvas's `modal`.

***

### mutedColor

```ts
mutedColor: Color;
```

Defined in: [src/engine/ui/controlMapper.ts:359](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/controlMapper.ts#L359)

***

### player

```ts
player: number = 0;
```

Defined in: [src/engine/ui/controlMapper.ts:323](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/controlMapper.ts#L323)

The player's index.

***

### pressedColor

```ts
pressedColor: Color;
```

Defined in: [src/engine/ui/controlMapper.ts:355](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/controlMapper.ts#L355)

***

### profile

```ts
profile: string = "";
```

Defined in: [src/engine/ui/controlMapper.ts:333](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/controlMapper.ts#L333)

Profile name for `saveBindings` (empty: `player<index>`).

***

### repeatActions

```ts
repeatActions: string = "";
```

Defined in: [src/engine/ui/controlMapper.ts:345](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/controlMapper.ts#L345)

The button actions that repeat when repeat is on, comma-separated (empty: every button action).

***

### sensitivityActions

```ts
sensitivityActions: string = "";
```

Defined in: [src/engine/ui/controlMapper.ts:341](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/controlMapper.ts#L341)

Actions with a sensitivity stepper, comma-separated.

***

### showAccessibility

```ts
showAccessibility: boolean = false;
```

Defined in: [src/engine/ui/controlMapper.ts:337](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/controlMapper.ts#L337)

Show the accessibility section below the bindings: the rows the next four fields ask for, then repeat and the stick dead zone.

***

### text

```ts
text: UIControlMapperText;
```

Defined in: [src/engine/ui/controlMapper.ts:364](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/controlMapper.ts#L364)

Words it shows (change them to translate). Display names for actions go in `actionLabels`.

***

### textColor

```ts
textColor: Color = Color.white;
```

Defined in: [src/engine/ui/controlMapper.ts:358](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/controlMapper.ts#L358)

***

### timeout

```ts
timeout: number = 10;
```

Defined in: [src/engine/ui/controlMapper.ts:335](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/controlMapper.ts#L335)

Seconds to wait for a press before giving up (0: wait until a press or Escape).

***

### title

```ts
title: string = "Controls";
```

Defined in: [src/engine/ui/controlMapper.ts:346](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/controlMapper.ts#L346)

***

### warningColor

```ts
warningColor: Color;
```

Defined in: [src/engine/ui/controlMapper.ts:361](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/controlMapper.ts#L361)

Conflicting bindings and warnings.

***

### width

```ts
width: UILength = "720";
```

Defined in: [src/engine/ui/controlMapper.ts:348](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/controlMapper.ts#L348)

The panel's width in UI pixels (`720`), a percentage, or `"auto"`.

## Accessors

### conflicts

#### Get Signature

```ts
get conflicts(): readonly string[];
```

Defined in: [src/engine/ui/controlMapper.ts:404](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/controlMapper.ts#L404)

The conflicts the last rebind reported, as `"<context>: <action>"`.

##### Returns

readonly `string`[]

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

[`Component`](API-Class-Component).[`enabled`](API-Class-Component#enabled)

***

### focusedCell

#### Get Signature

```ts
get focusedCell(): UIControlMapperCell | null;
```

Defined in: [src/engine/ui/controlMapper.ts:413](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/controlMapper.ts#L413)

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

Defined in: [src/engine/core/Component.ts:37](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L37)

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

Defined in: [src/engine/core/Component.ts:68](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L68)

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

Defined in: [src/engine/core/Component.ts:32](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L32)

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

Defined in: [src/engine/core/Component.ts:45](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/Component.ts#L45)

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

Defined in: [src/engine/ui/controlMapper.ts:394](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/controlMapper.ts#L394)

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

Defined in: [src/engine/ui/controlMapper.ts:423](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/controlMapper.ts#L423)

##### Returns

[`UIButton`](API-Class-UIButton) \| `null`

***

### rows

#### Get Signature

```ts
get rows(): readonly UIControlMapperRow[];
```

Defined in: [src/engine/ui/controlMapper.ts:384](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/controlMapper.ts#L384)

The rows as last shown (empty before the first frame).

##### Returns

readonly [`UIControlMapperRow`](API-Interface-UIControlMapperRow)[]

***

### saveButton

#### Get Signature

```ts
get saveButton(): UIButton | null;
```

Defined in: [src/engine/ui/controlMapper.ts:427](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/controlMapper.ts#L427)

##### Returns

[`UIButton`](API-Class-UIButton) \| `null`

***

### settings

#### Get Signature

```ts
get settings(): readonly UIControlMapperSetting[];
```

Defined in: [src/engine/ui/controlMapper.ts:389](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/controlMapper.ts#L389)

The accessibility rows as last shown (empty unless `showAccessibility`).

##### Returns

readonly [`UIControlMapperSetting`](API-Interface-UIControlMapperSetting)[]

***

### status

#### Get Signature

```ts
get status(): string;
```

Defined in: [src/engine/ui/controlMapper.ts:399](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/controlMapper.ts#L399)

The status line ("Press a key… (Esc to cancel)", a conflict, "Saved.").

##### Returns

`string`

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

[`Component`](API-Class-Component).[`time`](API-Class-Component#time)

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

[`Component`](API-Class-Component).[`transform`](API-Class-Component#transform)

***

### unbindButton

#### Get Signature

```ts
get unbindButton(): UIButton | null;
```

Defined in: [src/engine/ui/controlMapper.ts:419](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/controlMapper.ts#L419)

The Unbind, Reset and Save buttons (null before the first frame). Unbind acts on the focused binding cell, or the one last focused.

##### Returns

[`UIButton`](API-Class-UIButton) \| `null`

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

[`Component`](API-Class-Component).[`world`](API-Class-Component#world)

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

[`Component`](API-Class-Component).[`instantiate`](API-Class-Component#instantiate)
