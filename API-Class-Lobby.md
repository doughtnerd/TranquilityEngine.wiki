# Class: Lobby

Defined in: [src/engine/net/lobby/client.ts:545](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/client.ts#L545)

Lobbies and matchmaking (ADR 0068), client side: static and page-wide, usable from any World.
Menus poll its state.

```ts
Lobby.connect("ws://play.example.com:7777", { name: "Anne" });  // or "local"
Lobby.quickMatch({ arena: "bay" });
if (Lobby.state === "room") Lobby.setReady(true);
```

## Accessors

### error

#### Get Signature

```ts
get static error(): string;
```

Defined in: [src/engine/net/lobby/client.ts:573](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/client.ts#L573)

The last refusal or disconnect reason ("" for none).

##### Returns

`string`

***

### matchLoading

#### Get Signature

```ts
get static matchLoading(): LoadProgress | null;
```

Defined in: [src/engine/net/lobby/client.ts:601](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/client.ts#L601)

While a match loads behind the menu (ADR 0616): how far it has come (`progress` 0..1, `phase`), for a
loading bar. Non-null from the lobby starting the match until the match World takes the screen.

##### Returns

[`LoadProgress`](API-Interface-LoadProgress) \| `null`

***

### matchWorld

#### Get Signature

```ts
get static matchWorld(): WorldHandle | null;
```

Defined in: [src/engine/net/lobby/client.ts:593](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/client.ts#L593)

The match client World while a match plays, else null.

##### Returns

[`WorldHandle`](API-Interface-WorldHandle) \| `null`

***

### me

#### Get Signature

```ts
get static me(): LobbyMe | null;
```

Defined in: [src/engine/net/lobby/client.ts:588](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/client.ts#L588)

The player's slot and whether they host their room, or null outside a room.

##### Returns

[`LobbyMe`](API-Interface-LobbyMe) \| `null`

***

### room

#### Get Signature

```ts
get static room(): LobbyRoom | null;
```

Defined in: [src/engine/net/lobby/client.ts:583](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/client.ts#L583)

The room the player is in (members, ready flags, host, settings, countdown), or null.

##### Returns

[`LobbyRoom`](API-Interface-LobbyRoom) \| `null`

***

### rooms

#### Get Signature

```ts
get static rooms(): readonly LobbyRoomInfo[];
```

Defined in: [src/engine/net/lobby/client.ts:578](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/client.ts#L578)

Public rooms: code, name, member count, settings.

##### Returns

readonly [`LobbyRoomInfo`](API-Interface-LobbyRoomInfo)[]

***

### state

#### Get Signature

```ts
get static state(): LobbyState;
```

Defined in: [src/engine/net/lobby/client.ts:568](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/client.ts#L568)

`"offline" | "connecting" | "lobby" | "room" | "starting" | "match"`.

##### Returns

[`LobbyState`](API-Type-LobbyState)

## Methods

### connect()

```ts
static connect(
   address, 
   profile, 
   options?
): void;
```

Defined in: [src/engine/net/lobby/client.ts:559](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/client.ts#L559)

Connect to a lobby server (`"ws://host:7777"`), or `"local"` to run the project's lobby World in this page. Returns at once.

#### Parameters

##### address

`string`

##### profile

[`LobbyProfile`](API-Interface-LobbyProfile)

##### options?

[`LobbyConnectOptions`](API-Interface-LobbyConnectOptions)

#### Returns

`void`

***

### createRoom()

```ts
static createRoom(options?): void;
```

Defined in: [src/engine/net/lobby/client.ts:609](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/client.ts#L609)

#### Parameters

##### options?

###### name?

`string`

###### public?

`boolean`

###### settings?

`Readonly`\<`Record`\<`string`, `string`\>\>

#### Returns

`void`

***

### disconnect()

```ts
static disconnect(): void;
```

Defined in: [src/engine/net/lobby/client.ts:563](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/client.ts#L563)

#### Returns

`void`

***

### host()

```ts
static host(world, options): void;
```

Defined in: [src/engine/net/lobby/client.ts:552](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/client.ts#L552)

Turn on the lobby service in a server World (as a World config's `"lobby"` does).

#### Parameters

##### world

[`WorldHandle`](API-Interface-WorldHandle)

##### options

[`LobbyOptions`](API-Interface-LobbyOptions)

#### Returns

`void`

***

### joinRoom()

```ts
static joinRoom(code): void;
```

Defined in: [src/engine/net/lobby/client.ts:613](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/client.ts#L613)

#### Parameters

##### code

`string`

#### Returns

`void`

***

### kick()

```ts
static kick(slot): void;
```

Defined in: [src/engine/net/lobby/client.ts:631](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/client.ts#L631)

Host only.

#### Parameters

##### slot

`number`

#### Returns

`void`

***

### leaveMatch()

```ts
static leaveMatch(): void;
```

Defined in: [src/engine/net/lobby/client.ts:641](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/client.ts#L641)

Leave the running match and go back to the room.

#### Returns

`void`

***

### leaveRoom()

```ts
static leaveRoom(): void;
```

Defined in: [src/engine/net/lobby/client.ts:617](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/client.ts#L617)

#### Returns

`void`

***

### quickMatch()

```ts
static quickMatch(settings?): void;
```

Defined in: [src/engine/net/lobby/client.ts:605](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/client.ts#L605)

#### Parameters

##### settings?

`Readonly`\<`Record`\<`string`, `string`\>\>

#### Returns

`void`

***

### setReady()

```ts
static setReady(ready): void;
```

Defined in: [src/engine/net/lobby/client.ts:621](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/client.ts#L621)

#### Parameters

##### ready

`boolean`

#### Returns

`void`

***

### setSetting()

```ts
static setSetting(key, value): void;
```

Defined in: [src/engine/net/lobby/client.ts:626](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/client.ts#L626)

Host only.

#### Parameters

##### key

`string`

##### value

`string`

#### Returns

`void`

***

### start()

```ts
static start(): void;
```

Defined in: [src/engine/net/lobby/client.ts:636](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/client.ts#L636)

Host only: start once the room has `minPlayers`.

#### Returns

`void`
