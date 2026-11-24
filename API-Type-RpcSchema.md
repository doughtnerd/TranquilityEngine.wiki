# Type Alias: RpcSchema

```ts
type RpcSchema = Record<string, 
  | ScalarType
| StringType>;
```

Defined in: [src/engine/net/messages.ts:38](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/messages.ts#L38)

An RPC's fields: numbers (`f32`, `i32`, `u8`) and strings (`str`).
