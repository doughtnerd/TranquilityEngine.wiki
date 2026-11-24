# Interface: RpcDef\<S\>

Defined in: [src/engine/net/messages.ts:47](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/messages.ts#L47)

A reliable message type (Unity's `IRpcCommand`).

## Type Parameters

### S

`S` *extends* [`RpcSchema`](API-Type-RpcSchema) = [`RpcSchema`](API-Type-RpcSchema)

## Properties

### id

```ts
readonly id: string;
```

Defined in: [src/engine/net/messages.ts:48](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/messages.ts#L48)

***

### schema

```ts
readonly schema: S;
```

Defined in: [src/engine/net/messages.ts:49](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/messages.ts#L49)

## Methods

### read()

```ts
read(): Iterable<RpcRow<S>>;
```

Defined in: [src/engine/net/messages.ts:57](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/messages.ts#L57)

Messages the current World received, in arrival order: in fixedUpdate, those that arrived for
this fixed step; in update and lateUpdate, those that arrived this frame. Each is seen once by
each phase, then dropped.

#### Returns

`Iterable`\<[`RpcRow`](API-Type-RpcRow)\<`S`\>\>

***

### send()

```ts
send(values, to?): void;
```

Defined in: [src/engine/net/messages.ts:51](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/messages.ts#L51)

Queue a message from the current World. Sent at the end of its frame.

#### Parameters

##### values

`Readonly`\<[`RpcValues`](API-Type-RpcValues)\<`S`\>\>

##### to?

[`RpcTarget`](API-Type-RpcTarget)

#### Returns

`void`
