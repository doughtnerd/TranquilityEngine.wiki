# Type Alias: RpcTarget

```ts
type RpcTarget = 
  | "all"
  | "server"
  | ConnectionNode
  | readonly ConnectionNode[];
```

Defined in: [src/engine/net/messages.ts:17](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/messages.ts#L17)

Who an RPC goes to: every connection (server), one or several connection nodes, or the server (client).
