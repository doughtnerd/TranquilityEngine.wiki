# Class: Lobby

Defined in: [src/engine/net/lobby/client.ts:539](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/client.ts#L539)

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

Defined in: [src/engine/net/lobby/client.ts:567](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/client.ts#L567)

The last refusal or disconnect reason ("" for none).

##### Returns

`string`

***

### matchLoading

#### Get Signature

```ts
get static matchLoading(): LoadProgress | null;
```

Defined in: [src/engine/net/lobby/client.ts:595](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/client.ts#L595)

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

Defined in: [src/engine/net/lobby/client.ts:587](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/client.ts#L587)

The match client World while a match plays, else null.

##### Returns

[`WorldHandle`](API-Interface-WorldHandle) \| `null`

***

### me

#### Get Signature

```ts
get static me(): LobbyMe | null;
```

Defined in: [src/engine/net/lobby/client.ts:582](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/client.ts#L582)

The player's slot and whether they host their room, or null outside a room.

##### Returns

[`LobbyMe`](API-Interface-LobbyMe) \| `null`

***

### room

#### Get Signature

```ts
get static room(): LobbyRoom | null;
```

Defined in: [src/engine/net/lobby/client.ts:577](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/client.ts#L577)

The room the player is in (members, ready flags, host, settings, countdown), or null.

##### Returns

[`LobbyRoom`](API-Interface-LobbyRoom) \| `null`

***

### rooms

#### Get Signature

```ts
get static rooms(): readonly LobbyRoomInfo[];
```

Defined in: [src/engine/net/lobby/client.ts:572](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/client.ts#L572)

Public rooms: code, name, member count, settings.

##### Returns

readonly [`LobbyRoomInfo`](API-Interface-LobbyRoomInfo)[]

***

### state

#### Get Signature

```ts
get static state(): LobbyState;
```

Defined in: [src/engine/net/lobby/client.ts:562](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/client.ts#L562)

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

Defined in: [src/engine/net/lobby/client.ts:553](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/client.ts#L553)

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

Defined in: [src/engine/net/lobby/client.ts:603](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/client.ts#L603)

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

Defined in: [src/engine/net/lobby/client.ts:557](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/client.ts#L557)

#### Returns

`void`

***

### host()

```ts
static host(world, options): void;
```

Defined in: [src/engine/net/lobby/client.ts:546](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/client.ts#L546)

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

Defined in: [src/engine/net/lobby/client.ts:607](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/client.ts#L607)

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

Defined in: [src/engine/net/lobby/client.ts:625](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/client.ts#L625)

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

Defined in: [src/engine/net/lobby/client.ts:635](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/client.ts#L635)

Leave the running match and go back to the room.

#### Returns

`void`

***

### leaveRoom()

```ts
static leaveRoom(): void;
```

Defined in: [src/engine/net/lobby/client.ts:611](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/client.ts#L611)

#### Returns

`void`

***

### quickMatch()

```ts
static quickMatch(settings?): void;
```

Defined in: [src/engine/net/lobby/client.ts:599](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/client.ts#L599)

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

Defined in: [src/engine/net/lobby/client.ts:615](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/client.ts#L615)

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

Defined in: [src/engine/net/lobby/client.ts:620](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/client.ts#L620)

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

Defined in: [src/engine/net/lobby/client.ts:630](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/net/lobby/client.ts#L630)

Host only: start once the room has `minPlayers`.

#### Returns

`void`
