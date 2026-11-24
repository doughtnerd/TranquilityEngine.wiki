# Interface: WorldHandle

Defined in: [src/engine/core/worlds.ts:129](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/worlds.ts#L129)

A handle on a World: the only cross-World API. It controls the World's lifetime and setup but
never exposes its nodes, so Worlds stay isolated (ADR 0032).

## Properties

### alive

```ts
readonly alive: boolean;
```

Defined in: [src/engine/core/worlds.ts:133](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/worlds.ts#L133)

False once destroyed. Methods on a destroyed handle throw.

***

### name

```ts
readonly name: string;
```

Defined in: [src/engine/core/worlds.ts:130](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/worlds.ts#L130)

***

### paused

```ts
readonly paused: boolean;
```

Defined in: [src/engine/core/worlds.ts:134](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/worlds.ts#L134)

***

### tags

```ts
readonly tags: readonly WorldTag[];
```

Defined in: [src/engine/core/worlds.ts:131](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/worlds.ts#L131)

## Methods

### addresses()

```ts
addresses(): readonly string[];
```

Defined in: [src/engine/core/worlds.ts:155](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/worlds.ts#L155)

Where this World listens (ADR 0067). Empty if it doesn't.

#### Returns

readonly `string`[]

***

### addSystem()

```ts
addSystem(name): void;
```

Defined in: [src/engine/core/worlds.ts:139](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/worlds.ts#L139)

Add a catalog system by name. Throws for unknown names.

#### Parameters

##### name

`string`

#### Returns

`void`

***

### connect()

```ts
connect(
   server, 
   transport, 
   options?
): void;
```

Defined in: [src/engine/core/worlds.ts:147](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/worlds.ts#L147)

Join this World (client side) to `server` over a transport (ADR 0033): a World of this page,
or the address of a server elsewhere, such as a dedicated server's `"ws://host:7777"` (ADR 0036).

#### Parameters

##### server

`string` \| `WorldHandle`

##### transport

`string`

##### options?

`Record`\<`string`, `unknown`\>

#### Returns

`void`

***

### destroy()

```ts
destroy(): void;
```

Defined in: [src/engine/core/worlds.ts:159](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/worlds.ts#L159)

Destroy the World and everything in it.

#### Returns

`void`

***

### hasTag()

```ts
hasTag(tag): boolean;
```

Defined in: [src/engine/core/worlds.ts:135](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/worlds.ts#L135)

#### Parameters

##### tag

[`WorldTag`](API-Type-WorldTag)

#### Returns

`boolean`

***

### listen()

```ts
listen(transport, options?): Promise<string>;
```

Defined in: [src/engine/core/worlds.ts:153](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/worlds.ts#L153)

Make this World a server and listen over a transport (ADR 0067). Resolves with the address
clients connect to; rejects with a reason. Options: `port`, `host`, `path`, `address`,
`maxConnections` and timeouts. Throws if the World is a client.

#### Parameters

##### transport

`string`

##### options?

`Record`\<`string`, `unknown`\>

#### Returns

`Promise`\<`string`\>

***

### loadScene()

```ts
loadScene(path, options?): Promise<void>;
```

Defined in: [src/engine/core/worlds.ts:137](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/worlds.ts#L137)

Load a scene into the World (at the end of its next frame if it's mid-frame).

#### Parameters

##### path

`string`

##### options?

###### additive?

`boolean`

#### Returns

`Promise`\<`void`\>

***

### pause()

```ts
pause(): void;
```

Defined in: [src/engine/core/worlds.ts:156](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/worlds.ts#L156)

#### Returns

`void`

***

### removeSystem()

```ts
removeSystem(name): void;
```

Defined in: [src/engine/core/worlds.ts:140](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/worlds.ts#L140)

#### Parameters

##### name

`string`

#### Returns

`void`

***

### resume()

```ts
resume(): void;
```

Defined in: [src/engine/core/worlds.ts:157](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/worlds.ts#L157)

#### Returns

`void`

***

### systems()

```ts
systems(): readonly string[];
```

Defined in: [src/engine/core/worlds.ts:142](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/worlds.ts#L142)

The World's systems by name, in execution order per phase.

#### Returns

readonly `string`[]
