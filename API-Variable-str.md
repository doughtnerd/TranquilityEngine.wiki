# Variable: str

```ts
const str: StringType;
```

Defined in: [src/engine/net/messages.ts:35](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/messages.ts#L35)

A string field, for RPCs (ADR 0068): sent as UTF-8 with a length prefix, at most 255 bytes.
Not allowed in data components (`defineComponent` throws) or inputs.

```ts
export const Chat = defineRpc("game.Chat", { team: u8, text: str });
```
