# Interface: InputDef\<S\>

Defined in: [src/engine/net/messages.ts:91](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/messages.ts#L91)

## Type Parameters

### S

`S` *extends* [`ScalarSchema`](API-Type-ScalarSchema) = [`ScalarSchema`](API-Type-ScalarSchema)

## Properties

### id

```ts
readonly id: string;
```

Defined in: [src/engine/net/messages.ts:92](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/messages.ts#L92)

***

### local

```ts
readonly local: InputValues<S>;
```

Defined in: [src/engine/net/messages.ts:98](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/messages.ts#L98)

Client: this tick's input, writable (write it in fixedUpdate). Fields not written keep last
tick's values. Throws in a server World.

***

### schema

```ts
readonly schema: S;
```

Defined in: [src/engine/net/messages.ts:93](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/messages.ts#L93)

## Methods

### localOf()

```ts
localOf(player): InputValues<S>;
```

Defined in: [src/engine/net/messages.ts:100](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/messages.ts#L100)

Client: local player `player`'s input this tick, writable, as `local` is player 0's. Throws in a server World.

#### Parameters

##### player

`number`

#### Returns

[`InputValues`](API-Type-InputValues)\<`S`\>

***

### of()

```ts
of(node, player?): 
  | Readonly<InputValues<S>>
  | null;
```

Defined in: [src/engine/net/messages.ts:114](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/messages.ts#L114)

Server: the input from `node`'s connection for the current server tick, or null before any
arrived. If this tick's is missing, the newest earlier one. Client: its own input, for its
connection node. `node` is a connection node; nodes owned by a connection will work too
(replication, T11). `player` picks the client's local player (default 0). Null in Worlds that
aren't networked.

#### Parameters

##### node

[`GameObject`](API-Class-GameObject)

##### player?

`number`

#### Returns

  \| `Readonly`\<[`InputValues`](API-Type-InputValues)\<`S`\>\>
  \| `null`

***

### stats()

```ts
stats(node, player?): InputStats | null;
```

Defined in: [src/engine/net/messages.ts:116](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/messages.ts#L116)

Server: `node`'s connection's counters for this stream (for its local player `player`, default 0); null elsewhere or before its first input.

#### Parameters

##### node

[`GameObject`](API-Class-GameObject)

##### player?

`number`

#### Returns

[`InputStats`](API-Interface-InputStats) \| `null`

***

### write()

```ts
write(values, player?): void;
```

Defined in: [src/engine/net/messages.ts:106](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/messages.ts#L106)

Client: set some of this tick's input fields (the rest keep last tick's values). `player` is
which of the client's local players it's for (default 0; local co-op over one connection):
each player's input travels and is applied on its own. Throws in a server World.

#### Parameters

##### values

`Partial`\<`Readonly`\<`Record`\<keyof `S`, `number` \| `boolean`\>\>\>

##### player?

`number`

#### Returns

`void`
