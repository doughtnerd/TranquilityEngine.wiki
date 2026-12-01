# Interface: WorldConfig

Defined in: [src/engine/core/worlds.ts:37](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/worlds.ts#L37)

One World, as a declarative bootstrap lists it in `project.json` or as `Engine.createWorld`
takes it at runtime.

## Properties

### activationBudgetMs?

```ts
activationBudgetMs?: number;
```

Defined in: [src/engine/core/worlds.ts:67](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/worlds.ts#L67)

ADR 0615: how many milliseconds of a frame activation's deferred `start()` calls may take. Default 4.

***

### input?

```ts
input?: boolean;
```

Defined in: [src/engine/core/worlds.ts:52](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/worlds.ts#L52)

Whether the World receives local input. Default: the World with the main view does.

***

### lobby?

```ts
lobby?: LobbyOptions;
```

Defined in: [src/engine/core/worlds.ts:57](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/worlds.ts#L57)

Turn on the lobby service in this server World (ADR 0068): see `LobbyOptions` and the multiplayer guide.

***

### name

```ts
name: string;
```

Defined in: [src/engine/core/worlds.ts:39](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/worlds.ts#L39)

Unique within the Engine.

***

### renders?

```ts
renders?: boolean;
```

Defined in: [src/engine/core/worlds.ts:50](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/worlds.ts#L50)

Whether the World wants to draw. Default: true unless it's tagged `server`. Of the Worlds that
want to, the first gets the Engine's main view (the editor tiles the others, ADR 0034).

***

### replication?

```ts
replication?: ReplicationSettings;
```

Defined in: [src/engine/core/worlds.ts:59](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/worlds.ts#L59)

How this World sends snapshots when it's a network server (ADR 0101). Ignored otherwise.

***

### scenes?

```ts
scenes?: readonly string[];
```

Defined in: [src/engine/core/worlds.ts:54](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/worlds.ts#L54)

Scenes loaded when the World starts, in order (the first replaces, the rest are additive).

***

### start?

```ts
start?: "playing" | "held";
```

Defined in: [src/engine/core/worlds.ts:65](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/worlds.ts#L65)

ADR 0615: `"held"` makes the World's first replacing load enter `held` at its swap, waiting for
`WorldHandle.activate()`; until then it plays (it may need to step to learn what to load). Default `"playing"`.
Server Worlds can't be held.

***

### systems?

```ts
systems?: SystemSelection;
```

Defined in: [src/engine/core/worlds.ts:55](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/worlds.ts#L55)

***

### tags?

```ts
tags?: readonly WorldTag[];
```

Defined in: [src/engine/core/worlds.ts:41](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/worlds.ts#L41)

Default: `DEFAULT_WORLD_TAGS`.

***

### tickRate?

```ts
tickRate?: number;
```

Defined in: [src/engine/core/worlds.ts:43](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/worlds.ts#L43)

Fixed steps per second. Default: `1 / project.time.fixedDeltaTime` (60).

***

### timeScale?

```ts
timeScale?: number;
```

Defined in: [src/engine/core/worlds.ts:45](https://github.com/doughtnerd/TranquilityEngine/blob/master/src/engine/core/worlds.ts#L45)

Starting time scale. Default 1.
