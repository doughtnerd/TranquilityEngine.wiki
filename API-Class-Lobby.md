# Class: Lobby

Defined in: [src/engine/net/lobby/client.ts:427](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/client.ts#L427)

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

Defined in: [src/engine/net/lobby/client.ts:455](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/client.ts#L455)

The last refusal or disconnect reason ("" for none).

##### Returns

`string`

***

### matchWorld

#### Get Signature

```ts
get static matchWorld(): WorldHandle | null;
```

Defined in: [src/engine/net/lobby/client.ts:475](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/client.ts#L475)

The match client World while a match plays, else null.

##### Returns

[`WorldHandle`](API-Interface-WorldHandle) \| `null`

***

### me

#### Get Signature

```ts
get static me(): LobbyMe | null;
```

Defined in: [src/engine/net/lobby/client.ts:470](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/client.ts#L470)

The player's slot and whether they host their room, or null outside a room.

##### Returns

[`LobbyMe`](API-Interface-LobbyMe) \| `null`

***

### room

#### Get Signature

```ts
get static room(): LobbyRoom | null;
```

Defined in: [src/engine/net/lobby/client.ts:465](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/client.ts#L465)

The room the player is in (members, ready flags, host, settings, countdown), or null.

##### Returns

[`LobbyRoom`](API-Interface-LobbyRoom) \| `null`

***

### rooms

#### Get Signature

```ts
get static rooms(): readonly LobbyRoomInfo[];
```

Defined in: [src/engine/net/lobby/client.ts:460](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/client.ts#L460)

Public rooms: code, name, member count, settings.

##### Returns

readonly [`LobbyRoomInfo`](API-Interface-LobbyRoomInfo)[]

***

### state

#### Get Signature

```ts
get static state(): LobbyState;
```

Defined in: [src/engine/net/lobby/client.ts:450](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/client.ts#L450)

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

Defined in: [src/engine/net/lobby/client.ts:441](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/client.ts#L441)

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

Defined in: [src/engine/net/lobby/client.ts:483](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/client.ts#L483)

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

Defined in: [src/engine/net/lobby/client.ts:445](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/client.ts#L445)

#### Returns

`void`

***

### host()

```ts
static host(world, options): void;
```

Defined in: [src/engine/net/lobby/client.ts:434](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/client.ts#L434)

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

Defined in: [src/engine/net/lobby/client.ts:487](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/client.ts#L487)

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

Defined in: [src/engine/net/lobby/client.ts:505](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/client.ts#L505)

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

Defined in: [src/engine/net/lobby/client.ts:515](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/client.ts#L515)

Leave the running match and go back to the room.

#### Returns

`void`

***

### leaveRoom()

```ts
static leaveRoom(): void;
```

Defined in: [src/engine/net/lobby/client.ts:491](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/client.ts#L491)

#### Returns

`void`

***

### quickMatch()

```ts
static quickMatch(settings?): void;
```

Defined in: [src/engine/net/lobby/client.ts:479](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/client.ts#L479)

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

Defined in: [src/engine/net/lobby/client.ts:495](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/client.ts#L495)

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

Defined in: [src/engine/net/lobby/client.ts:500](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/client.ts#L500)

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

Defined in: [src/engine/net/lobby/client.ts:510](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/client.ts#L510)

Host only: start once the room has `minPlayers`.

#### Returns

`void`
