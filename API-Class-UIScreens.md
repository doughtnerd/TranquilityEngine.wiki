# Class: UIScreens

Defined in: [src/plugins/ui/runtime/uiScreens.ts:242](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/uiScreens.ts#L242)

Screens (ADR 0668): `UIView`s with a `route`, shown as a stack per World. The top screen draws above the others and has
focus; the UI `cancel` action (Escape, the east button) on it takes it off (its `cancelPops`). The statics act on
the current World (a script's, while it runs); `UIScreens.of(world)` on any.

## Constructors

### Constructor

```ts
new UIScreens(): UIScreens;
```

#### Returns

`UIScreens`

## Accessors

### current

#### Get Signature

```ts
get static current(): UIScreenEntry | null;
```

Defined in: [src/plugins/ui/runtime/uiScreens.ts:278](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/uiScreens.ts#L278)

##### Returns

[`UIScreenEntry`](API-Interface-UIScreenEntry) \| `null`

***

### stack

#### Get Signature

```ts
get static stack(): readonly UIScreenEntry[];
```

Defined in: [src/plugins/ui/runtime/uiScreens.ts:282](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/uiScreens.ts#L282)

##### Returns

readonly [`UIScreenEntry`](API-Interface-UIScreenEntry)[]

## Methods

### back()

```ts
static back(): boolean;
```

Defined in: [src/plugins/ui/runtime/uiScreens.ts:258](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/uiScreens.ts#L258)

#### Returns

`boolean`

***

### clear()

```ts
static clear(name?, params?): boolean;
```

Defined in: [src/plugins/ui/runtime/uiScreens.ts:266](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/uiScreens.ts#L266)

#### Parameters

##### name?

`string`

##### params?

`Record`\<`string`, `string`\>

#### Returns

`boolean`

***

### go()

```ts
static go(path): boolean;
```

Defined in: [src/plugins/ui/runtime/uiScreens.ts:270](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/uiScreens.ts#L270)

#### Parameters

##### path

`string`

#### Returns

`boolean`

***

### of()

```ts
static of(world): UIScreenStack;
```

Defined in: [src/plugins/ui/runtime/uiScreens.ts:244](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/uiScreens.ts#L244)

The screens of `world` (a script's `this.world`).

#### Parameters

##### world

[`WorldHandle`](API-Interface-WorldHandle)

#### Returns

[`UIScreenStack`](API-Interface-UIScreenStack)

***

### pathOf()

```ts
static pathOf(name, params?): string;
```

Defined in: [src/plugins/ui/runtime/uiScreens.ts:274](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/uiScreens.ts#L274)

#### Parameters

##### name

`string`

##### params?

`Record`\<`string`, `string`\>

#### Returns

`string`

***

### pop()

```ts
static pop(): boolean;
```

Defined in: [src/plugins/ui/runtime/uiScreens.ts:254](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/uiScreens.ts#L254)

#### Returns

`boolean`

***

### push()

```ts
static push(name, params?): boolean;
```

Defined in: [src/plugins/ui/runtime/uiScreens.ts:250](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/uiScreens.ts#L250)

#### Parameters

##### name

`string`

##### params?

`Record`\<`string`, `string`\>

#### Returns

`boolean`

***

### replace()

```ts
static replace(name, params?): boolean;
```

Defined in: [src/plugins/ui/runtime/uiScreens.ts:262](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/uiScreens.ts#L262)

#### Parameters

##### name

`string`

##### params?

`Record`\<`string`, `string`\>

#### Returns

`boolean`
