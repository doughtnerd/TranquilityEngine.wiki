# Interface: UIViewElement

Defined in: [src/engine/ui/host/UIHost.ts:302](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/host/UIHost.ts#L302)

A hosted UI element: a node with one UI component, styled by the cascade.

## Properties

### source

```ts
readonly source: UIHostSource | null;
```

Defined in: [src/engine/ui/host/UIHost.ts:355](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/host/UIHost.ts#L355)

Where it was written, when the renderer knows (dev builds).

***

### synthetic

```ts
readonly synthetic: boolean;
```

Defined in: [src/engine/ui/host/UIHost.ts:357](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/host/UIHost.ts#L357)

Made by the renderer, not written: a button's label from its text.

***

### tag

```ts
readonly tag: string;
```

Defined in: [src/engine/ui/host/UIHost.ts:351](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/host/UIHost.ts#L351)

The tag as written (`div`, `button`), which selectors match.

***

### tree

```ts
readonly tree: UIHostTree;
```

Defined in: [src/engine/ui/host/UIHost.ts:349](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/host/UIHost.ts#L349)

***

### uiTag

```ts
readonly uiTag: UITag;
```

Defined in: [src/engine/ui/host/UIHost.ts:353](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/host/UIHost.ts#L353)

The UI element it is.

## Accessors

### attributes

#### Get Signature

```ts
get attributes(): ReadonlyMap<string, string>;
```

Defined in: [src/engine/ui/host/UIHost.ts:385](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/host/UIHost.ts#L385)

Its attributes as last set (inline `style` included).

##### Returns

`ReadonlyMap`\<`string`, `string`\>

***

### children

#### Get Signature

```ts
get children(): readonly UIHostElement[];
```

Defined in: [src/engine/ui/host/UIHost.ts:372](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/host/UIHost.ts#L372)

##### Returns

readonly `UIHostElement`[]

***

### classes

#### Get Signature

```ts
get classes(): readonly string[];
```

Defined in: [src/engine/ui/host/UIHost.ts:380](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/host/UIHost.ts#L380)

##### Returns

readonly `string`[]

***

### clientHeight

#### Get Signature

```ts
get clientHeight(): number;
```

Defined in: [src/engine/ui/host/UIHost.ts:683](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/host/UIHost.ts#L683)

##### Returns

`number`

***

### clientWidth

#### Get Signature

```ts
get clientWidth(): number;
```

Defined in: [src/engine/ui/host/UIHost.ts:679](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/host/UIHost.ts#L679)

##### Returns

`number`

***

### component

#### Get Signature

```ts
get component(): UIComponentType;
```

Defined in: [src/engine/ui/host/UIHost.ts:364](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/host/UIHost.ts#L364)

##### Returns

`UIComponentType`

***

### id

#### Get Signature

```ts
get id(): string | null;
```

Defined in: [src/engine/ui/host/UIHost.ts:376](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/host/UIHost.ts#L376)

##### Returns

`string` \| `null`

***

### isValid

#### Get Signature

```ts
get isValid(): boolean;
```

Defined in: [src/engine/ui/host/UIHost.ts:389](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/host/UIHost.ts#L389)

##### Returns

`boolean`

***

### node

#### Get Signature

```ts
get node(): GameObject;
```

Defined in: [src/engine/ui/host/UIHost.ts:360](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/host/UIHost.ts#L360)

##### Returns

[`GameObject`](API-Class-GameObject)

***

### parent

#### Get Signature

```ts
get parent(): UIHostElement | null;
```

Defined in: [src/engine/ui/host/UIHost.ts:368](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/host/UIHost.ts#L368)

##### Returns

`UIHostElement` \| `null`

***

### scrollHeight

#### Get Signature

```ts
get scrollHeight(): number;
```

Defined in: [src/engine/ui/host/UIHost.ts:675](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/host/UIHost.ts#L675)

##### Returns

`number`

***

### scrollLeft

#### Get Signature

```ts
get scrollLeft(): number;
```

Defined in: [src/engine/ui/host/UIHost.ts:662](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/host/UIHost.ts#L662)

##### Returns

`number`

#### Set Signature

```ts
set scrollLeft(value): void;
```

Defined in: [src/engine/ui/host/UIHost.ts:666](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/host/UIHost.ts#L666)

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

Defined in: [src/engine/ui/host/UIHost.ts:654](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/host/UIHost.ts#L654)

How far its content is scrolled down and right, in UI pixels (`scrollY`, `scrollX`); set them to scroll.

##### Returns

`number`

#### Set Signature

```ts
set scrollTop(value): void;
```

Defined in: [src/engine/ui/host/UIHost.ts:658](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/host/UIHost.ts#L658)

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

Defined in: [src/engine/ui/host/UIHost.ts:671](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/host/UIHost.ts#L671)

Its content's extent and its padding box, from the last layout (UI pixels).

##### Returns

`number`

***

### value

#### Get Signature

```ts
get value(): string | null;
```

Defined in: [src/engine/ui/host/UIHost.ts:410](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/host/UIHost.ts#L410)

Input fields: their text (ADR 0428: any control's value as text, as the DOM's `value`); null for other elements. Setting it isn't a player change (no events).

##### Returns

`string` \| `null`

#### Set Signature

```ts
set value(value): void;
```

Defined in: [src/engine/ui/host/UIHost.ts:414](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/host/UIHost.ts#L414)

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

Defined in: [src/engine/ui/host/UIHost.ts:565](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/host/UIHost.ts#L565)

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

Defined in: [src/engine/ui/host/UIHost.ts:394](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/host/UIHost.ts#L394)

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

Defined in: [src/engine/ui/host/UIHost.ts:443](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/host/UIHost.ts#L443)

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

Defined in: [src/engine/ui/host/UIHost.ts:467](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/host/UIHost.ts#L467)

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

Defined in: [src/engine/ui/host/UIHost.ts:423](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/host/UIHost.ts#L423)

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

Defined in: [src/engine/ui/host/UIHost.ts:481](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/host/UIHost.ts#L481)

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

Defined in: [src/engine/ui/host/UIHost.ts:634](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/host/UIHost.ts#L634)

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

Defined in: [src/engine/ui/host/UIHost.ts:431](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/host/UIHost.ts#L431)

Give it focus (buttons, input fields and ADR 0428's controls; an input field starts typing, as a click does). As the
DOM's `focus()`, the element that had focus gets `blur` and `focusout`, then this one `focus` and `focusin`, at once.

#### Returns

`void`

***

### off()

```ts
off(
   type, 
   listener, 
   options?
): void;
```

Defined in: [src/engine/ui/host/UIHost.ts:626](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/host/UIHost.ts#L626)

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

Defined in: [src/engine/ui/host/UIHost.ts:619](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/host/UIHost.ts#L619)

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

Defined in: [src/engine/ui/host/UIHost.ts:400](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/host/UIHost.ts#L400)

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

Defined in: [src/engine/ui/host/UIHost.ts:405](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/host/UIHost.ts#L405)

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

Defined in: [src/engine/ui/host/UIHost.ts:451](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/host/UIHost.ts#L451)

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

Defined in: [src/engine/ui/host/UIHost.ts:693](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/host/UIHost.ts#L693)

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

Defined in: [src/engine/ui/host/UIHost.ts:698](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/host/UIHost.ts#L698)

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

Defined in: [src/engine/ui/host/UIHost.ts:688](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/host/UIHost.ts#L688)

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

Defined in: [src/engine/ui/host/UIHost.ts:702](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/host/UIHost.ts#L702)

#### Returns

`string`
