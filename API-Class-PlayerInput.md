# Class: PlayerInput

Defined in: [src/engine/input/facade.ts:61](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/facade.ts#L61)

One player's input, as a script reads it. From a behavior (`this.input`) it reads the pawn the
behavior belongs to (the nearest node up its hierarchy with `ControlledBy` or an action set),
so it also works on a server, where pawns get their connection's actions; from `InputPlayers`
it reads the player's node.

## Accessors

### accessibility

#### Get Signature

```ts
get accessibility(): Readonly<InputAccessibility>;
```

Defined in: [src/engine/input/facade.ts:188](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/facade.ts#L188)

The player's accessibility settings (changes apply next frame).

##### Returns

`Readonly`\<[`InputAccessibility`](API-Interface-InputAccessibility)\>

#### Set Signature

```ts
set accessibility(value): void;
```

Defined in: [src/engine/input/facade.ts:192](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/facade.ts#L192)

##### Parameters

###### value

[`InputAccessibility`](API-Interface-InputAccessibility)

##### Returns

`void`

***

### battery

#### Get Signature

```ts
get battery(): 
  | {
  charging: boolean;
  level: number;
}
  | null;
```

Defined in: [src/engine/input/facade.ts:334](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/facade.ts#L334)

The battery of the player's gamepads: `level` 0..1 and whether it's `charging` (plugged in),
for the paired gamepad with the lowest level when there are several. Null when none of them
reports a level: no gamepad, a wired pad without a battery, or an adapter that can't tell (the
browser's Gamepad API; desktop builds and WebHID pads in Chromium can).

##### Returns

  \| \{
  `charging`: `boolean`;
  `level`: `number`;
\}
  \| `null`

***

### devices

#### Get Signature

```ts
get devices(): GameObject[];
```

Defined in: [src/engine/input/facade.ts:267](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/facade.ts#L267)

The device nodes paired with this player.

##### Returns

[`GameObject`](API-Class-GameObject)[]

***

### index

#### Get Signature

```ts
get index(): number;
```

Defined in: [src/engine/input/facade.ts:73](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/facade.ts#L73)

The player's index, or -1 when no local player is behind it (a server pawn).

##### Returns

`number`

***

### lastFamily

#### Get Signature

```ts
get lastFamily(): DeviceFamily;
```

Defined in: [src/engine/input/facade.ts:160](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/facade.ts#L160)

The family of the device this player last performed an action with (prompts follow it).

##### Returns

[`DeviceFamily`](API-Type-DeviceFamily)

***

### player

#### Get Signature

```ts
get player(): GameObject | null;
```

Defined in: [src/engine/input/facade.ts:78](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/facade.ts#L78)

The player's node (under the World's `Input` node), or null.

##### Returns

[`GameObject`](API-Class-GameObject) \| `null`

## Methods

### canceled()

```ts
canceled(action): boolean;
```

Defined in: [src/engine/input/facade.ts:137](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/facade.ts#L137)

#### Parameters

##### action

`string`

#### Returns

`boolean`

***

### completed()

```ts
completed(action): boolean;
```

Defined in: [src/engine/input/facade.ts:134](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/facade.ts#L134)

#### Parameters

##### action

`string`

#### Returns

`boolean`

***

### elapsed()

```ts
elapsed(action): number;
```

Defined in: [src/engine/input/facade.ts:108](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/facade.ts#L108)

Seconds the action has been actuated (hold progress, charge).

#### Parameters

##### action

`string`

#### Returns

`number`

***

### hasBindingChanges()

```ts
hasBindingChanges(action?): boolean;
```

Defined in: [src/engine/input/facade.ts:223](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/facade.ts#L223)

Whether the player has binding changes `resetBindings` would drop: replaced controls, added mappings or removed
ones. With `action` (bare or `"set.Id:action"`), only that action's, so a per-action Reset can be disabled when
there's nothing to reset (ADR 0661). Throws for an action no set has, as `resetBindings` does.

#### Parameters

##### action?

`string`

#### Returns

`boolean`

***

### held()

```ts
held(action): boolean;
```

Defined in: [src/engine/input/facade.ts:113](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/facade.ts#L113)

#### Parameters

##### action

`string`

#### Returns

`boolean`

***

### loadBindings()

```ts
loadBindings(profile?): Promise<boolean>;
```

Defined in: [src/engine/input/facade.ts:256](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/facade.ts#L256)

Load what `saveBindings` saved (a format 1 file is upgraded); false if nothing was saved, or the file is from a
newer Myco (refused with a warning, the bindings unchanged).

#### Parameters

##### profile?

`string`

#### Returns

`Promise`\<`boolean`\>

***

### on()

```ts
on(
   action, 
   phase, 
   fn
): () => void;
```

Defined in: [src/engine/input/facade.ts:148](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/facade.ts#L148)

Call `fn` when the action reaches `phase`, for this input's player or the node it reads:
dispatched from `ActionEvents`, in the input phase for local players, and in the fixed step
(before fixedUpdate scripts) for a pawn a network server writes a client's actions onto. From
a behavior, it's unsubscribed when the behavior is disabled; the returned function
unsubscribes sooner.

#### Parameters

##### action

`string`

##### phase

[`ActionEventPhase`](API-Type-ActionEventPhase)

##### fn

(`e`) => `void`

#### Returns

() => `void`

***

### ongoing()

```ts
ongoing(action): boolean;
```

Defined in: [src/engine/input/facade.ts:125](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/facade.ts#L125)

#### Parameters

##### action

`string`

#### Returns

`boolean`

***

### pair()

```ts
pair(device): void;
```

Defined in: [src/engine/input/facade.ts:273](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/facade.ts#L273)

Pair a device node with this player (taking it from any other).

#### Parameters

##### device

[`GameObject`](API-Class-GameObject)

#### Returns

`void`

***

### performed()

```ts
performed(action): boolean;
```

Defined in: [src/engine/input/facade.ts:131](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/facade.ts#L131)

#### Parameters

##### action

`string`

#### Returns

`boolean`

***

### pressed()

```ts
pressed(action): boolean;
```

Defined in: [src/engine/input/facade.ts:116](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/facade.ts#L116)

#### Parameters

##### action

`string`

#### Returns

`boolean`

***

### prompt()

```ts
prompt(action, family?): InputPrompt | null;
```

Defined in: [src/engine/input/facade.ts:165](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/facade.ts#L165)

What performs `action`, named for `family` (default: the family last used). Null if nothing does.

#### Parameters

##### action

`string`

##### family?

[`DeviceFamily`](API-Type-DeviceFamily)

#### Returns

[`InputPrompt`](API-Interface-InputPrompt) \| `null`

***

### rebind()

```ts
rebind(action, options?): Promise<RebindResult>;
```

Defined in: [src/engine/input/facade.ts:174](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/facade.ts#L174)

Bind `action` to the player's next press (see `RebindOptions`): replace a control of its
mapping for the device group, or with `add: true` add a mapping for it.

#### Parameters

##### action

`string`

##### options?

[`RebindOptions`](API-Interface-RebindOptions)

#### Returns

`Promise`\<[`RebindResult`](API-Interface-RebindResult)\>

***

### released()

```ts
released(action): boolean;
```

Defined in: [src/engine/input/facade.ts:119](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/facade.ts#L119)

#### Parameters

##### action

`string`

#### Returns

`boolean`

***

### resetBindings()

```ts
resetBindings(action?): boolean;
```

Defined in: [src/engine/input/facade.ts:205](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/facade.ts#L205)

Drop the player's binding changes: replaced controls, added mappings and removed ones (back to the contexts'
bindings). With `action` (bare or `"set.Id:action"`), only that action's, in every context and for every device
(ADR 0656). False when there was nothing to drop for the action.

#### Parameters

##### action?

`string`

#### Returns

`boolean`

***

### rumble()

```ts
rumble(
   low, 
   high, 
   durationMs
): void;
```

Defined in: [src/engine/input/facade.ts:286](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/facade.ts#L286)

Rumble the player's gamepads: `low` and `high` motor strengths 0..1, for `durationMs`.

#### Parameters

##### low

`number`

##### high

`number`

##### durationMs

`number`

#### Returns

`void`

***

### rumbleTriggers()

```ts
rumbleTriggers(
   left, 
   right, 
   durationMs
): void;
```

Defined in: [src/engine/input/facade.ts:294](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/facade.ts#L294)

Rumble the triggers (DualSense and Xbox impulse triggers; where the device and platform can).

#### Parameters

##### left

`number`

##### right

`number`

##### durationMs

`number`

#### Returns

`void`

***

### saveBindings()

```ts
saveBindings(profile?): Promise<void>;
```

Defined in: [src/engine/input/facade.ts:245](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/facade.ts#L245)

Save the binding changes and accessibility with the game's settings, as
`input.<profile>.json` (default `player<index>`), in profile format 2.

#### Parameters

##### profile?

`string`

#### Returns

`Promise`\<`void`\>

***

### setLight()

```ts
setLight(
   r, 
   g, 
   b
): void;
```

Defined in: [src/engine/input/facade.ts:313](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/facade.ts#L313)

Set the light bar colour (0..255 each; DualSense and DualShock 4, on desktop and through WebHID in Chromium).

#### Parameters

##### r

`number`

##### g

`number`

##### b

`number`

#### Returns

`void`

***

### setSensors()

```ts
setSensors(enabled): void;
```

Defined in: [src/engine/input/facade.ts:321](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/facade.ts#L321)

Turn gyro and accelerometer reports on or off (desktop, and WebHID in Chromium; off by default, they cost battery).

#### Parameters

##### enabled

`boolean`

#### Returns

`void`

***

### setTriggerEffect()

```ts
setTriggerEffect(trigger, effect): void;
```

Defined in: [src/engine/input/facade.ts:305](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/facade.ts#L305)

Set an adaptive trigger effect: resistance, a weapon's click, vibration (DualSense, on
desktop and in Chromium browsers through WebHID). `{ mode: "off" }` frees the trigger.

#### Parameters

##### trigger

`"left"` \| `"right"`

##### effect

[`TriggerEffect`](API-Type-TriggerEffect)

#### Returns

`void`

***

### started()

```ts
started(action): boolean;
```

Defined in: [src/engine/input/facade.ts:122](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/facade.ts#L122)

#### Parameters

##### action

`string`

#### Returns

`boolean`

***

### triggered()

```ts
triggered(action): boolean;
```

Defined in: [src/engine/input/facade.ts:128](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/facade.ts#L128)

#### Parameters

##### action

`string`

#### Returns

`boolean`

***

### unbind()

```ts
unbind(action, options): boolean;
```

Defined in: [src/engine/input/facade.ts:183](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/facade.ts#L183)

Remove the player's mapping of `action` for a device group (the first, by priority, unless
`context` says which): one the player added is deleted, one of the context's own is recorded
in the profile's removals (`resetBindings` brings it back). False when there was none.

#### Parameters

##### action

`string`

##### options

[`UnbindOptions`](API-Interface-UnbindOptions)

#### Returns

`boolean`

***

### unpair()

```ts
unpair(device): void;
```

Defined in: [src/engine/input/facade.ts:280](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/facade.ts#L280)

Unpair a device node from this player.

#### Parameters

##### device

[`GameObject`](API-Class-GameObject)

#### Returns

`void`

***

### value()

```ts
value(action): number;
```

Defined in: [src/engine/input/facade.ts:88](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/facade.ts#L88)

A button's or axis's value; a vector's length. 0 when there's nothing to read.

#### Parameters

##### action

`string`

#### Returns

`number`

***

### vector2()

```ts
vector2(action, out?): Vector2;
```

Defined in: [src/engine/input/facade.ts:96](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/facade.ts#L96)

A `vec2` action's value (+Y up).

#### Parameters

##### action

`string`

##### out?

[`Vector2`](API-Class-Vector2) = `...`

#### Returns

[`Vector2`](API-Class-Vector2)

***

### vector3()

```ts
vector3(action, out?): Vector3;
```

Defined in: [src/engine/input/facade.ts:101](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/input/facade.ts#L101)

#### Parameters

##### action

`string`

##### out?

[`Vector3`](API-Class-Vector3) = `...`

#### Returns

[`Vector3`](API-Class-Vector3)
