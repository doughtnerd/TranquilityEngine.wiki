# Class: UIClassList

Defined in: [src/engine/ui/UIDocument.ts:83](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/UIDocument.ts#L83)

An element's classes: changing them restyles it (and its descendants) this frame.

## Accessors

### length

#### Get Signature

```ts
get length(): number;
```

Defined in: [src/engine/ui/UIDocument.ts:128](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/UIDocument.ts#L128)

##### Returns

`number`

## Methods

### add()

```ts
add(...names): void;
```

Defined in: [src/engine/ui/UIDocument.ts:95](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/UIDocument.ts#L95)

#### Parameters

##### names

...`string`[]

#### Returns

`void`

***

### contains()

```ts
contains(name): boolean;
```

Defined in: [src/engine/ui/UIDocument.ts:91](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/UIDocument.ts#L91)

#### Parameters

##### name

`string`

#### Returns

`boolean`

***

### remove()

```ts
remove(...names): void;
```

Defined in: [src/engine/ui/UIDocument.ts:106](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/UIDocument.ts#L106)

#### Parameters

##### names

...`string`[]

#### Returns

`void`

***

### toggle()

```ts
toggle(name, force?): boolean;
```

Defined in: [src/engine/ui/UIDocument.ts:116](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/UIDocument.ts#L116)

Add or remove a class (`force` true adds, false removes). Returns whether it's there afterwards.

#### Parameters

##### name

`string`

##### force?

`boolean`

#### Returns

`boolean`

***

### toString()

```ts
toString(): string;
```

Defined in: [src/engine/ui/UIDocument.ts:132](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/UIDocument.ts#L132)

#### Returns

`string`

***

### values()

```ts
values(): readonly string[];
```

Defined in: [src/engine/ui/UIDocument.ts:124](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/ui/UIDocument.ts#L124)

#### Returns

readonly `string`[]
