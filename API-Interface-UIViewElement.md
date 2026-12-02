# Interface: UIViewElement

Defined in: [src/engine/ui/host/hostElement.ts:88](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/host/hostElement.ts#L88)

A hosted UI element: a node with one UI component, styled by the cascade.

## Properties

### source

```ts
readonly source: UIHostSource | null;
```

Defined in: [src/engine/ui/host/hostElement.ts:142](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/host/hostElement.ts#L142)

Where it was written, when the renderer knows (dev builds).

***

### synthetic

```ts
readonly synthetic: boolean;
```

Defined in: [src/engine/ui/host/hostElement.ts:144](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/host/hostElement.ts#L144)

Made by the renderer, not written: a button's label from its text.

***

### tag

```ts
readonly tag: string;
```

Defined in: [src/engine/ui/host/hostElement.ts:138](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/host/hostElement.ts#L138)

The tag as written (`div`, `button`), which selectors match.

***

### tree

```ts
readonly tree: UIHostTree;
```

Defined in: [src/engine/ui/host/hostElement.ts:136](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/host/hostElement.ts#L136)

***

### uiTag

```ts
readonly uiTag: UITag;
```

Defined in: [src/engine/ui/host/hostElement.ts:140](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/host/hostElement.ts#L140)

The UI element it is.

## Accessors

### attributes

#### Get Signature

```ts
get attributes(): ReadonlyMap<string, string>;
```

Defined in: [src/engine/ui/host/hostElement.ts:172](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/host/hostElement.ts#L172)

Its attributes as last set (inline `style` included).

##### Returns

`ReadonlyMap`\<`string`, `string`\>

***

### children

#### Get Signature

```ts
get children(): readonly UIHostElement[];
```

Defined in: [src/engine/ui/host/hostElement.ts:159](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/host/hostElement.ts#L159)

##### Returns

readonly `UIHostElement`[]

***

### classes

#### Get Signature

```ts
get classes(): readonly string[];
```

Defined in: [src/engine/ui/host/hostElement.ts:167](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/host/hostElement.ts#L167)

##### Returns

readonly `string`[]

***

### clientHeight

#### Get Signature

```ts
get clientHeight(): number;
```

Defined in: [src/engine/ui/host/hostElement.ts:382](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/host/hostElement.ts#L382)

##### Returns

`number`

***

### clientWidth

#### Get Signature

```ts
get clientWidth(): number;
```

Defined in: [src/engine/ui/host/hostElement.ts:378](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/host/hostElement.ts#L378)

##### Returns

`number`

***

### component

#### Get Signature

```ts
get component(): UIComponentType;
```

Defined in: [src/engine/ui/host/hostElement.ts:151](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/host/hostElement.ts#L151)

##### Returns

`UIComponentType`

***

### id

#### Get Signature

```ts
get id(): string | null;
```

Defined in: [src/engine/ui/host/hostElement.ts:163](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/host/hostElement.ts#L163)

##### Returns

`string` \| `null`

***

### isValid

#### Get Signature

```ts
get isValid(): boolean;
```

Defined in: [src/engine/ui/host/hostElement.ts:176](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/host/hostElement.ts#L176)

##### Returns

`boolean`

***

### node

#### Get Signature

```ts
get node(): GameObject;
```

Defined in: [src/engine/ui/host/hostElement.ts:147](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/host/hostElement.ts#L147)

##### Returns

[`GameObject`](API-Class-GameObject)

***

### parent

#### Get Signature

```ts
get parent(): UIHostElement | null;
```

Defined in: [src/engine/ui/host/hostElement.ts:155](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/host/hostElement.ts#L155)

##### Returns

`UIHostElement` \| `null`

***

### scrollHeight

#### Get Signature

```ts
get scrollHeight(): number;
```

Defined in: [src/engine/ui/host/hostElement.ts:374](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/host/hostElement.ts#L374)

##### Returns

`number`

***

### scrollLeft

#### Get Signature

```ts
get scrollLeft(): number;
```

Defined in: [src/engine/ui/host/hostElement.ts:361](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/host/hostElement.ts#L361)

##### Returns

`number`

#### Set Signature

```ts
set scrollLeft(value): void;
```

Defined in: [src/engine/ui/host/hostElement.ts:365](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/host/hostElement.ts#L365)

##### Parameters

###### value

`number`

##### Returns

`void`

***

### scrollTop

#### Get Signature

```ts
get scrollTop(): number;
```

Defined in: [src/engine/ui/host/hostElement.ts:353](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/host/hostElement.ts#L353)

How far its content is scrolled down and right, in UI pixels (`scrollY`, `scrollX`); set them to scroll.

##### Returns

`number`

#### Set Signature

```ts
set scrollTop(value): void;
```

Defined in: [src/engine/ui/host/hostElement.ts:357](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/host/hostElement.ts#L357)

##### Parameters

###### value

`number`

##### Returns

`void`

***

### scrollWidth

#### Get Signature

```ts
get scrollWidth(): number;
```

Defined in: [src/engine/ui/host/hostElement.ts:370](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/host/hostElement.ts#L370)

Its content's extent and its padding box, from the last layout (UI pixels).

##### Returns

`number`

***

### value

#### Get Signature

```ts
get value(): string | null;
```

Defined in: [src/engine/ui/host/hostElement.ts:197](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/host/hostElement.ts#L197)

Input fields: their text (ADR 0428: any control's value as text, as the DOM's `value`); null for other elements. Setting it isn't a player change (no events).

##### Returns

`string` \| `null`

#### Set Signature

```ts
set value(value): void;
```

Defined in: [src/engine/ui/host/hostElement.ts:201](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/host/hostElement.ts#L201)

##### Parameters

###### value

`string`

##### Returns

`void`

## Methods

### animate()

```ts
animate(
   keyframes, 
   duration, 
   hooks
): UIPlayback;
```

Defined in: [src/engine/ui/host/hostElement.ts:281](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/host/hostElement.ts#L281)

Play keyframes on it (ADR 0423: a Svelte transition's or `animate:`'s, through the renderer's `animate` hook) on the
UI animator (ADR 0422 wave 4: the tween backend, on unscaled time): each keyframe is CSS declarations by property
(camel or kebab case), evenly spaced over `duration` seconds, and the last one's values stay until `stop()`. Values
convert as a stylesheet's do (its variables included); a declaration it can't animate is warned about once and
left out. `hooks.onFrame` runs each frame it plays, `hooks.onEnd` once at its end.

#### Parameters

##### keyframes

readonly `Readonly`\<`Record`\<`string`, `string`\>\>[]

##### duration

`number`

##### hooks

`UIPlayHooks`

#### Returns

`UIPlayback`

***

### as()

```ts
as<T>(type): T;
```

Defined in: [src/engine/ui/host/hostElement.ts:181](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/host/hostElement.ts#L181)

Its component as `type`; throws if it's another kind.

#### Type Parameters

##### T

`T` *extends* `UIComponentType`

#### Parameters

##### type

new (...`args`) => `T`

#### Returns

`T`

***

### blur()

```ts
blur(): void;
```

Defined in: [src/engine/ui/host/hostElement.ts:230](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/host/hostElement.ts#L230)

Take its focus away (`blur` and `focusout` at once, as the DOM's `blur()`).

#### Returns

`void`

***

### bounds()

```ts
bounds(): 
  | {
  height: number;
  width: number;
  x: number;
  y: number;
}
  | null;
```

Defined in: [src/engine/ui/host/hostElement.ts:257](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/host/hostElement.ts#L257)

Where it's drawn, in its canvas's UI pixels: its laid-out box through its own and its ancestors' transforms
(ADR 0422 wave 3), as the axis-aligned rectangle around it, not cut down by clips (as the DOM's
`getBoundingClientRect`). Its box when nothing transforms it; null when it isn't laid out.

#### Returns

  \| \{
  `height`: `number`;
  `width`: `number`;
  `x`: `number`;
  `y`: `number`;
\}
  \| `null`

***

### click()

```ts
click(): void;
```

Defined in: [src/engine/ui/host/hostElement.ts:210](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/host/hostElement.ts#L210)

The DOM's `click()`: a bubbling `click` dispatched now with HTML's activation (a checkbox toggles before its
handlers and back if one prevents it, a submit button submits its form), whose `input`, `change` or `submit` follow
at once. Nothing on a control that isn't interactable.

#### Returns

`void`

***

### computedStyle()

```ts
computedStyle(): Record<string, string>;
```

Defined in: [src/engine/ui/host/hostElement.ts:270](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/host/hostElement.ts#L270)

Its values as CSS text by camel-case property, as the DOM's `getComputedStyle` gives them (ADR 0423: what Svelte's
transitions and `animate:` read through the renderer's `measure` hook): sizes, edges, transforms and origins in
px from the last layout (`layoutNow` first for an up-to-date one), the transform as `translate() rotate() scale()`
(`none` when it has none), colours as `rgba()`. Properties UI elements don't have read as their CSS initial value.

#### Returns

`Record`\<`string`, `string`\>

***

### dispatch()

```ts
dispatch(event): void;
```

Defined in: [src/engine/ui/host/hostElement.ts:346](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/host/hostElement.ts#L346)

Dispatch `event` (whose `element` is this element) now through this element's ancestors in the tree, in capture,
target and bubble phases (ADR 0426); one that bubbles out of the canvas unstopped goes on to `onUIHostBubbleOut`.

#### Parameters

##### event

[`UIViewEvent`](API-Interface-UIViewEvent)

#### Returns

`void`

***

### focus()

```ts
focus(): void;
```

Defined in: [src/engine/ui/host/hostElement.ts:218](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/host/hostElement.ts#L218)

Give it focus (buttons, input fields and ADR 0428's controls; an input field starts typing, as a click does). As the
DOM's `focus()`, the element that had focus gets `blur` and `focusout`, then this one `focus` and `focusin`, at once.

#### Returns

`void`

***

### getContext()

```ts
getContext(type): UICanvasContext2D | null;
```

Defined in: [src/engine/ui/host/hostElement.ts:238](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/host/hostElement.ts#L238)

ADR 0667: a `<canvas>`'s 2D context, as the DOM's `getContext("2d")`; null for other elements and other kinds.

#### Parameters

##### type

`"2d"`

#### Returns

[`UICanvasContext2D`](API-Interface-UICanvasContext2D) \| `null`

***

### off()

```ts
off(
   type, 
   listener, 
   options?
): void;
```

Defined in: [src/engine/ui/host/hostElement.ts:338](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/host/hostElement.ts#L338)

#### Parameters

##### type

`UIHostEventType`

##### listener

`UIHostListener`

##### options?

  \| `boolean`
  \| \{
  `capture?`: `boolean`;
\}

#### Returns

`void`

***

### on()

```ts
on(
   type, 
   listener, 
   options?
): void;
```

Defined in: [src/engine/ui/host/hostElement.ts:331](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/host/hostElement.ts#L331)

Listen to a UI event (`click`, `input`, `change`, `submit`, `focus`, `blur`, `pointerenter`, `pointerleave`, and
ADR 0426's pointer, key, focus and drag events, ADR 0427's `scroll`/`scrollend`), or to stylesheet animation (ADR
0422 wave 4: `transitionend`, `animationstart`, `animationiteration`, `animationend`, the frame after they
happened). `capture` hears it on the way down to its target; `once` removes the listener once it ran.

#### Parameters

##### type

`UIHostEventType`

##### listener

`UIHostListener`

##### options?

  \| `boolean`
  \| \{
  `capture?`: `boolean`;
  `once?`: `boolean`;
\}

#### Returns

`void`

***

### query()

```ts
query(selector): UIHostElement | null;
```

Defined in: [src/engine/ui/host/hostElement.ts:187](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/host/hostElement.ts#L187)

The first element inside this one a selector matches, or null.

#### Parameters

##### selector

`string`

#### Returns

`UIHostElement` \| `null`

***

### queryAll()

```ts
queryAll(selector): UIHostElement[];
```

Defined in: [src/engine/ui/host/hostElement.ts:192](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/host/hostElement.ts#L192)

Every element inside this one a selector matches, in tree order.

#### Parameters

##### selector

`string`

#### Returns

`UIHostElement`[]

***

### rect()

```ts
rect(): 
  | {
  height: number;
  width: number;
  x: number;
  y: number;
}
  | null;
```

Defined in: [src/engine/ui/host/hostElement.ts:243](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/host/hostElement.ts#L243)

Its box in its canvas's UI pixels from the UI core's last layout, or null when it isn't laid out (a headless World).

#### Returns

  \| \{
  `height`: `number`;
  `width`: `number`;
  `x`: `number`;
  `y`: `number`;
\}
  \| `null`

***

### scrollBy()

```ts
scrollBy(...args): void;
```

Defined in: [src/engine/ui/host/hostElement.ts:392](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/host/hostElement.ts#L392)

Scroll its content by `dx`, `dy` (or `{ left, top, behavior }`).

#### Parameters

##### args

...`UIScrollToArgs`

#### Returns

`void`

***

### scrollIntoView()

```ts
scrollIntoView(options?): void;
```

Defined in: [src/engine/ui/host/hostElement.ts:397](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/host/hostElement.ts#L397)

Scroll its scrolling ancestors so it shows (`block`, `inline`: `start`, `center`, `end`, `nearest`).

#### Parameters

##### options?

`boolean` \| `UIScrollIntoViewOptions`

#### Returns

`void`

***

### scrollTo()

```ts
scrollTo(...args): void;
```

Defined in: [src/engine/ui/host/hostElement.ts:387](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/host/hostElement.ts#L387)

Scroll its content to `x`, `y` (or `{ left, top, behavior }`).

#### Parameters

##### args

...`UIScrollToArgs`

#### Returns

`void`

***

### toString()

```ts
toString(): string;
```

Defined in: [src/engine/ui/host/hostElement.ts:401](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/host/hostElement.ts#L401)

#### Returns

`string`
