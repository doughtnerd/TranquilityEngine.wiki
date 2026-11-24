# Class: UIDocumentElement

Defined in: [src/engine/ui/UIDocument.ts:174](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/UIDocument.ts#L174)

An element of a UI document: its node and component, its classes, queries inside it, handlers, and
its polled state. Get one with `ui.query(selector)`.

## Properties

### classList

```ts
readonly classList: UIClassList;
```

Defined in: [src/engine/ui/UIDocument.ts:175](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/UIDocument.ts#L175)

***

### document

```ts
readonly document: UIDocument;
```

Defined in: [src/engine/ui/UIDocument.ts:194](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/UIDocument.ts#L194)

## Accessors

### canceled

#### Get Signature

```ts
get canceled(): boolean;
```

Defined in: [src/engine/ui/UIDocument.ts:310](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/UIDocument.ts#L310)

The document's root: true for the frame the player pressed `cancel` with focus on its canvas.

##### Returns

`boolean`

***

### changed

#### Get Signature

```ts
get changed(): boolean;
```

Defined in: [src/engine/ui/UIDocument.ts:295](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/UIDocument.ts#L295)

Input fields: true for the frame the player changed its value.

##### Returns

`boolean`

***

### children

#### Get Signature

```ts
get children(): readonly UIDocumentElement[];
```

Defined in: [src/engine/ui/UIDocument.ts:222](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/UIDocument.ts#L222)

Child elements, in order (list rows included).

##### Returns

readonly `UIDocumentElement`[]

***

### clicked

#### Get Signature

```ts
get clicked(): boolean;
```

Defined in: [src/engine/ui/UIDocument.ts:280](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/UIDocument.ts#L280)

Buttons: true for the frame a click finished on it.

##### Returns

`boolean`

***

### component

#### Get Signature

```ts
get component(): UIComponentType;
```

Defined in: [src/engine/ui/UIDocument.ts:204](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/UIDocument.ts#L204)

Its UI component. `as(Type)` gives it typed.

##### Returns

`UIComponentType`

***

### focused

#### Get Signature

```ts
get focused(): boolean;
```

Defined in: [src/engine/ui/UIDocument.ts:305](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/UIDocument.ts#L305)

Buttons and input fields: true while it has focus.

##### Returns

`boolean`

***

### hovered

#### Get Signature

```ts
get hovered(): boolean;
```

Defined in: [src/engine/ui/UIDocument.ts:290](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/UIDocument.ts#L290)

Buttons: true while the pointer is over it.

##### Returns

`boolean`

***

### id

#### Get Signature

```ts
get id(): string | null;
```

Defined in: [src/engine/ui/UIDocument.ts:213](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/UIDocument.ts#L213)

##### Returns

`string` \| `null`

***

### isValid

#### Get Signature

```ts
get isValid(): boolean;
```

Defined in: [src/engine/ui/UIDocument.ts:233](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/UIDocument.ts#L233)

False once the element was removed (its row dropped, or the document rebuilt without it).

##### Returns

`boolean`

***

### item

#### Get Signature

```ts
get item(): unknown;
```

Defined in: [src/engine/ui/UIDocument.ts:227](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/UIDocument.ts#L227)

The list item of the row it's in (`list()`), or undefined outside rows.

##### Returns

`unknown`

***

### node

#### Get Signature

```ts
get node(): GameObject;
```

Defined in: [src/engine/ui/UIDocument.ts:199](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/UIDocument.ts#L199)

Its node (a child of the document's node, or of another element's).

##### Returns

[`GameObject`](API-Class-GameObject)

***

### parent

#### Get Signature

```ts
get parent(): UIDocumentElement | null;
```

Defined in: [src/engine/ui/UIDocument.ts:217](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/UIDocument.ts#L217)

##### Returns

`UIDocumentElement` \| `null`

***

### pressed

#### Get Signature

```ts
get pressed(): boolean;
```

Defined in: [src/engine/ui/UIDocument.ts:285](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/UIDocument.ts#L285)

Buttons: true from the press on it until release.

##### Returns

`boolean`

***

### submitted

#### Get Signature

```ts
get submitted(): boolean;
```

Defined in: [src/engine/ui/UIDocument.ts:300](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/UIDocument.ts#L300)

Input fields: true for the frame Enter was pressed in it.

##### Returns

`boolean`

***

### tag

#### Get Signature

```ts
get tag(): UITag;
```

Defined in: [src/engine/ui/UIDocument.ts:209](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/UIDocument.ts#L209)

The element name in the markup (`Button`).

##### Returns

[`UITag`](API-Type-UITag)

***

### value

#### Get Signature

```ts
get value(): string | null;
```

Defined in: [src/engine/ui/UIDocument.ts:315](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/UIDocument.ts#L315)

Input fields: the text in it; null for other elements. Setting it doesn't count as a change.

##### Returns

`string` \| `null`

#### Set Signature

```ts
set value(value): void;
```

Defined in: [src/engine/ui/UIDocument.ts:319](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/UIDocument.ts#L319)

##### Parameters

###### value

`string`

##### Returns

`void`

## Methods

### as()

```ts
as<T>(type): T;
```

Defined in: [src/engine/ui/UIDocument.ts:238](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/UIDocument.ts#L238)

Its component as `type`: `element.as(UIButton).interactable = false`. Throws if it's another kind.

#### Type Parameters

##### T

`T` *extends* `UIComponentType`

#### Parameters

##### type

new (...`args`) => `T`

#### Returns

`T`

***

### off()

```ts
off(type, handler?): this;
```

Defined in: [src/engine/ui/UIDocument.ts:269](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/UIDocument.ts#L269)

Remove a handler, or every handler of `type` when none is given.

#### Parameters

##### type

[`UIEventType`](API-Type-UIEventType)

##### handler?

[`UIEventHandler`](API-Type-UIEventHandler)

#### Returns

`this`

***

### on()

```ts
on(type, handler): this;
```

Defined in: [src/engine/ui/UIDocument.ts:261](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/UIDocument.ts#L261)

Call `handler` when the element is clicked (buttons, by the pointer or `submit`), its value changes
or Enter is pressed in it (input fields), the pointer moves onto it (`hover`, buttons), it gets or
loses focus from the player (`focus`, `blur`: buttons and input fields), or, on the document's
root, the player presses `cancel` (Escape, the east button) with focus on its canvas. Handlers run
once per frame, right after UI input routing and before behaviors' `update`, exactly when the
matching polled state is true. They're dropped with the element.

#### Parameters

##### type

[`UIEventType`](API-Type-UIEventType)

##### handler

[`UIEventHandler`](API-Type-UIEventHandler)

#### Returns

`this`

***

### query()

```ts
query(selector): UIDocumentElement | null;
```

Defined in: [src/engine/ui/UIDocument.ts:244](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/UIDocument.ts#L244)

The first element inside this one (not itself) a selector matches, or null.

#### Parameters

##### selector

`string`

#### Returns

`UIDocumentElement` \| `null`

***

### queryAll()

```ts
queryAll(selector): UIDocumentElement[];
```

Defined in: [src/engine/ui/UIDocument.ts:249](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/UIDocument.ts#L249)

Every element inside this one (not itself) a selector matches, in document order.

#### Parameters

##### selector

`string`

#### Returns

`UIDocumentElement`[]

***

### toString()

```ts
toString(): string;
```

Defined in: [src/engine/ui/UIDocument.ts:324](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/UIDocument.ts#L324)

#### Returns

`string`
