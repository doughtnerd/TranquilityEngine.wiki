# Interface: InputDef\<S\>

Defined in: [src/engine/net/messages.ts:88](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/messages.ts#L88)

A per-tick input stream (Unity's `IInputComponentData`). Clients write their input each fixed
tick; the server reads each connection's input for the tick it's simulating.

## Type Parameters

### S

`S` *extends* [`Schema`](API-Type-Schema) = [`Schema`](API-Type-Schema)

## Properties

### id

```ts
readonly id: string;
```

Defined in: [src/engine/net/messages.ts:89](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/messages.ts#L89)

***

### local

```ts
readonly local: DataView<S>;
```

Defined in: [src/engine/net/messages.ts:95](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/messages.ts#L95)

Client: this tick's input, writable (write it in fixedUpdate). Fields not written keep last
tick's values. Throws in a server World.

***

### schema

```ts
readonly schema: S;
```

Defined in: [src/engine/net/messages.ts:90](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/messages.ts#L90)

## Methods

### localOf()

```ts
localOf(player): DataView<S>;
```

Defined in: [src/engine/net/messages.ts:97](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/messages.ts#L97)

Client: local player `player`'s input this tick, writable, as `local` is player 0's. Throws in a server World.

#### Parameters

##### player

`number`

#### Returns

[`DataView`](API-Type-DataView)\<`S`\>

***

### of()

```ts
of(node, player?): Readonly<DataView<S>> | null;
```

Defined in: [src/engine/net/messages.ts:111](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/messages.ts#L111)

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

`Readonly`\<[`DataView`](API-Type-DataView)\<`S`\>\> \| `null`

***

### stats()

```ts
stats(node, player?): InputStats | null;
```

Defined in: [src/engine/net/messages.ts:113](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/messages.ts#L113)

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

Defined in: [src/engine/net/messages.ts:103](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/messages.ts#L103)

Client: set some of this tick's input fields (the rest keep last tick's values). `player` is
which of the client's local players it's for (default 0; local co-op over one connection):
each player's input travels and is applied on its own. Throws in a server World.

#### Parameters

##### values

`Partial`\<`Readonly`\<[`DataView`](API-Type-DataView)\<`S`\>\>\>

##### player?

`number`

#### Returns

`void`
