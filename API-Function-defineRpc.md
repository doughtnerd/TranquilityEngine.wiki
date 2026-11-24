# Function: defineRpc()

```ts
function defineRpc<S>(id, schema): RpcDef<S>;
```

Defined in: [src/engine/net/rpc.ts:34](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/rpc.ts#L34)

Declare an RPC type. Both ends of a connection must define the same RPCs, with the same
schemas (the handshake checks), before they connect.

```ts
export const Ready = defineRpc("game.Ready", { team: u8, name: str });
Ready.send({ team: 1, name: "Anne" });                          // a client tells the server
for (const m of Ready.read()) assignTeam(m.connection, m.team); // in a server system
```

## Type Parameters

### S

`S` *extends* [`RpcSchema`](API-Type-RpcSchema)

## Parameters

### id

`string`

### schema

`S`

## Returns

[`RpcDef`](API-Interface-RpcDef)\<`S`\>
