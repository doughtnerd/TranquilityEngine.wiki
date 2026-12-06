# Class: Input

Defined in: [src/engine/input/Input.ts:98](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/Input.ts#L98)

Keyboard and pointer input, snapshotted once per frame (ADR 0011 step 2) so `getKeyDown`
gives the same answer everywhere in a frame. Key names are lower-case `KeyboardEvent.key`
values, with `"space"`, `"escape"` and `"enter"` as friendly names. What the devices did comes
from the device snapshot (`devices.ts`, ADR 0310), after UI-first routing (ADR 0069).

## Constructors

### Constructor

```ts
new Input(): Input;
```

#### Returns

`Input`

## Accessors

### anyKeyDown

#### Get Signature

```ts
get static anyKeyDown(): boolean;
```

Defined in: [src/engine/input/Input.ts:115](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/Input.ts#L115)

True if any key or pointer button went down this frame (and didn't go to the UI).

##### Returns

`boolean`

***

### inject

#### Get Signature

```ts
get static inject(): DeviceEventSink;
```

Defined in: [src/engine/input/Input.ts:180](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/Input.ts#L180)

Report device events yourself, as an adapter does (ADR 0337): virtual devices (on-screen
controls), automation, replaying raw input, tests. Events reach the game at the next frame's
snapshot, through UI routing, the device entities and actions, like real devices'. Gamepads
are identified by any id ≥ 0 you choose; announce one with `gamepadConnected` first. Touches
and the pen are devices of their own here: unlike the DOM adapter, injecting them doesn't also
move or press the pointer.

```ts
Input.inject.gamepadConnected({ id: 7, name: "Virtual pad", family: "xbox" });
Input.inject.gamepadButton(7, 0, 1); // buttonSouth down
```

##### Returns

[`DeviceEventSink`](API-Interface-DeviceEventSink)

***

### keyboardOverUI

#### Get Signature

```ts
get static keyboardOverUI(): boolean;
```

Defined in: [src/engine/input/Input.ts:132](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/Input.ts#L132)

True while a `UIInputField` is focused: keys go to it, and `getKey*` report false (ADR 0069).

##### Returns

`boolean`

***

### mouseDelta

#### Get Signature

```ts
get static mouseDelta(): Vector2;
```

Defined in: [src/engine/input/Input.ts:158](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/Input.ts#L158)

Pointer movement since the last frame in CSS pixels (+x right, +y down). A drag that
starts on the canvas keeps reporting movement outside it. Returns a copy.

##### Returns

[`Vector2`](API-Class-Vector2)

***

### mousePosition

#### Get Signature

```ts
get static mousePosition(): Vector2;
```

Defined in: [src/engine/input/Input.ts:150](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/Input.ts#L150)

Pointer position in canvas pixels (origin top-left). Returns a copy.

##### Returns

[`Vector2`](API-Class-Vector2)

***

### mouseScrollDelta

#### Get Signature

```ts
get static mouseScrollDelta(): Vector2;
```

Defined in: [src/engine/input/Input.ts:163](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/Input.ts#L163)

Wheel / trackpad scroll since the last frame in pixels (+y = scrolled down). Returns a copy.

##### Returns

[`Vector2`](API-Class-Vector2)

***

### pointerOverUI

#### Get Signature

```ts
get static pointerOverUI(): boolean;
```

Defined in: [src/engine/input/Input.ts:127](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/Input.ts#L127)

True when the pointer is over UI that stops it: any element whose `raycastTarget` is on (text,
images, buttons, input fields, and panels that draw a background or border; ADR 0069, 0385), not
only interactable UI. That frame's mouse-button presses go to the UI: `getMouseButtonDown`
reports false for them, and `getMouseButton` and `getMouseButtonUp` stay false for them until
they're released. It says where presses go, not whether the pointer is over the game: aiming by
hover can ignore it, and HUD elements that shouldn't block presses turn `raycastTarget` off.

##### Returns

`boolean`

## Methods

### getKey()

```ts
static getKey(key): boolean;
```

Defined in: [src/engine/input/Input.ts:100](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/Input.ts#L100)

True while the key is held (including the frame it went down).

#### Parameters

##### key

`string`

#### Returns

`boolean`

***

### getKeyDown()

```ts
static getKeyDown(key): boolean;
```

Defined in: [src/engine/input/Input.ts:105](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/Input.ts#L105)

True only in the frame the key went down.

#### Parameters

##### key

`string`

#### Returns

`boolean`

***

### getKeyUp()

```ts
static getKeyUp(key): boolean;
```

Defined in: [src/engine/input/Input.ts:110](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/Input.ts#L110)

True only in the frame the key was released.

#### Parameters

##### key

`string`

#### Returns

`boolean`

***

### getMouseButton()

```ts
static getMouseButton(button?): boolean;
```

Defined in: [src/engine/input/Input.ts:137](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/Input.ts#L137)

Mouse button held; the primary touch and the pen's tip are button 0 (the DOM adapter reports them as the pointer).

#### Parameters

##### button?

`number` = `0`

#### Returns

`boolean`

***

### getMouseButtonDown()

```ts
static getMouseButtonDown(button?): boolean;
```

Defined in: [src/engine/input/Input.ts:141](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/Input.ts#L141)

#### Parameters

##### button?

`number` = `0`

#### Returns

`boolean`

***

### getMouseButtonUp()

```ts
static getMouseButtonUp(button?): boolean;
```

Defined in: [src/engine/input/Input.ts:145](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/Input.ts#L145)

#### Parameters

##### button?

`number` = `0`

#### Returns

`boolean`

***

### requestHidGamepads()

```ts
static requestHidGamepads(): Promise<number>;
```

Defined in: [src/engine/input/Input.ts:198](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/Input.ts#L198)

Enhanced gamepads in Chromium browsers (WebHID): open the browser's chooser for DualSense,
DualShock 4 and Switch Pro controllers and report the ones the player picks with gyro,
accelerometer, adaptive triggers and lights. Call it from a click or key press (the browser
requires one). Resolves with how many controllers are now open; 0 where WebHID doesn't exist
(other browsers, desktop builds, where SDL already gives all of this) or nothing was picked.
Controllers picked once are reopened automatically on later visits.

```ts
enhanceButton.addEventListener("click", async () => {
  const opened = await Input.requestHidGamepads();
});
```

#### Returns

`Promise`\<`number`\>
