# Interface: UIViewEvent

Defined in: [src/engine/ui/host/hostEvents.ts:28](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/host/hostEvents.ts#L28)

A UI event on a hosted element (ADR 0423): what an `onclick`, `oninput`… handler gets. ADR 0426: the DOM's
propagation and cancellation members and pointer, wheel and keyboard fields (`UIEventBase`).

## Extends

- `UIEventBase`

## Properties

### altKey

```ts
readonly altKey: boolean;
```

Defined in: [src/engine/ui/events.ts:209](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/events.ts#L209)

#### Inherited from

`UIEventBase.altKey`

***

### animationName

```ts
readonly animationName: string;
```

Defined in: [src/engine/ui/host/hostEvents.ts:39](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/host/hostEvents.ts#L39)

Animation events: the animation's name; "" otherwise.

***

### AT\_TARGET

```ts
readonly AT_TARGET: 2 = 2;
```

Defined in: [src/engine/ui/events.ts:175](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/events.ts#L175)

#### Inherited from

`UIEventBase.AT_TARGET`

***

### bubbles

```ts
readonly bubbles: boolean;
```

Defined in: [src/engine/ui/events.ts:178](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/events.ts#L178)

#### Inherited from

`UIEventBase.bubbles`

***

### BUBBLING\_PHASE

```ts
readonly BUBBLING_PHASE: 3 = 3;
```

Defined in: [src/engine/ui/events.ts:176](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/events.ts#L176)

#### Inherited from

`UIEventBase.BUBBLING_PHASE`

***

### button

```ts
readonly button: number;
```

Defined in: [src/engine/ui/events.ts:192](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/events.ts#L192)

#### Inherited from

`UIEventBase.button`

***

### buttons

```ts
readonly buttons: number;
```

Defined in: [src/engine/ui/events.ts:193](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/events.ts#L193)

#### Inherited from

`UIEventBase.buttons`

***

### cancelable

```ts
readonly cancelable: boolean;
```

Defined in: [src/engine/ui/events.ts:179](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/events.ts#L179)

#### Inherited from

`UIEventBase.cancelable`

***

### canvasX

```ts
readonly canvasX: number;
```

Defined in: [src/engine/ui/events.ts:186](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/events.ts#L186)

#### Inherited from

`UIEventBase.canvasX`

***

### canvasY

```ts
readonly canvasY: number;
```

Defined in: [src/engine/ui/events.ts:187](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/events.ts#L187)

#### Inherited from

`UIEventBase.canvasY`

***

### CAPTURING\_PHASE

```ts
readonly CAPTURING_PHASE: 1 = 1;
```

Defined in: [src/engine/ui/events.ts:174](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/events.ts#L174)

#### Inherited from

`UIEventBase.CAPTURING_PHASE`

***

### clientX

```ts
readonly clientX: number;
```

Defined in: [src/engine/ui/events.ts:188](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/events.ts#L188)

#### Inherited from

`UIEventBase.clientX`

***

### clientY

```ts
readonly clientY: number;
```

Defined in: [src/engine/ui/events.ts:189](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/events.ts#L189)

#### Inherited from

`UIEventBase.clientY`

***

### code

```ts
readonly code: string;
```

Defined in: [src/engine/ui/events.ts:203](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/events.ts#L203)

#### Inherited from

`UIEventBase.code`

***

### composed

```ts
readonly composed: false = false;
```

Defined in: [src/engine/ui/events.ts:184](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/events.ts#L184)

#### Inherited from

`UIEventBase.composed`

***

### ctrlKey

```ts
readonly ctrlKey: boolean;
```

Defined in: [src/engine/ui/events.ts:208](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/events.ts#L208)

#### Inherited from

`UIEventBase.ctrlKey`

***

### currentTarget

```ts
currentTarget: unknown;
```

Defined in: [src/engine/ui/host/hostEvents.ts:31](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/host/hostEvents.ts#L31)

What the handler is listening on; a renderer sets it to its own node (as the DOM's `currentTarget`).

***

### dataTransfer

```ts
readonly dataTransfer: UIDataTransfer | null;
```

Defined in: [src/engine/ui/events.ts:211](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/events.ts#L211)

#### Inherited from

`UIEventBase.dataTransfer`

***

### deltaMode

```ts
readonly deltaMode: number;
```

Defined in: [src/engine/ui/events.ts:201](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/events.ts#L201)

#### Inherited from

`UIEventBase.deltaMode`

***

### deltaX

```ts
readonly deltaX: number;
```

Defined in: [src/engine/ui/events.ts:198](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/events.ts#L198)

#### Inherited from

`UIEventBase.deltaX`

***

### deltaY

```ts
readonly deltaY: number;
```

Defined in: [src/engine/ui/events.ts:199](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/events.ts#L199)

#### Inherited from

`UIEventBase.deltaY`

***

### deltaZ

```ts
readonly deltaZ: 0 = 0;
```

Defined in: [src/engine/ui/events.ts:200](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/events.ts#L200)

#### Inherited from

`UIEventBase.deltaZ`

***

### detail

```ts
readonly detail: number;
```

Defined in: [src/engine/ui/events.ts:197](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/events.ts#L197)

#### Inherited from

`UIEventBase.detail`

***

### elapsedTime

```ts
readonly elapsedTime: number;
```

Defined in: [src/engine/ui/host/hostEvents.ts:41](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/host/hostEvents.ts#L41)

Transition and animation events: seconds it had run, its delay not counted; 0 otherwise.

***

### element

```ts
readonly element: UIViewElement;
```

Defined in: [src/engine/ui/host/hostEvents.ts:46](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/host/hostEvents.ts#L46)

The hosted element the event happened on.

***

### eventPhase

```ts
eventPhase: number = 0;
```

Defined in: [src/engine/ui/events.ts:181](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/events.ts#L181)

1 capturing (an ancestor, root first), 2 at the target, 3 bubbling (an ancestor, nearest first); 0 outside dispatch.

#### Inherited from

`UIEventBase.eventPhase`

***

### height

```ts
readonly height: 1 = 1;
```

Defined in: [src/engine/ui/events.ts:213](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/events.ts#L213)

#### Inherited from

`UIEventBase.height`

***

### isComposing

```ts
readonly isComposing: false = false;
```

Defined in: [src/engine/ui/events.ts:205](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/events.ts#L205)

#### Inherited from

`UIEventBase.isComposing`

***

### isPrimary

```ts
readonly isPrimary: boolean;
```

Defined in: [src/engine/ui/events.ts:196](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/events.ts#L196)

#### Inherited from

`UIEventBase.isPrimary`

***

### isTrusted

```ts
readonly isTrusted: true = true;
```

Defined in: [src/engine/ui/events.ts:183](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/events.ts#L183)

#### Inherited from

`UIEventBase.isTrusted`

***

### key

```ts
readonly key: string;
```

Defined in: [src/engine/ui/events.ts:202](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/events.ts#L202)

#### Inherited from

`UIEventBase.key`

***

### location

```ts
readonly location: 0 = 0;
```

Defined in: [src/engine/ui/events.ts:206](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/events.ts#L206)

#### Inherited from

`UIEventBase.location`

***

### metaKey

```ts
readonly metaKey: boolean;
```

Defined in: [src/engine/ui/events.ts:210](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/events.ts#L210)

#### Inherited from

`UIEventBase.metaKey`

***

### NONE

```ts
readonly NONE: 0 = 0;
```

Defined in: [src/engine/ui/events.ts:173](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/events.ts#L173)

#### Inherited from

`UIEventBase.NONE`

***

### offsetX

```ts
readonly offsetX: number;
```

Defined in: [src/engine/ui/events.ts:190](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/events.ts#L190)

#### Inherited from

`UIEventBase.offsetX`

***

### offsetY

```ts
readonly offsetY: number;
```

Defined in: [src/engine/ui/events.ts:191](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/events.ts#L191)

#### Inherited from

`UIEventBase.offsetY`

***

### pointerId

```ts
readonly pointerId: number;
```

Defined in: [src/engine/ui/events.ts:195](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/events.ts#L195)

#### Inherited from

`UIEventBase.pointerId`

***

### pointerType

```ts
readonly pointerType: string;
```

Defined in: [src/engine/ui/events.ts:194](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/events.ts#L194)

#### Inherited from

`UIEventBase.pointerType`

***

### pressure

```ts
readonly pressure: number;
```

Defined in: [src/engine/ui/events.ts:214](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/events.ts#L214)

#### Inherited from

`UIEventBase.pressure`

***

### propertyName

```ts
readonly propertyName: string;
```

Defined in: [src/engine/ui/host/hostEvents.ts:37](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/host/hostEvents.ts#L37)

`transitionend` (ADR 0422 wave 4): the property whose transition finished (kebab-case); "" otherwise.

***

### relatedTarget

```ts
relatedTarget: unknown;
```

Defined in: [src/engine/ui/host/hostEvents.ts:35](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/host/hostEvents.ts#L35)

The other element of pointer over/out/enter/leave, focus changes and drag enter/leave: a hosted element (a renderer sets its node), or null.

***

### repeat

```ts
readonly repeat: boolean;
```

Defined in: [src/engine/ui/events.ts:204](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/events.ts#L204)

#### Inherited from

`UIEventBase.repeat`

***

### shiftKey

```ts
readonly shiftKey: boolean;
```

Defined in: [src/engine/ui/events.ts:207](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/events.ts#L207)

#### Inherited from

`UIEventBase.shiftKey`

***

### target

```ts
target: unknown;
```

Defined in: [src/engine/ui/host/hostEvents.ts:33](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/host/hostEvents.ts#L33)

The element the event happened on; a renderer sets it to its own node (as the DOM's `target`).

***

### timeStamp

```ts
readonly timeStamp: number;
```

Defined in: [src/engine/ui/events.ts:182](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/events.ts#L182)

#### Inherited from

`UIEventBase.timeStamp`

***

### type

```ts
readonly type: UIHostEventType;
```

Defined in: [src/engine/ui/host/hostEvents.ts:29](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/host/hostEvents.ts#L29)

#### Overrides

`UIEventBase.type`

***

### width

```ts
readonly width: 1 = 1;
```

Defined in: [src/engine/ui/events.ts:212](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/events.ts#L212)

#### Inherited from

`UIEventBase.width`

## Accessors

### cancelBubble

#### Get Signature

```ts
get cancelBubble(): boolean;
```

Defined in: [src/engine/ui/events.ts:313](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/events.ts#L313)

The DOM's legacy name for `stopPropagation`.

##### Returns

`boolean`

#### Set Signature

```ts
set cancelBubble(v): void;
```

Defined in: [src/engine/ui/events.ts:316](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/events.ts#L316)

##### Parameters

###### v

`boolean`

##### Returns

`void`

#### Inherited from

`UIEventBase.cancelBubble`

***

### defaultPrevented

#### Get Signature

```ts
get defaultPrevented(): boolean;
```

Defined in: [src/engine/ui/events.ts:285](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/events.ts#L285)

##### Returns

`boolean`

#### Inherited from

`UIEventBase.defaultPrevented`

***

### movementX

#### Get Signature

```ts
get movementX(): number;
```

Defined in: [src/engine/ui/events.ts:278](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/events.ts#L278)

##### Returns

`number`

#### Inherited from

`UIEventBase.movementX`

***

### movementY

#### Get Signature

```ts
get movementY(): number;
```

Defined in: [src/engine/ui/events.ts:281](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/events.ts#L281)

##### Returns

`number`

#### Inherited from

`UIEventBase.movementY`

***

### pageX

#### Get Signature

```ts
get pageX(): number;
```

Defined in: [src/engine/ui/events.ts:266](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/events.ts#L266)

##### Returns

`number`

#### Inherited from

`UIEventBase.pageX`

***

### pageY

#### Get Signature

```ts
get pageY(): number;
```

Defined in: [src/engine/ui/events.ts:269](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/events.ts#L269)

##### Returns

`number`

#### Inherited from

`UIEventBase.pageY`

***

### returnValue

#### Get Signature

```ts
get returnValue(): boolean;
```

Defined in: [src/engine/ui/events.ts:290](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/events.ts#L290)

The DOM's legacy name: false once `preventDefault` was called.

##### Returns

`boolean`

#### Inherited from

`UIEventBase.returnValue`

***

### screenX

#### Get Signature

```ts
get screenX(): number;
```

Defined in: [src/engine/ui/events.ts:272](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/events.ts#L272)

##### Returns

`number`

#### Inherited from

`UIEventBase.screenX`

***

### screenY

#### Get Signature

```ts
get screenY(): number;
```

Defined in: [src/engine/ui/events.ts:275](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/events.ts#L275)

##### Returns

`number`

#### Inherited from

`UIEventBase.screenY`

***

### value

#### Get Signature

```ts
get value(): string | null;
```

Defined in: [src/engine/ui/host/hostEvents.ts:64](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/host/hostEvents.ts#L64)

An input field's text (null for other elements).

##### Returns

`string` \| `null`

***

### x

#### Get Signature

```ts
get x(): number;
```

Defined in: [src/engine/ui/events.ts:260](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/events.ts#L260)

The DOM's names for the position: the target canvas's UI pixels.

##### Returns

`number`

#### Inherited from

`UIEventBase.x`

***

### y

#### Get Signature

```ts
get y(): number;
```

Defined in: [src/engine/ui/events.ts:263](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/events.ts#L263)

##### Returns

`number`

#### Inherited from

`UIEventBase.y`

## Methods

### getModifierState()

```ts
getModifierState(key): boolean;
```

Defined in: [src/engine/ui/events.ts:331](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/events.ts#L331)

The modifier's state (`Shift`, `Control`, `Alt`, `Meta`), as `KeyboardEvent.getModifierState`.

#### Parameters

##### key

`string`

#### Returns

`boolean`

#### Inherited from

`UIEventBase.getModifierState`

***

### preventDefault()

```ts
preventDefault(): void;
```

Defined in: [src/engine/ui/events.ts:295](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/events.ts#L295)

Cancels the engine's default action (focus on press, scrolling, a drag, submit on Enter: ADR 0426), when the event is cancelable.

#### Returns

`void`

#### Inherited from

`UIEventBase.preventDefault`

***

### stopImmediatePropagation()

```ts
stopImmediatePropagation(): void;
```

Defined in: [src/engine/ui/events.ts:307](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/events.ts#L307)

No further listener hears the event, on this element or another.

#### Returns

`void`

#### Inherited from

`UIEventBase.stopImmediatePropagation`

***

### stopPropagation()

```ts
stopPropagation(): void;
```

Defined in: [src/engine/ui/events.ts:302](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/events.ts#L302)

No further element hears the event (the rest of the current element's listeners still do).

#### Returns

`void`

#### Inherited from

`UIEventBase.stopPropagation`
