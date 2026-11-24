# Type Alias: RpcRow\<S\>

```ts
type RpcRow<S> = Readonly<RpcValues<S>> & object;
```

Defined in: [src/engine/net/messages.ts:44](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/messages.ts#L44)

A received RPC: its values, plus the connection node it came from.

## Type Parameters

### S

`S` *extends* [`RpcSchema`](API-Type-RpcSchema)

## Type Declaration

### connection

```ts
readonly connection: ConnectionNode;
```
