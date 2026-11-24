# Type Alias: RpcValues\<S\>

```ts
type RpcValues<S> = { [K in keyof S]: S[K] extends StringType ? string : number };
```

Defined in: [src/engine/net/messages.ts:41](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/messages.ts#L41)

An RPC's values: a number per numeric field, a string per `str` field.

## Type Parameters

### S

`S` *extends* [`RpcSchema`](API-Type-RpcSchema)
