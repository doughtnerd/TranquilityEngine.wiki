# Function: defineInput()

```ts
function defineInput<S>(
   id, 
   schema, 
   options?
): InputDef<S>;
```

Defined in: [src/engine/net/input.ts:157](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/input.ts#L157)

Declare an input stream. Both ends of a connection must define the same streams, with the same
schemas (the handshake checks), before they connect.

```ts
export const Move = defineInput("game.Move", { x: f32, y: f32, jump: u8 });
Move.write({ x: stick.x, jump: pressed ? 1 : 0 });      // client, in fixedUpdate
const input = Move.of(connection);                       // server, in fixedUpdate
if (input) body.velocity.x = input.x * speed;
```

## Type Parameters

### S

`S` *extends* [`ScalarSchema`](API-Type-ScalarSchema)

## Parameters

### id

`string`

### schema

`S`

### options?

[`InputOptions`](API-Interface-InputOptions) = `{}`

## Returns

[`InputDef`](API-Interface-InputDef)\<`S`\>
