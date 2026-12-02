# Interface: UIScreenStack

Defined in: [src/plugins/ui/runtime/uiScreens.ts:157](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/uiScreens.ts#L157)

A World's screens: what `UIScreens.of(world)` returns, and what `UIScreens`' statics do for the current World.

## Properties

### current

```ts
readonly current: UIScreenEntry | null;
```

Defined in: [src/plugins/ui/runtime/uiScreens.ts:173](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/uiScreens.ts#L173)

The top screen, or null.

***

### stack

```ts
readonly stack: readonly UIScreenEntry[];
```

Defined in: [src/plugins/ui/runtime/uiScreens.ts:175](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/uiScreens.ts#L175)

The screens, bottom first.

## Methods

### back()

```ts
back(): boolean;
```

Defined in: [src/plugins/ui/runtime/uiScreens.ts:163](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/uiScreens.ts#L163)

Back: take the top screen off unless it's the only one (the root stays). False when it didn't.

#### Returns

`boolean`

***

### clear()

```ts
clear(name?, params?): boolean;
```

Defined in: [src/plugins/ui/runtime/uiScreens.ts:167](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/uiScreens.ts#L167)

Empty the stack, then show `name` (when given) as its only screen.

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
go(path): boolean;
```

Defined in: [src/plugins/ui/runtime/uiScreens.ts:169](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/uiScreens.ts#L169)

Push the screen a path names (`/results/42`). False when no screen's path matches it.

#### Parameters

##### path

`string`

#### Returns

`boolean`

***

### pathOf()

```ts
pathOf(name, params?): string;
```

Defined in: [src/plugins/ui/runtime/uiScreens.ts:171](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/uiScreens.ts#L171)

The path of `name` with `params` (`pathOf("results", { matchId: "42" })` → `/results/42`).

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
pop(): boolean;
```

Defined in: [src/plugins/ui/runtime/uiScreens.ts:161](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/uiScreens.ts#L161)

Take the top screen off. False when the stack is empty.

#### Returns

`boolean`

***

### push()

```ts
push(name, params?): boolean;
```

Defined in: [src/plugins/ui/runtime/uiScreens.ts:159](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/uiScreens.ts#L159)

Show the screen named `name` on top, with `params` for its path (`/results/:matchId`). False when there's no such screen.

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
replace(name, params?): boolean;
```

Defined in: [src/plugins/ui/runtime/uiScreens.ts:165](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/plugins/ui/runtime/uiScreens.ts#L165)

Swap the top screen for `name` (push it when the stack is empty).

#### Parameters

##### name

`string`

##### params?

`Record`\<`string`, `string`\>

#### Returns

`boolean`
